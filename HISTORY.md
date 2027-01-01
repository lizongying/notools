# 更新日誌

## v0.1.69

- build(ci): bump the pinned Nolang compiler to v0.4.97 in CI and all eight package manifests
- build(ci): refresh the Windows compiler asset URL and SHA256 checksum for v0.4.97
- build(ci): update the native Windows diagnostic workflow to the v0.4.97 compiler
- docs(downstream): update the compiler pin and AST package version notes for v0.4.97
- fix(ci): point the nosync smoke wrapper and CI steps at dist/nosync after no build moved outputs to the workspace dist directory

## v0.1.68

- build(ci): bump the pinned Nolang compiler to v0.4.96 in CI and all eight package manifests
- build(ci): refresh the Windows compiler asset URL and SHA256 checksum for v0.4.96
- build(ci): update the native Windows diagnostic workflow to the v0.4.96 compiler
- docs(downstream): update the compiler pin and AST package version notes for v0.4.96
- refactor(http): replace the local httpclient modules in noagent/nogit/nouv with std net/http
- refactor(noimg): move text rendering into image.no and remove the standalone text module
- fix: adapt sources to the v0.4.90-v0.4.96 compiler checks (option, index, overflow, native FFI)
- fix(test): repair jsonx round-trip and nosync FFI test fixtures for the new compiler
- chore: sync .agents skills and rules from upstream nolang

## v0.1.67

- fix(nouv): remove unreachable catch-all option-match arms flagged by v0.4.74 optxarm1
- fix(nouv): declare added/build-ok/dist-dir in enclosing scope for v0.4.74 4bek3xc6

## v0.1.66

- build(ci): bump the pinned Nolang compiler to v0.4.74 in CI and all eight package manifests
- build(ci): refresh the Windows compiler asset URL and SHA256 checksum for v0.4.74
- build(ci): update the native Windows diagnostic workflow to the v0.4.74 compiler
- docs(downstream): update the compiler pin and AST package version notes for v0.4.74
- refactor: inline option-match into expression for 63 to-str conversion sites across 35 files

## v0.1.65

- fix(stdbuf): import the whole std/process module instead of a single symbol so the Linux build no longer fails on process.proc-info field lookup

## v0.1.64

- build(ci): bump the pinned Nolang compiler to v0.4.70 in CI and all eight package manifests
- build(ci): refresh the Windows compiler asset URL and SHA256 checksum for v0.4.70
- build(ci): update the native Windows diagnostic workflow to the v0.4.70 compiler
- docs(downstream): update the compiler pin and AST package version notes for v0.4.70

## v0.1.54

- build(ci): bump the pinned Nolang compiler to v0.4.49 in CI and all eight package manifests
- build(ci): refresh the Windows compiler asset URL and SHA256 checksum for v0.4.49
- docs(downstream): update the compiler pin and AST package version notes for v0.4.49

## v0.1.53

- build(ci): bump the pinned Nolang compiler to v0.4.43 in CI and all eight package manifests
- refactor(source): migrate module imports and exports to package-name paths for the v0.4.41+ compiler
- docs(downstream): update the compiler pin and AST package version notes for v0.4.43

## v0.1.48

- fix(nosync): read Win32 structure fields by fixed-width byte comparison so embedded NUL bytes no longer truncate `stat` results
- fix(nosync): write test files through the platform I/O helper so Windows file creation no longer depends on deprecated POSIX open flags
- fix(nosync): split reads and writes into 64 KiB chunks to respect the Windows single-call I/O limit
- fix(nosync): build `FindFirstFileW` patterns with character indices and a one-shot branch, removing the Unicode-path infinite loop
- fix(nosync): read and write `FILETIME` low/high halves in little-endian order
- fix(nosync): treat two empty relative paths as equal so the transfer root is not mistaken for a newly appeared entry
- fix(nosync): support dangling symlinks via `GENERIC_READ` reparse-point handles and 16-bit name offsets
- fix(nosync): stop treating `SYMLINK_FLAG_RELATIVE` as a directory flag; derive link type from `FILE_ATTRIBUTE_DIRECTORY`
- fix(nosync): delete a destination reparse point when Windows `MoveFileExW` refuses a cross-type symlink replace, then retry
- ci(nosync): add a Windows-only native diagnostic workflow with a bounded runtime and reversed error annotations

