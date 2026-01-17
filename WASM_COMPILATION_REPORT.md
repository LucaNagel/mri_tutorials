# WASM Compilation Report for BlochSimulator

## 1. Task
**Objective:** Run the `blochsimulator` Python package inside a web browser to power interactive Quarto notebooks on GitHub Pages.
**Constraint:** The package contains C/Cython extensions (`bloch_core_modified.c`), which cannot run natively in the browser. They must be compiled to **WebAssembly (WASM)**.

## 2. Current Implementation Status
- **Package Structure:** Standard Python structure with `setup.py` and `pyproject.toml`.
- **Extension Code:** Uses Cython (`.pyx`) wrapping a C core (`.c`).
- **Dependencies:** Includes heavy GUI libraries (`PyQt5`, `pyqtgraph`) in `pyproject.toml` which are **incompatible** with the browser environment.
- **Compilation:** Currently configured for native compilation (GCC/Clang/MSVC) with OpenMP (multi-threading) support.

## 3. The Goal
Produce a **Pyodide-compatible wheel** (`.whl` file) that can be loaded by the Quarto Live engine.

**Requirements for the Wheel:**
1.  **Platform:** `emscripten-wasm32` (not `manylinux` or `macosx`).
2.  **Dependencies:** Must **not** require `PyQt5` or `PyOpenGL` at runtime in the browser (headless mode).
3.  **Threading:** Should ideally be single-threaded (disable OpenMP) for initial compatibility. Browser threading requires complex `Cross-Origin-Opener-Policy` headers that are difficult to configure on standard GitHub Pages.

## 4. Execution Plan (How to Reach the Goal)

### Step 1: Modify `pyproject.toml` & `setup.py`
We need to ensure the build system handles the Emscripten environment correctly.
*   **Action:** Make GUI dependencies optional. Pyodide will crash if it tries to pip-install `PyQt5`.
*   **Action:** Update `setup.py` to detect Emscripten (usually via `EMSCRIPTEN` env var or `sys.platform`) and **disable OpenMP** flags (`-fopenmp`) for WASM builds.

### Step 2: Create GitHub Action for Building
We will create a `.github/workflows/build_wasm.yml` file.
*   **Tool:** Use the `pyodide-build` toolchain.
*   **Process:**
    1.  Checkout code.
    2.  Set up Python.
    3.  Install `pyodide-build`.
    4.  Run `pyodide build` to generate the `.whl`.
    5.  Upload the `.whl` as a build artifact.

### Step 3: Deploy to GitHub Pages
*   **Action:** The build artifact must be placed in a directory accessible to the website (e.g., `bloch_sim_gui/dist/`).
*   **Automation:** The GitHub Action can commit the built wheel to a specific branch (e.g., `gh-pages`) or the website build process can download it.

### Step 4: Configure Quarto
*   **Action:** Update `index.qmd` or `_quarto.yml` to load the local wheel.
    ```yaml
    live:
      packages:
        - numpy
        - matplotlib
        - ./blochsimulator-1.0.8-cp311-cp311-emscripten_3_1_46_wasm32.whl
    ```

## 5. Potential Pitfalls

### A. Dependency Hell
**Risk:** The package lists `PyQt5` as a required dependency.
**Mitigation:** We must move `PyQt5` to `project.optional-dependencies` (e.g., `pip install blochsimulator[gui]`) so the base install is headless.

### B. OpenMP / Threading
**Risk:** The current C code uses `#include <omp.h>`. Emscripten *can* support pthreads, but it requires specific headers (`SharedArrayBuffer`). If these headers are missing on GitHub Pages, the site will fail to load.
**Mitigation:** Compile with OpenMP disabled (Single-threaded). We need to ensure the C code has `#ifdef _OPENMP` guards (it currently does, which is good!).

### C. Numpy ABI Mismatch
**Risk:** The version of Numpy used to *build* the wheel must be compatible with the version running in Quarto Live (Pyodide).
**Mitigation:** `pyodide build` usually handles this by building against the Pyodide ABI, but we should pin a broadly compatible Numpy version if issues arise.

### D. File Size
**Risk:** WASM binaries can be large.
**Mitigation:** `blochsimulator` is small, so this should not be an issue.

## 6. Next Immediate Steps
1.  **Refactor Dependencies:** Move GUI deps to `optional-dependencies` in `pyproject.toml`.
2.  **Update Setup:** Modify `setup.py` to disable OpenMP when building for Emscripten.
3.  **CI Pipeline:** Write the GitHub Action.
