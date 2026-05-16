# amcl-prebuilts

Prebuilt OHOS-targeted native artifacts consumed by [LZZLHY/amcl](https://github.com/LZZLHY/amcl).

## Available builds

| Workflow | Produces | Tag pattern |
|---|---|---|
| `build-curl.yml` | `libcurl.so` (curl + OpenSSL static-linked) | `curl-<version>-ohos-<rev>` |
| `build-libopenal.yml` | `libopenal.so` (OpenAL Soft + OHAudio backend) | `libopenal-<tag>-ohos-<rev>` |
| `build-libglfw.yml` | `libglfw.so` (GLFW compat + MobileGlues) | `libglfw-mg-<commit8>-<rev>` |
| `build-lwjgl-natives.yml` | `liblwjgl*.so` (4 modules) | `lwjgl-natives-<version>-ohos-<rev>` |

All workflows are `workflow_dispatch` — manually trigger from the Actions tab.

## Requirements

- Repo secret `OHOS_SYSROOT_URL` pointing to a hosted OHOS NDK sysroot tarball
- Each release contains: `<name>.tar.gz`, `SHA256SUMS`, `BUILD_INFO.txt`

## Consumer side

Main repo `setup_deps.sh` fetches releases via `deps.lock [amcl-prebuilts]` section.
SHA256 of each tarball must match `<name>_sha256` in `deps.lock`.

## License

Per-artifact licenses follow upstream sources:
- libcurl: curl license + OpenSSL Apache-2.0
- libopenal: LGPL-2.0-or-later
- libglfw: BSD-3 (GLFW) + LGPL-2.1 (MobileGlues, dynamically linked)
- lwjgl-natives: BSD-3 (LWJGL)
