# Building py4godot with a Custom Python Version

py4godot pulls a prebuilt Python from astral-sh's [python-build-standalone](https://github.com/astral-sh/python-build-standalone) releases. The version is controlled by four variables at the top of `config.py`. PR [#219](https://github.com/niklas2902/py4godot/pull/219) is exactly the example of how to change them — diffing `cpython-3.14.4` → `cpython-3.10.20` and `astral_sh_release` from `20260414` → `20260408`.

## 1. Clone and set up the environment

```bash
git clone https://github.com/niklas2902/py4godot.git
cd py4godot

# Use a Python >= 3.11 here — this is the *host* Python that runs the build
# scripts, NOT the Python that gets bundled into the plugin.
python3 -m venv venv
source venv/bin/activate           # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Pick the astral-sh release and Python version

Browse [astral-sh/python-build-standalone releases](https://github.com/astral-sh/python-build-standalone/releases) and pick a release tag (the date string, e.g. `20260408`) that contains the CPython version you want.

Inside that release, find an asset named like `cpython-<X.Y.Z>+<release>-<triple>-...tar.zst`. The bits you care about are:

- `<X.Y.Z>` — the full Python version, e.g. `3.10.20`
- the major.minor — e.g. `3.10`
- the release tag — e.g. `20260408`

## 3. Edit `config.py`

Open `config.py` at the repo root and edit the first four lines. Using the PR's example values:

```python
python_ver = "cpython-3.10.20"
python_ver_short = "python3.10"
python_version_number = "3.10.20"
output_dir = "build/final"
python_dir = "python_files"
core_folder = "core"
meson_dir = "build_meson"
download_godot_dir = "godot_zipfile.zip"
dir_godot_extract_to = "godot"
astral_sh_release = "20260408"
```

The pattern, generalized:

| Variable | Format | Example |
| --- | --- | --- |
| `python_ver` | `cpython-X.Y.Z` | `cpython-3.12.7` |
| `python_ver_short` | `pythonX.Y` | `python3.12` |
| `python_version_number` | `X.Y.Z` | `3.12.7` |
| `astral_sh_release` | the release tag (date) | `20241016` |

All four must agree — `python_ver_short` is just the major.minor of `python_ver`, and `python_version_number` is just `python_ver` without the `cpython-` prefix. `astral_sh_release` must be a release tag where that exact `cpython-X.Y.Z` build exists.

## 4. Build

```bash
python generate.py
python cythonize_files.py

# Linux
python build.py --target_platform=linux64 --compiler=gcc

# Windows
python build.py --target_platform=windows64 --compiler=msvc
```

If you're on host Python 3.12+ on Linux and Cython complains about missing `distutils`, run `pip install setuptools && python copy_distutils.py` before `cythonize_files.py` — this is a host-side workaround, unrelated to the bundled Python version.

The output appears in `build/final`.

## Pitfalls worth flagging

- The host Python (the one in your venv) and the bundled Python (the one in `config.py`) are independent. The host just needs to be >= 3.11 to run the build scripts; what ships in the plugin is whatever `config.py` points at.
- Not every CPython version exists in every astral-sh release. If the build fails to download Python, double-check that the asset `cpython-<python_version_number>+<astral_sh_release>-...` actually exists on the release page for your target platform.
- If you want to verify the final URL the build will hit, the asset naming convention is `cpython-{python_version_number}+{astral_sh_release}-{triple}-install_only.tar.gz` (or similar) on the release page.