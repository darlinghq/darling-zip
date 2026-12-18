# darling-zip

## Upstream URL

https://github.com/apple-oss-distributions/zip/tree/zip-33

The tree is Apple's `zip-33`: `unzip/unzip60/` and `zip/zip30/` are Apple's
sources (Info-ZIP Zip 3.0 and UnZip 6.0 with Apple's patches applied in-tree),
and `Makefile`, `unzip/Makefile`, `unzip/tests/`, `zip/Makefile`,
`zip/patch-Apple`, `tests/` and `zip.plist` are Apple's as well.  `CMakeLists.txt`,
the two per-tool `CMakeLists.txt`, `README.md`, `.gitignore` and the checked-in
generated executables are Darling's own; Apple's README is kept next to this one
as `README.apple`.

`zip-33` (2026-06-15) is Apple's newest release; the repository has not been updated
since.

Apple's `zip-29` and later add the "beneath" extraction confinement, which uses
`O_RESOLVE_BENEATH`, `O_SEARCH`, `AT_RESOLVE_BENEATH`, `AT_SYMLINK_NOFOLLOW_ANY`
and `ENOTCAPABLE`.  The guest headers do not define those yet, so building this
tree needs darling-xnu to carry Apple's `fcntl.h` flags (open PR darling-xnu#356)
and the `ENOTCAPABLE` errno spelling.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
