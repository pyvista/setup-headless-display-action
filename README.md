# 📺 Setup Headless Display Action

Setup a headless display on Linux and Windows (not needed on MacOS)

```yml
- name: Setup headless display
  uses: pyvista/setup-headless-display-action@v3
```

## 🚀 Usage

```yml
name: Tests that require virtual display

on:
  pull_request:
  workflow_dispatch:
  push:
    tags:
      - "*"
    branches:
      - main

jobs:
  test:
    strategy:
      matrix:
        os: [macos-latest, ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: pyvista/setup-headless-display-action@v3
```

### Options

- `qt` (default `false`): set to `true` to install libraries required for Qt
  on Linux, e.g.:

  ```yml
      - uses: pyvista/setup-headless-display-action@v3
        with:
          qt: true
  ```

- `pyvista` (default `true`): set to `false` if you don't want to set env
  vars to use PyVista in offscreen mode.

- `wm` (default `false`): Installs and starts a window manager on Linux. Set to
  `herbstluftwm` for a window manager on top of the Xvfb display, or to
  `weston` for a headless Wayland session *instead of* Xvfb, e.g.:

  ```yml
      - uses: pyvista/setup-headless-display-action@v3
        with:
          qt: true
          wm: weston
  ```

  `weston` is the odd one out, because a Wayland compositor replaces the
  display server rather than running on top of one. It starts headless
  [Weston](https://gitlab.freedesktop.org/wayland/weston) on the GL renderer
  and exports `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, `XDG_SESSION_TYPE=wayland`,
  and `QT_QPA_PLATFORM=wayland`, plus `LIBGL_ALWAYS_SOFTWARE=1` and
  `GALLIUM_DRIVER=llvmpipe` because the runners have no GPU and a Wayland
  client cannot fall back to OSMesa the way an X11 one can. The compositor log
  is left at `$WESTON_LOG`.

  No X server is started in that mode and `DISPLAY` is left unset, so a Qt
  binding missing its Wayland platform plugin fails loudly instead of quietly
  testing xcb.

  Only Linux is affected; on macOS and Windows this input is ignored.

- `mesa3d-release` (default `24.3.0`): set to a specific release to install
  that version of Mesa3D. This is only applicable for Windows. For example,
  to install Mesa3D 21.2.5:

  ```yml
      - uses: pyvista/setup-headless-display-action@v3
        with:
          mesa3d-release: 21.2.5
  ```

  You can also use `latest` to use the latest release version.

- `install-mesa3d-offscreen` (default `true`): installs the
  offscreen version of Mesa3D on Windows. This is only applicable for Windows.
  This will also set the `VTK_DEFAULT_OPENGL_WINDOW` environment variable to
  `vtkOSOpenGLRenderWindow` based on the [VTK Runtime settings](https://docs.vtk.org/en/latest/advanced/runtime_settings.html),
  and `LP_NUM_THREADS` to `0` so that llvmpipe renders on the calling thread;
  with its rasterizer threads active, a process that rendered can hang at exit.
  For example:

  ```yml
      - uses: pyvista/setup-headless-display-action@v3
        with:
          install-mesa3d-offscreen: true
  ```

- `cache` (default `false`): set to `true` to cache the `.deb` files the
  action installs on Linux with [`actions/cache`](https://github.com/actions/cache).
  On a cache hit the packages are installed straight from those files, without
  `apt-get update` and without contacting any mirror, so a mirror outage no
  longer fails the job. If installing from the cache fails for any reason, the
  action falls back to downloading as usual. For example:

  ```yml
      - uses: pyvista/setup-headless-display-action@v3
        with:
          qt: true
          cache: true
  ```

  The key covers the requested packages and every package already installed on
  the runner, so each new runner image (usually weekly on GitHub-hosted
  runners) downloads once and saves a new entry. GitHub runs the same image
  version on Azure and on AWS hosts with different packages installed, so
  expect an entry for each, and a job on a system nobody has cached yet still
  needs the mirrors. The entry holds the packages
  the image lacked plus newer versions of some it already had (Mesa, mostly).
  On GitHub-hosted runners that is about 15–30 MB with `qt: true` on x86_64
  and about 80 MB with `wm: weston` on arm64. It counts against your
  repository's 10 GB cache quota, which is why this is opt-in. Caches
  saved by pull request runs are only visible to that pull request, so let a
  run on your default branch fill it.

  On macOS and Windows this input is ignored.

- `cache-key-prefix` (default `setup-headless-display-apt`): prefix of the
  cache key; change it to start from an empty cache.

### Outputs

- `cache-hit`: `true` if the Linux packages were installed from the cache
  without network access, `false` otherwise.
- `cache-key`: the cache key used on Linux when `cache` is `true`, empty
  otherwise. It is set even when the install fails, so a later step can look
  up whether an entry for it exists.

### 🖼️ PyVista Example

```yml
name: Workflow that uses PyVista for plotting

on:
  pull_request:
  workflow_dispatch:
  push:
    tags:
      - "*"
    branches:
      - main

jobs:
  test:
    strategy:
      matrix:
        os: [macos-latest, ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: pyvista/setup-headless-display-action@v3
      - uses: actions/setup-python@v5
        with:
          python-version: 3.12
      - run: pip install pyvista
      - run: python -c "import pyvista;pyvista.Sphere().plot(screenshot='${{ matrix.os }}-sphere.png')"
      - uses: actions/upload-artifact@v4
        with:
          name: sphere
          path: ${{ matrix.os }}-sphere.png
```
