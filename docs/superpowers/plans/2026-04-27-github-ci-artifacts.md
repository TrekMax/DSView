# GitHub CI Artifacts Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add GitHub Actions CI that builds DSView on Linux, macOS, and Windows and uploads platform artifacts.

**Architecture:** Use one matrix workflow with platform-specific dependency installation and packaging steps. Keep packaging as raw CMake install trees for the first iteration.

**Tech Stack:** GitHub Actions, CMake, Ninja, Qt5, apt, Homebrew, MSYS2 UCRT64.

---

### Task 1: Add CI Workflow

**Files:**
- Create: `.github/workflows/build.yml`

- [ ] **Step 1: Create the workflow file**

Add a workflow named `Build` with triggers for `push`, `pull_request`, and `workflow_dispatch`. Define three jobs through a matrix: Ubuntu latest, macOS latest, and Windows latest.

- [ ] **Step 2: Add Linux build steps**

Install `build-essential`, `cmake`, `ninja-build`, `pkg-config`, `qtbase5-dev`, `qttools5-dev`, `libglib2.0-dev`, `zlib1g-dev`, `libusb-1.0-0-dev`, `libboost-dev`, `libfftw3-dev`, `python3-dev`, and `libudev-dev`. Configure and build with Ninja. Package with `DESTDIR="$PWD/package" cmake --install build --prefix /usr/local`.

- [ ] **Step 3: Add macOS build steps**

Install `cmake`, `ninja`, `pkg-config`, `glib`, `libusb`, `zlib`, `boost`, `fftw`, `python`, and `qt@5` with Homebrew. Configure and build with Ninja. Package with `cmake --install build --prefix "$PWD/package"`.

- [ ] **Step 4: Add Windows build steps**

Use `msys2/setup-msys2@v2` with UCRT64. Install `git`, `mingw-w64-ucrt-x86_64-toolchain`, `mingw-w64-ucrt-x86_64-cmake`, `mingw-w64-ucrt-x86_64-ninja`, `mingw-w64-ucrt-x86_64-pkgconf`, `mingw-w64-ucrt-x86_64-qt5-base`, `mingw-w64-ucrt-x86_64-glib2`, `mingw-w64-ucrt-x86_64-libusb`, `mingw-w64-ucrt-x86_64-boost`, `mingw-w64-ucrt-x86_64-fftw`, and `mingw-w64-ucrt-x86_64-python`. Configure, build, and install from the MSYS2 shell.

- [ ] **Step 5: Upload artifacts**

Upload `package/` through `actions/upload-artifact@v4` using matrix artifact names.

- [ ] **Step 6: Verify**

Run a YAML/shell review locally and check the workflow file is the only CI implementation change. Full cross-platform validation happens on GitHub-hosted runners after push.