## v0.1.47

- fix(nosync): stop dropping UTF-7 decoded bytes so Windows `stat` reads Win32 structure fields correctly
- fix(nosync): open directories with `FILE_FLAG_BACKUP_SEMANTICS | FILE_ATTRIBUTE_NORMAL` in Windows `stat`

## v0.1.46

- fix(nosync): pass `GetCurrentDirectoryW` arguments in Win32 order (capacity, buffer) so relative-path stat on Windows no longer segfaults

## v0.1.45

- fix(nosync): pass the missing `lpDefaultChar` argument to `WideCharToMultiByte` so Windows native tests no longer segfault during relative-path stat
- ci(nosync): capture staged diagnostics for the Windows native gate

## v0.1.44

- fix(ci): run nosync native gates via explicit `no build` + execute so the Windows v0.4.40 `no run` temp `out` binary can launch
- ci(nosync): tee native test/build output to diagnostics and upload them on failure

## v0.1.43

- build(ci): bump the pinned Nolang compiler to v0.4.40 in CI and all eight package manifests
- ci: disable Windows PDB generation for cross-built binaries
- fix(nosync): use `fs.O_*` constants for POSIX open flags
- fix(notools): guard overflow in `env` / `tail` via option unwrap
- docs(skills): refresh nolang-core skill modules, add nolang-app / nolang-compiler skills and nohub/review guides

## v0.1.42

- feat(ci): publish a platform-independent `<name>-ast.zip` for all eight subprojects
- feat(ci): add an AST-only nojq job with change detection and release assets
- ci(nosync): upload vet diagnostics on native gate failure
- docs: document AST packages for every subproject in README and AGENTS

## v0.1.41

- build(ci): bump the pinned Nolang compiler to v0.4.38 in CI and all eight package manifests
- ci(nosync): re-enable nosync build, native gate, container smoke and release assets
- chore(smoke): restore nosync in default smoke targets
- docs(downstream): update AGENTS and nogit README for the v0.4.38 pin

## v0.1.40

- ci(nosync): disable nosync build, native gate and container smoke jobs
- build(release): drop nosync binaries from release assets and install instructions
- chore(smoke): remove nosync from default smoke targets
- chore(cleanup): remove committed nosync pycache artifact

## v0.1.39

- refactor(downstream): replace to-bytes-str with to-str and explicit option unwrap
- refactor(downstream): replace str index writes with str.set-byte and byte reads
- docs(downstream): update byte-copy semantics in AGENTS and nogit docs

## v0.1.38

- build(ci): bump the pinned Nolang compiler to v0.4.37 in CI and all seven package manifests
- feat(nogit): publish a platform-independent `nogit-ast.zip` with one gob entry per module for `no add nogit@github.com/lizongying/notools`
- docs(release): document importing `# nogit/src/remote` and `# nogit/src/httpclient` from the AST package

## v0.1.36

- fix(notools): reject zip-slip archive paths and cap single-entry size in unzip and tar
- fix(notools): replace str option index writes with concatenation in od, xxd, blake2bx and mcookie
- fix(notools): refuse recursive delete on symlinks and forbidden roots in rm, and propagate read/write failures in cp, install and yes
- fix(nogit): validate ref names, add ref resolution depth limit, and reject path traversal in packed-refs and index extraction
- fix(nogit): fix hex output corruption from dynamic str index writes across util, oid, pack and index
- fix(nogit): propagate loose-object and config write failures, and add read-only git index v4 support
- fix(nonpm): reject unsafe archive paths, cap extracted size, and fail closed on missing or malformed integrity hashes
- fix(nouv): reject unsafe wheel and sdist paths, cap download and extraction size, and verify downloaded hashes
- fix(noimg): validate image dimensions and chunk lengths in bmp, gif, jpeg, png and webp decoders to prevent OOM
- fix(noagent): enforce path containment on file tools and fix streaming tool-call slot expansion
- fix(nojq): correct eval semantics and option handling
- chore(skills): sync .agents/rules via Makefile and remove legacy nolang helper skills

## v0.1.35

