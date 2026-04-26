# GitHub CI Artifacts Design

## Goal

Build DSView on Linux, macOS, and Windows in GitHub Actions, and upload one artifact per platform for every push, pull request, and manual workflow run.

## Scope

The first CI version validates native builds and publishes raw install-tree artifacts. It does not create signed installers, AppImage/DMG/MSI packages, or GitHub Releases. Those can be layered on later after the three native builds are stable.

## Architecture

Add a single workflow at `.github/workflows/build.yml` with a matrix over `linux`, `macos`, and `windows`. Each matrix entry owns its dependency installation commands, configure/build shell, packaging command, and artifact name.

All platforms use the same project build path:

- Configure: `cmake -G Ninja -B build -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --config Release`
- Package: collect the CMake install tree into `package/`

Linux uses apt packages for Qt5 and native libraries. macOS uses Homebrew packages and the CMake Homebrew-prefix support already added in `CMakeLists.txt`. Windows uses MSYS2 UCRT64 with MinGW, Qt5, and the required libraries.

## Artifact Strategy

Linux uses `DESTDIR="$PWD/package" cmake --install build --prefix /usr/local` because the current install rules contain absolute Linux destinations such as `/usr/share/applications`. macOS and Windows install into a workspace-local `package` directory with `cmake --install build --prefix "$PWD/package"`.

Artifacts are uploaded with stable names:

- `DSView-linux-x64`
- `DSView-macos-arm64`
- `DSView-windows-x64`

## Verification

Local verification is limited to syntax and repository review because GitHub-hosted Linux and Windows runner environments are not available locally. The workflow itself verifies each platform by running configure, build, install/package, and artifact upload steps.
