# ffpdf

A single C binary (C99 + zlib) that lists and fills PDF AcroForm fields; its input is untrusted PDF and FDF.
`README.md` covers usage, the module table and platform build notes; `ffpdf.1` the options and exit codes;
`SECURITY.md` the threat model; `docs/SECURITY-PRIVACY.md` the data-handling promises. The rest is here.

## Rules

- **zlib is the only dependency**, on every platform; the MD5/SHA-2/RC4/AES code in `crypto.c` is in-tree for
  that reason. Platform differences live in `os_compat.c`: open files with `portable_fopen`, never `fopen`.
- **Linux, macOS and Windows all gate a merge.** `.github/workflows/ci.yml` runs `make check WERROR=1` on each
  (gcc, clang universal2, MSYS2 UCRT64 with `STATIC=1`), so a warning from any of the three fails CI.
- CI also runs shellcheck, a build-twice-and-`cmp` reproducibility job (so no `__DATE__` or other per-build
  input), the e2e suite under ASan+UBSan, a 5000-round fuzz, CodeQL `security-extended` and gitleaks.
- **stdout carries only command output** (FDF, XFDF, JSON, PDF); diagnostics go to stderr. Field values are
  never logged unless `FFPDF_VERBOSE=1`: they may be PHI.
- **A document that cannot be read is exit 1, reason on stderr, nothing on stdout.** Never an empty field
  list with exit 0. Exit codes 2 (nothing matched) and 3 (`--strict`) are part of the interface.
- Every user-visible change gets an entry under `## [Unreleased]` in `CHANGELOG.md`, citing the issue number.
  New behavior gets a test: logic in `test_field_map.c`, CLI behavior in `test_e2e.sh`.
- Commits: `CONTRIBUTING.md` requires a DCO sign-off (`git commit -s`) with a real identity. Recent history
  uses Conventional Commits (`fix(flatten): ...`, `fix!:` plus a `BREAKING CHANGE:` footer) and `Fixes #N`.

## Build and test

```console
make                     # ./ffpdf (hardened flags; HARDEN=0 turns them off)
make WERROR=1            # what CI builds: warnings are errors
make test                # unit tests: ./test_field_map, under a second, no PDFs
make test-e2e            # ./test_e2e.sh against the built binary, about 15 s
make check               # check-version + test + test-e2e; must pass before merge
make asan                # ASan+UBSan build that OVERWRITES ./ffpdf
ASAN_OPTIONS=detect_leaks=0 ./test_e2e.sh    # the CI sanitizer run, after make asan
make fuzz_harness && ./fuzz.sh 5000          # CI's fuzz round; ./fuzz.sh [iterations]
shellcheck -S warning test_e2e.sh fuzz.sh install.sh
```

- No single-test selector: `test_field_map` runs every `test_*` function listed in its `main()`, and
  `test_e2e.sh` is one script of `== section ==` blocks that build their fixture PDFs inline with python3.
- No formatter config; match the file being edited. Lint is `WERROR=1` plus shellcheck.
- The e2e suite needs python3. The encryption, flatten-validity and LZW sections need `pikepdf` and `Pillow`
  and print `skip:` without them, so a local pass without pikepdf has not tested `crypto.c` end to end.
- `test_field_map.c` `#include`s `field_map.c` to reach its static functions, so it links every object except
  `field_map.o`. A new source file goes in `SOURCES` and `HEADERS`, and in `UNIT_TEST_DEPS` if the unit test
  needs it; `asan` and `fuzz_harness` derive their lists from `SOURCES`.

## Architecture

- `main.c` parses the command line; `find_startxref` and `parse_xref_table` (`pdf_parser.c`) fill an
  `XRefTable` (`utils.h`) whose entries are a file offset or a slot in an object stream.
- `build_field_map` in `field_map.c` is the one walk of the AcroForm tree. `form_extractor.c` (`fields`,
  `fdf-extract`, `xfdf-extract`) and `pdf_filler.c` (`fill`) both consume its `FieldMap`, so extraction and
  fill cannot disagree on which fields exist or what they are named. Keep it that way.
- Dictionaries are read with `get_object_raw` (`field_map.c`): malloc'd, NUL-terminated text, already
  decrypted, from the file or the lazy object-stream cache. `pdf_lex.c` holds the scanners for that text and
  the one text-string decoder (`pdf_text*`).
- Document state (object-stream cache, crypt handler, `/Encrypt` object, `/ID`) is file-static in
  `field_map.c`: one document per process. `build_field_map` resets the decompression budget and sets up
  decryption; extract and fill finish with `objstm_cache_reset()`.
- `fill` writes an incremental update: original bytes are copied verbatim, then new versions of the changed
  objects and a new cross-reference stream are appended, re-encrypted with the document's own scheme if any.

## Traps

- **Dictionaries are scanned as C strings.** A raw NUL inside a literal string used to end the object (#19),
  which is why `get_object_raw` re-spells such strings as hex (`pdf_hexify_literals`). A hex string before
  the closing `>>` (`/V<ab>>>`) was mis-paired with it (#15). Use `match_dict_end` and `skip_value`.
- **`dict_find` is a shallow `strstr`; `find_key` matches top-level keys.** `/U` used to match `/UE`.
- **`PdfObject.dictionary` is a fixed `MAX_DICT` (4096) buffer** and truncates. Fill used to skip fields with
  a large inline `/Opt` because of it; use `get_object_raw` or `extract_dict_inner_alloc`.
- **Bytes that feed key derivation or ciphertext go through `pdf_literal_bytes`**, which is binary-safe.
  Reading escapes loosely derived the wrong key and reported `count: 0` with exit 0 (#14).
- **Names, labels, values and options are PDF text strings**: decode with `pdf_text` (`pdf_text_input` for
  hand-written FDF), never by copying bytes (#22).
- **An entry may be direct or an indirect reference**: `/AcroForm` (#23), `/Fields`, and a page's `/Contents`,
  `/Resources` and `/Annots` (#20) have each been assumed to be one form. Handle both.
- **ffpdf must re-read its own output** (0.1.0 could not: streams without `/Filter` were rejected). The e2e
  suite refills filled files; keep that working when changing what `fill` emits.
- **After `make asan`, plain `make` can say "Nothing to be done"** and leave `./ffpdf` instrumented, because
  the objects are older than the binary. Run `make rebuild` before trusting it again.
- **PDF fixtures are `binary` in `.gitattributes`**: CRLF conversion shifted xref offsets on Windows.

## Releases

- The version is `PROG_VERSION` in `main.c`. `make bump NEW=x.y.z` rewrites `main.c`, `ffpdf.1` and
  `sbom.json`; `make check-version` fails until `CHANGELOG.md` has a hand-written `## [x.y.z]` section.
- Pushing a `v*` tag makes CI attach the three archives, `.sha256` files, per-platform SBOMs and a combined
  `checksums.txt` to the release. Every green push to `main` recreates the rolling `latest` prerelease.
- Homebrew is manual (`packaging/homebrew/README.md`): after tagging, update `url` and `sha256` in
  `packaging/homebrew/ffpdf.rb` and copy it to the tap repository. Nothing checks it against `main.c`.
