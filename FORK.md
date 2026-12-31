# Changes against the original

This is a copy of [djx-y-z/openmls_dart](https://github.com/djx-y-z/openmls_dart) at `v5.0.0` (`a222d1ef06734d9d7de1ce5b5f1f2a92e35cb3db`). It builds the native libraries from source. The Rust and Dart code of the library is unchanged; licences and notices apply as in the original. For anything else use the original.

- `hook/build.dart` downloads the libraries from the releases of this repository and compares them with `hook/checksums.sha256`. The original reads the checksums from the release itself, so it would not notice an exchanged release.
- `.github/workflows/build.yml` replaces the original workflows. It builds Android, iOS, Linux x86_64 and macOS arm64.
- The prebuilt web module is removed. This copy does not work on the web.

## Update

1. Merge the new version of the original. Remove its workflows and `wasm/` again, compare the diff.
2. Set `_releaseTag` in `hook/build.dart` to the next `build-<n>`, commit, push that tag.
3. When the release exists, commit its `checksums.sha256` as `hook/checksums.sha256`.
4. Refer to that commit by its full SHA where the package is used.
