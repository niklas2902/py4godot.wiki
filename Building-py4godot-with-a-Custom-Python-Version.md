<!-- obsidian --><h1 data-heading="Building py4godot with a Custom Python Version">Building py4godot with a Custom Python Version</h1>
<p>py4godot pulls a prebuilt Python from astral-sh's <a href="https://github.com/astral-sh/python-build-standalone" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/astral-sh/python-build-standalone" data-tooltip-position="top">python-build-standalone</a> releases. The version is controlled by four variables at the top of <code>config.py</code>. PR <a href="https://github.com/niklas2902/py4godot/pull/219" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/niklas2902/py4godot/pull/219" data-tooltip-position="top">#219</a> is exactly the example of how to change them — diffing <code>cpython-3.14.4</code> → <code>cpython-3.10.20</code> and <code>astral_sh_release</code> from <code>20260414</code> → <code>20260408</code>.</p>
<h2 data-heading="1. Clone and set up the environment">1. Clone and set up the environment</h2>
<pre><code class="language-bash">git clone https://github.com/niklas2902/py4godot.git
cd py4godot

# Use a Python >= 3.11 here — this is the *host* Python that runs the build
# scripts, NOT the Python that gets bundled into the plugin.
python3 -m venv venv
source venv/bin/activate           # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
</code></pre>
<h2 data-heading="2. Pick the astral-sh release and Python version">2. Pick the astral-sh release and Python version</h2>
<p>Browse <a href="https://github.com/astral-sh/python-build-standalone/releases" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/astral-sh/python-build-standalone/releases" data-tooltip-position="top">astral-sh/python-build-standalone releases</a> and pick a release tag (the date string, e.g. <code>20260408</code>) that contains the CPython version you want.</p>
<p>Inside that release, find an asset named like <code>cpython-&#x3C;X.Y.Z>+&#x3C;release>-&#x3C;triple>-...tar.zst</code>. The bits you care about are:</p>
<ul>
<li><code>&#x3C;X.Y.Z></code> — the full Python version, e.g. <code>3.10.20</code></li>
<li>the major.minor — e.g. <code>3.10</code></li>
<li>the release tag — e.g. <code>20260408</code></li>
</ul>
<h2 data-heading="3. Edit &#x60;config.py&#x60;">3. Edit <code>config.py</code></h2>
<p>Open <code>config.py</code> at the repo root and edit the first four lines. Using the PR's example values:</p>
<pre><code class="language-python">python_ver = "cpython-3.10.20"
python_ver_short = "python3.10"
python_version_number = "3.10.20"
output_dir = "build/final"
python_dir = "python_files"
core_folder = "core"
meson_dir = "build_meson"
download_godot_dir = "godot_zipfile.zip"
dir_godot_extract_to = "godot"
astral_sh_release = "20260408"
</code></pre>
<p>The pattern, generalized:</p>

Variable | Format | Example
-- | -- | --
python_ver | cpython-X.Y.Z | cpython-3.12.7
python_ver_short | pythonX.Y | python3.12
python_version_number | X.Y.Z | 3.12.7
astral_sh_release | the release tag (date) | 20241016


<p>All four must agree — <code>python_ver_short</code> is just the major.minor of <code>python_ver</code>, and <code>python_version_number</code> is just <code>python_ver</code> without the <code>cpython-</code> prefix. <code>astral_sh_release</code> must be a release tag where that exact <code>cpython-X.Y.Z</code> build exists.</p>
<h2 data-heading="4. Build">4. Build</h2>
<pre><code class="language-bash">python generate.py
python cythonize_files.py

# Linux
python build.py --target_platform=linux64 --compiler=gcc

# Windows
python build.py --target_platform=windows64 --compiler=msvc
</code></pre>
<p>If you're on host Python 3.12+ on Linux and Cython complains about missing <code>distutils</code>, run <code>pip install setuptools &#x26;&#x26; python copy_distutils.py</code> before <code>cythonize_files.py</code> — this is a host-side workaround, unrelated to the bundled Python version.</p>
<p>The output appears in <code>build/final</code></p>
<h2 data-heading="Pitfalls worth flagging">Pitfalls worth flagging</h2>
<ul>
<li>The host Python (the one in your venv) and the bundled Python (the one in <code>config.py</code>) are independent. The host just needs to be >= 3.11 to run the build scripts; what ships in the plugin is whatever <code>config.py</code> points at.</li>
<li>Not every CPython version exists in every astral-sh release. If the build fails to download Python, double-check that the asset <code>cpython-&#x3C;python_version_number>+&#x3C;astral_sh_release>-...</code> actually exists on the release page for your target platform.</li>
<li>If you want to verify the final URL the build will hit, the asset naming convention is <code>cpython-{python_version_number}+{astral_sh_release}-{triple}-install_only.tar.gz</code> (or similar) on the release page.</li>
</ul># Building py4godot with a Custom Python Version

