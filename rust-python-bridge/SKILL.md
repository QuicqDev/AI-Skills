---
name: rust-python-bridge
description: Rust and Python interoperability guidance for AI assistant projects. Use when connecting Rust components to a Python backend with HTTP/WebSocket IPC, subprocess sidecars, PyO3 native extensions, maturin builds, type contracts, serialization, async boundaries, packaging, or performance-sensitive Python-to-Rust extraction.
---

# Rust Python Bridge

## Overview

Use this skill to choose and implement the right boundary between Python backend code and Rust desktop or performance components. Favor simple process/API boundaries before native embedding unless the requirements justify tighter coupling.

## Boundary Decision

Choose the least coupled integration that satisfies the product need:

- Use HTTP or WebSocket when Python is the backend service and Rust/Tauri is the desktop shell.
- Use a sidecar process when the desktop app must start, stop, or bundle the Python backend.
- Use PyO3 and maturin when Python needs to import Rust as a native extension for speed or platform functionality.
- Use a Rust CLI called from Python only for coarse-grained jobs with stable inputs and outputs.
- Avoid embedding Python inside Rust unless plugin behavior, distribution constraints, or existing architecture requires it.

## API Contract Defaults

- Define request and response schemas explicitly. Prefer JSON for service/process boundaries.
- Keep Rust structs serializable with `serde` and Python models typed with Pydantic, dataclasses, or the repo's existing schema layer.
- Put versioning at the boundary for contracts that may change independently.
- Normalize error shapes: machine-readable code, human-readable message, optional details.
- Keep secrets and credentials on the backend side; do not route them through frontend-visible IPC.

## PyO3 And maturin Pattern

Use this shape when Python imports a Rust module:

```rust
use pyo3::prelude::*;

#[pyfunction]
fn normalize_text(input: &str) -> PyResult<String> {
    Ok(input.split_whitespace().collect::<Vec<_>>().join(" "))
}

#[pymodule]
fn assistant_core(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(normalize_text, m)?)?;
    Ok(())
}
```

Check `pyproject.toml` for `maturin` config and match the Python packaging style already in the repo.

## Async And Runtime Boundaries

- Do not block the Tauri UI thread while waiting on Python.
- For service calls, set timeouts and handle backend unavailable states.
- For sidecars, capture stdout/stderr and define readiness/health checks.
- For PyO3 code, keep the Python GIL boundary small and move CPU-heavy work into Rust outside Python object access.

## Verification

Typical checks:

```bash
cargo test
python -m pytest
maturin develop
python -c "import assistant_core; print(assistant_core.normalize_text('a  b'))"
```

Run only the checks that match the chosen integration path and available tooling. State clearly when maturin, Python headers, Rust targets, or platform build tools are missing.
