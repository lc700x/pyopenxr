# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

pyopenxr is an unofficial ctypes-based Python binding (package name `xr`) for the OpenXR SDK. Most of the package is generated from the OpenXR C headers.

## Commands

```bash
python -m pip install -e .            # plus pytest; this is what CI does
pytest                                # all tests
pytest tests/test_posef.py            # one file
pytest tests/test_create_info.py::TestCreateInfo::test_default_constructible
```

- `import xr` loads a bundled `openxr_loader`, so it only works on Windows x86_64, Linux (x86_64, aarch64), Android and macOS (universal).
- CI (`.github/workflows/python-package.yml`) runs Python 3.10–3.14 on Ubuntu, Windows and macOS. On Linux it installs Mesa/EGL and Monado, and sets `LIBGL_ALWAYS_SOFTWARE=1` and `EGL_PLATFORM=surfaceless` for the EGL test.
- Tests are `unittest.TestCase` classes and must pass on machines with no OpenXR runtime; see `test_default_constructible2` for how to tolerate `RuntimeUnavailableError`.
- `tox.ini` configures black, flake8, pylint and mypy, but CI does not run them. Its `black src` command reformats files in place, including the generated ones.

## Generated code: edit the generator, not the output

These files in `src/xr/` are overwritten by regeneration: `version.py`, `enums.py`, `constants.py`, `typedefs.py`, `raw_functions.py`, `functions.py`, `exception.py`, and `platform/{windows,linux,android,macos}.py`. A lasting change to any of them has to be made in `src/generate/`.

Everything else in `src/xr/` is handwritten, including `base_struct.py`, `field_helper.py`, `handle.py`, `callback.py`, `custom_functions.py`, `api_layer/` and `utils/`. The generated code imports the first four, so behavior shared by all structs or handles can often be changed there without regenerating.

How the generator is laid out:

- `src/generate/generate_*.py`: one script per output file, printing the module to stdout. Module-level imports and boilerplate in the output come from string literals here.
- `src/generate/xrg/declarations.py`: the core. It turns libclang cursors into code through `*Item` classes (struct, function, enum, ...), with `*ParameterCoder` classes shaping function wrappers and `*FieldCoder` classes shaping struct fields.
- `src/generate/xrg/default_values.py`: overrides for default parameter and field values.
- `src/generate/xrg/{class,function}_docstring_data.py`: source of the docstrings injected into generated classes and functions.
- `src/generate/xrg/headers/`: inputs (`*.h`, `xr.xml`), copied in by CMake and gitignored.

`generate_extensions3.py` and `xrg/store_docstrings.py` relate to the removed `xr.ext` package. The CMake build uses neither.

### Regenerating

Generation runs during the CMake *configure* step. It needs the OpenXR headers, `xr.xml` from an OpenXR-SDK-Source checkout, and libclang 12 (`libclang==12` in the `dev` extra). On macOS it also needs Vulkan headers (`VULKAN_HEADERS_DIR`), and uses the libclang from the pip package.

```bash
cmake -S . -B build -DPYOPENXR_BUILD_BINDINGS=ON
```

- Output is staged in `build/xr/`. Review it there, then add `-DPYOPENXR_OVERWRITE_CURRENT_SOURCE_FILES=ON` to copy it over `src/xr/`.
- Windows generates only `platform/windows.py`; Linux generates `platform/linux.py` and `platform/android.py`; macOS generates `platform/macos.py`. A full update to a new OpenXR version therefore needs all three systems.
- The same step stages the native loader and prebuilt API layers for the current architecture.
- `OPENXR_TAG_SELECTION` (`AS-IS` by default, `LATEST`, or a tag) can check out a different tag in your local OpenXR-SDK-Source and OpenXR-Registry repos.
- The version is `major.minor.(100 * openxr_patch + PYOPENXR_VERSION_PATCH_INCREMENTAL)` plus `PYOPENXR_VERSION_SUFFIX`, which defaults to `a` (pre-release). Set it to an empty string for a release.

Docs: `-DPYOPENXR_BUILD_DOCS=ON` adds a `docs` target that runs Sphinx from `src/docs/` into `docs/`. The HTML in `docs/` is committed build output.

## Runtime architecture

**Call path.** `xr.create_instance()` in `functions.py` calls `raw_functions.xrCreateInstance`, a ctypes function from the bundled loader. The wrapper handles output parameters and the two-call buffer idiom, and returns the results. Extension functions are not in `raw_functions.py`; their wrappers look up a pointer with `get_instance_proc_addr` on each call.

**Handles carry their instance.** That lookup relies on the `.instance` attribute, which wrappers set on the handles they create. `HandleMixin` also uses it to destroy the handle when a `with` block exits. A handle built by hand has no instance, so its `with` block exits without destroying anything.

**Errors.** `check_result()` returns an exception object rather than raising it; callers raise if `is_exception()` is true. Qualified successes (positive non-`SUCCESS` results) also raise by default, controlled by `raise_on_qualified_success` in `exception.py`.

**Structs.** Structs with `type` and `next` fields derive from `BaseXrStructure`. Fields needing conversion are stored with an underscore prefix (`_type`, `_next`, `_create_flags`) and exposed as properties. Count/pointer array pairs accept Python sequences through `field_helper.py`, which infers the count.

**Naming.** The `xr`/`XR_` prefix is dropped: `xrCreateInstance` → `xr.create_instance`, `XrInstance` → `xr.Instance`, `XR_FORM_FACTOR_HEAD_MOUNTED_DISPLAY` → `xr.FormFactor.HEAD_MOUNTED_DISPLAY`. `xr/__init__.py` re-exports each core submodule's `__all__`, so public names must be listed there.

**API layers.** Importing `xr` adds the bundled layers to `XR_API_LAYER_PATH`. `DynamicApiLayerBase` lets a layer be written in Python: it registers a callback with the small native library built from `src/generate/py_api_layer/` and writes a temporary JSON manifest for the loader.

**Graphics.** `xr.utils` has matrix helpers, session and swapchain helpers, and the abstract `GraphicsContextProvider`. Its GLFW, EGL and PySide6 implementations are in `xr.utils.gl`. OpenXR has no OpenGL binding on macOS; use `xr.utils.metal` (needs PyObjC, the `metal` extra) there.

## Running on macOS

The README explains how to build the MetalVR runtime dylib, which its binary release lacks. To test without a headset, run `metalvrd --driver sim --port N` and start the program with `METALVR_PORT=N` and `XR_RUNTIME_JSON` set to the runtime's manifest. `examples/xr_examples/pink_world_metal.py` exercises the whole path. A local build of the runtime may be in `build/metalvr/` (gitignored).

## Native binaries

- Loader and layer binaries are committed under `src/xr/library/<arch>/` and `src/xr/api_layer/<arch>/`. The `<arch>` names must match between the top-level `CMakeLists.txt`, `platform_folder.py`, and the package list in `pyproject.toml`.
- aarch64 `.so` files must be linked with `-Wl,-z,max-page-size=16384` for 16KB-page kernels. `tests/test_elf_aarch64_artifacts.py` checks this on any host that can import `xr`.
- macOS binaries are universal, stripped with `strip -x` and then ad-hoc signed again (`codesign -f -s -`). The SDK names its macOS API layers `.so` and has no install rule for them, so copy them from its build tree. Build the SDK with `-DBUILD_WITH_SYSTEM_JSONCPP=OFF -DCMAKE_IGNORE_PREFIX_PATH=/opt/homebrew`, or Homebrew's jsoncpp breaks the build.
- On Linux, Android and macOS, `library_path` in the layer JSON manifests must start with `./` because the library sits beside the manifest.