py4godot pulls a prebuilt Python from astral-sh's [[python-build-standalone](https://github.com/astral-sh/python-build-standalone)](https://github.com/astral-sh/python-build-standalone) releases. The version is controlled by four variables at the top of `config.py`. PR [[#219](https://github.com/niklas2902/py4godot/pull/219)](https://github.com/niklas2902/py4godot/pull/219) is exactly the example of how to change them — diffing `cpython-3.14.4` → `cpython-3.10.20` and `astral_sh_release` from `20260414` → `20260408`.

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

Browse [[astral-sh/python-build-standalone releases](https://github.com/astral-sh/python-build-standalone/releases)](https://github.com/astral-sh/python-build-standalone/releases) and pick a release tag (the date string, e.g. `20260408`) that contains the CPython version you want.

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

|Variable|Format|Example|
|---|---|---|
|`python_ver`|`cpython-X.Y.Z`|`cpython-3.12.7`|
|`python_ver_short`|`pythonX.Y`|`python3.12`|
|`python_version_number`|`X.Y.Z`|`3.12.7`|
|`astral_sh_release`|the release tag (date)|`20241016`|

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

The output appears in `build/final`

## Pitfalls worth flagging

- The host Python (the one in your venv) and the bundled Python (the one in `config.py`) are independent. The host just needs to be >= 3.11 to run the build scripts; what ships in the plugin is whatever `config.py` points at.
- Not every CPython version exists in every astral-sh release. If the build fails to download Python, double-check that the asset `cpython-<python_version_number>+<astral_sh_release>-...` actually exists on the release page for your target platform.
- If you want to verify the final URL the build will hit, the asset naming convention is `cpython-{python_version_number}+{astral_sh_release}-{triple}-install_only.tar.gz` (or similar) on the release page.<!-- obsidian --><h1 data-heading="Building py4godot with a Custom Python Version">Building py4godot with a Custom Python Version</h1>
<p>py4godot pulls a prebuilt Python from astral-sh's <a href="https://github.com/astral-sh/python-build-standalone" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/astral-sh/python-build-standalone" data-tooltip-position="top">python-build-standalone</a> releases. The version is controlled by four variables at the top of <code>config.py</code>. PR <a href="https://github.com/niklas2902/py4godot/pull/219" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/niklas2902/py4godot/pull/219" data-tooltip-position="top">#219</a> is exactly the example of how to change them — diffing <code>cpython-3.14.4</code> → <code>cpython-3.10.20</code> and <code>astral_sh_release</code> from <code>20260414</code> → <code>20260408</code>.</p>
<h2 data-heading="1. Clone and set up the environment">1. Clone and set up the environment</h2>
<pre><code class="language-bash">git clone https://github.com/niklas2902/py4godot.git
cd py4godot

# Use a Python >= 3.11 here — this is the *host* Python that runs the build
# scripts, NOT the Python that gets bundled into the plugin.
python3 -m venv venv
source venv/bin/activate           # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
</code></pre>
<h2 data-heading="2. Pick the astral-sh release and Python version">2. Pick the astral-sh release and Python version</h2>
<p>Browse <a href="https://github.com/astral-sh/python-build-standalone/releases" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/astral-sh/python-build-standalone/releases" data-tooltip-position="top">astral-sh/python-build-standalone releases</a> and pick a release tag (the date string, e.g. <code>20260408</code>) that contains the CPython version you want.</p>
<p>Inside that release, find an asset named like <code>cpython-&#x3C;X.Y.Z>+&#x3C;release>-&#x3C;triple>-...tar.zst</code>. The bits you care about are:</p>
<ul>
<li><code>&#x3C;X.Y.Z></code> — the full Python version, e.g. <code>3.10.20</code></li>
<li>the major.minor — e.g. <code>3.10</code></li>
<li>the release tag — e.g. <code>20260408</code></li>
</ul>
<h2 data-heading="3. Edit &#x60;config.py&#x60;">3. Edit <code>config.py</code></h2>
<p>Open <code>config.py</code> at the repo root and edit the first four lines. Using the PR's example values:</p>
<pre><code class="language-python">python_ver = "cpython-3.10.20"
python_ver_short = "python3.10"
python_version_number = "3.10.20"
output_dir = "build/final"
python_dir = "python_files"
core_folder = "core"
meson_dir = "build_meson"
download_godot_dir = "godot_zipfile.zip"
dir_godot_extract_to = "godot"
astral_sh_release = "20260408"
</code></pre>
<p>The pattern, generalized:</p>

Variable | Format | Example
-- | -- | --
python_ver | cpython-X.Y.Z | cpython-3.12.7
python_ver_short | pythonX.Y | python3.12
python_version_number | X.Y.Z | 3.12.7
astral_sh_release | the release tag (date) | 20241016


<p>All four must agree — <code>python_ver_short</code> is just the major.minor of <code>python_ver</code>, and <code>python_version_number</code> is just <code>python_ver</code> without the <code>cpython-</code> prefix. <code>astral_sh_release</code> must be a release tag where that exact <code>cpython-X.Y.Z</code> build exists.</p>
<h2 data-heading="4. Build">4. Build</h2>
<pre><code class="language-bash">python generate.py
python cythonize_files.py

# Linux
python build.py --target_platform=linux64 --compiler=gcc

# Windows
python build.py --target_platform=windows64 --compiler=msvc
</code></pre>
<p>If you're on host Python 3.12+ on Linux and Cython complains about missing <code>distutils</code>, run <code>pip install setuptools &#x26;&#x26; python copy_distutils.py</code> before <code>cythonize_files.py</code> — this is a host-side workaround, unrelated to the bundled Python version.</p>
<p>The output appears in <code>build/final</code></p>
<h2 data-heading="Pitfalls worth flagging">Pitfalls worth flagging</h2>
<ul>
<li>The host Python (the one in your venv) and the bundled Python (the one in <code>config.py</code>) are independent. The host just needs to be >= 3.11 to run the build scripts; what ships in the plugin is whatever <code>config.py</code> points at.</li>
<li>Not every CPython version exists in every astral-sh release. If the build fails to download Python, double-check that the asset <code>cpython-&#x3C;python_version_number>+&#x3C;astral_sh_release>-...</code> actually exists on the release page for your target platform.</li>
<li>If you want to verify the final URL the build will hit, the asset naming convention is <code>cpython-{python_version_number}+{astral_sh_release}-{triple}-install_only.tar.gz</code> (or similar) on the release page.</li>
</ul># Building py4godot with a Custom Python Version

py4godot pulls a prebuilt Python from astral-sh's [[python-build-standalone](https://github.com/astral-sh/python-build-standalone)](https://github.com/astral-sh/python-build-standalone) releases. The version is controlled by four variables at the top of `config.py`. PR [[#219](https://github.com/niklas2902/py4godot/pull/219)](https://github.com/niklas2902/py4godot/pull/219) is exactly the example of how to change them — diffing `cpython-3.14.4` → `cpython-3.10.20` and `astral_sh_release` from `20260414` → `20260408`.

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

Browse [[astral-sh/python-build-standalone releases](https://github.com/astral-sh/python-build-standalone/releases)](https://github.com/astral-sh/python-build-standalone/releases) and pick a release tag (the date string, e.g. `20260408`) that contains the CPython version you want.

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

|Variable|Format|Example|
|---|---|---|
|`python_ver`|`cpython-X.Y.Z`|`cpython-3.12.7`|
|`python_ver_short`|`pythonX.Y`|`python3.12`|
|`python_version_number`|`X.Y.Z`|`3.12.7`|
|`astral_sh_release`|the release tag (date)|`20241016`|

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

The output appears in `build/final`

## Pitfalls worth flagging

- The host Python (the one in your venv) and the bundled Python (the one in `config.py`) are independent. The host just needs to be >= 3.11 to run the build scripts; what ships in the plugin is whatever `config.py` points at.
- Not every CPython version exists in every astral-sh release. If the build fails to download Python, double-check that the asset `cpython-<python_version_number>+<astral_sh_release>-...` actually exists on the release page for your target platform.
- If you want to verify the final URL the build will hit, the asset naming convention is `cpython-{python_version_number}+{astral_sh_release}-{triple}-install_only.tar.gz` (or similar) on the release page.