- fix(notools): repair md5 digest returning 32 control bytes by replacing str option index writes with string concatenation in md5x
- fix(notools): apply the same str index-write fix to sha1x/sha224x/sha256x/sha384x/sha512x hex output
- fix(notools): use std crypto sha384-hex/sha512-hex for sha384, sha384sum and hmac-sha512 to bypass a legacy u64 compression bug

## v0.1.34

- feat(std): promote exit from the os module to a global builtin
- refactor(tools): run subcommands as top-level scripts instead of wrapping them in main
- refactor(notools): migrate command sources to D1 option arithmetic with explicit result unwrapping
- fix(noimg): replace removed number width-cast functions with f64/i64 to-i64/to-f64 methods
- fix(nojq): rename a colliding variable in main and move bi-code into the parser module for codegen
- fix(nonpm): bind indexed vec reads to plain locals so fs.is-dir and is-file marshal correctly
- fix(ci): repoint build-nolang to main and bump the pinned compiler to v0.4.37
- refactor: remove redundant overflow annotations and explicit type annotations
- docs(design): mark the unified option-migration document as review-complete
- refactor(release): drop the dirty-tree blocker and use the history section as the commit message
- fix(checker): include nested block statements in filterByExports
- fix(projects): resolve implicit option-unwrap compile errors in subprojects
- fix(compiler-issues): convert C-style comments to semicolon comments
- fix(notools): improve module safety and restore the eprint diagnostic in timeout
- refactor(notools): migrate index writes to option form and replace set-byte usage
- docs(skills): update stdlib docs and skill references for noml format and syntax changes
- fix(noimg): repair VP8L color-index decode for multi-color WebP images
- fix(nogit): adapt oid hex encoding and SHA-1 helpers to v0.4.37 option and char semantics
- fix(nogit): simplify string range slicing with plain integer bounds
- fix(nogit): bind value-match results to locals before passing them to hexdigit
- fix(noimg): unwrap co-o option into a variable to avoid the co coroutine keyword
- fix(notools): gate timeout-run by platform and stub it on Windows for waitpid-nohang

## v0.1.33

- feat(noagent): add autonomous LLM agent CLI with chat session recovery and persistence
- feat(noimg): implement WebP VP8/VP8L decode, progressive JPEG, and BMP palette/RLE/16-bit decode
- fix(noimg): wrap PNG IDAT in an RFC 1950 zlib datastream
- feat(nogit): add recursive ls-tree -r and migrate object/refs/config readers to ?str option types
- fix(nogit): use fs.dir-entries in remove-tree to prevent climbing .. and deleting parent trees
- feat(nouv): implement the full registry JSON API with environment markers and Python version detection
- feat(core): support large payloads in the HTTP client and JSON parser
- refactor(notools): migrate to the v0.3.17 std API - qualify os.arg/os.args, convert math.floor/cos/sin to value methods, and unwrap ?i64 in pr option handling
- feat(notools): align the awk interpreter with BSD awk and port pr multicolumn layout (vertcol/horzcol/mulfile)
- docs(docs): add the history changelog page to the docs-site sidebar
- build(deps): pin the nolang compiler to v0.4.9 across the build matrix and package manifests to fix Windows cross-compile
- fix(ci): correct the build-nolang action ref double-v typo (vv0.3.17) that failed every build job at setup
- build(release): improve the release script and mirror HISTORY.md into the docs-site history pages

## v0.1.32

- feat(nonpm): add Nolang Node.js package manager with semver comparison and comprehensive tests
- feat(nouv): add Nolang Python package manager with zip/wheel extraction and virtual environment management
- feat(tools): add cross-platform support and refactor stdbuf implementation
- feat(release): add release-failure detection and force re-push workflow to nolang-release skill
- feat(skills): sync nolang-builtin, nolang-docs-i18n, nolang-path-resolution and nolang-vet skills from upstream
- fix(nogit): resolve config-get crash and index binary read errors
- fix(noimg): unify data types and fix numeric precision in image calculations
- fix(ci): check out repo in release job so history.sh can build the release body
- docs(xargs): update comment describing the vec.push codegen fix
- build(ci): bump nolang compiler to v0.4.9 and include HISTORY.md section in release body
- build(makefile): fix sync-skills writing to temp dir instead of project skills directory
