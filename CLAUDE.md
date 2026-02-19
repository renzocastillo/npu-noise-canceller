# CLAUDE.md — AI Assistant Guide for npu-noise-canceller

This document provides guidance for AI assistants (such as Claude) working on the `npu-noise-canceller` codebase. It covers the project purpose, repository structure, development workflows, and conventions to follow.

---

## Project Overview

`npu-noise-canceller` is a noise cancellation project targeting Neural Processing Units (NPUs). The goal is to leverage NPU hardware acceleration for real-time audio noise suppression, enabling efficient, low-latency noise cancellation on devices with dedicated AI accelerators.

---

## Repository Structure

```
npu-noise-canceller/
├── CLAUDE.md               # This file — AI assistant guide
├── README.md               # Project overview and quickstart
├── src/                    # Source code
│   ├── core/               # Core DSP and model inference logic
│   ├── npu/                # NPU-specific backend and driver integration
│   ├── audio/              # Audio I/O, capture, and playback
│   └── utils/              # Shared utilities, logging, config
├── models/                 # Pretrained and exported noise cancellation models
│   ├── onnx/               # ONNX format models
│   └── tflite/             # TensorFlow Lite models for NPU targets
├── tests/                  # Test suites
│   ├── unit/               # Unit tests per module
│   ├── integration/        # End-to-end pipeline tests
│   └── benchmarks/         # Performance and latency benchmarks
├── scripts/                # Helper scripts (build, deploy, convert models)
├── docs/                   # Architecture docs, API references
├── configs/                # Default and per-device configuration files
└── third_party/            # Vendored dependencies or submodules
```

> **Note:** This structure is aspirational and will evolve as the project grows. Update this section when the actual layout changes.

---

## Development Setup

### Prerequisites

- **OS:** Linux (Ubuntu 22.04+ recommended) or macOS
- **Python:** 3.10+
- **C++ toolchain:** GCC 12+ or Clang 15+ (if native extensions exist)
- **NPU SDK:** Install the vendor-specific NPU SDK (e.g., Qualcomm AI Engine SDK, Intel OpenVINO, or MediaTek APU SDK) as needed for the target hardware
- **Audio libraries:** PortAudio or ALSA (Linux), CoreAudio (macOS)

### Initial Setup

```bash
# Clone the repository
git clone <repo-url>
cd npu-noise-canceller

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# (Optional) Install development dependencies
pip install -r requirements-dev.txt

# Run initial sanity check
python -m pytest tests/unit/ -q
```

---

## Build & Run

### Running the Noise Canceller

```bash
# CPU fallback mode (no NPU required)
python src/main.py --backend cpu --input mic --output speaker

# NPU-accelerated mode
python src/main.py --backend npu --device <device-id> --input mic --output speaker

# Process a file
python src/main.py --input path/to/noisy.wav --output path/to/clean.wav
```

### Build Native Extensions (if applicable)

```bash
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

---

## Testing

Always run tests before committing. The test suite is organized into three tiers:

### Unit Tests

```bash
pytest tests/unit/ -v
```

### Integration Tests

```bash
pytest tests/integration/ -v
```

### Benchmarks

```bash
pytest tests/benchmarks/ -v --benchmark-only
```

### Full Suite

```bash
pytest tests/ -v
```

### Test Conventions

- Test files follow the naming pattern `test_<module>.py`
- Each module in `src/` should have a corresponding test file in `tests/unit/`
- Use `pytest` fixtures for shared setup/teardown
- Mock NPU hardware calls in unit tests — do not require physical NPU hardware to pass unit tests
- Integration tests may require hardware; mark them with `@pytest.mark.hardware` and skip them in CI if no NPU is present

---

## Code Style & Conventions

### Python

- **Formatter:** `black` (line length 100)
- **Linter:** `ruff` or `flake8`
- **Type hints:** Required on all public functions and class methods
- **Docstrings:** Google-style docstrings on all public APIs

```bash
# Format
black src/ tests/

# Lint
ruff check src/ tests/
# or
flake8 src/ tests/

# Type-check
mypy src/
```

### C++ (if applicable)

- Follow Google C++ Style Guide
- Use `clang-format` with the project's `.clang-format` config
- Prefer `std::unique_ptr` / `std::shared_ptr` over raw pointers

### General Conventions

- **No magic numbers:** Define constants in `src/utils/constants.py` (or a dedicated header)
- **Config over code:** Hardware-specific parameters (sample rate, chunk size, model path) belong in `configs/`, not hardcoded in source
- **Logging:** Use the project logger (`from utils.logging import get_logger`), not `print()`
- **Error handling:** Raise descriptive exceptions; never silently swallow errors

---

## Architecture Notes

### Processing Pipeline

```
Audio Input → Pre-processing (resampling, framing)
           → Feature Extraction (mel-spectrogram / RNNoise features)
           → NPU Inference (noise mask prediction)
           → Post-processing (mask application, overlap-add)
           → Audio Output
```

### Backend Abstraction

The `src/npu/` directory provides an abstract `NPUBackend` interface. Concrete implementations exist per vendor:

| Backend      | Class                 | Notes                              |
|--------------|-----------------------|------------------------------------|
| CPU fallback | `CPUBackend`          | Always available; no acceleration  |
| Qualcomm QNN | `QNNBackend`          | Requires Qualcomm AI SDK           |
| Intel OpenVINO | `OpenVINOBackend`   | Requires OpenVINO runtime          |
| MediaTek APU | `MTKAPUBackend`       | Requires MTK NeuroPilot SDK        |

When adding a new backend:
1. Subclass `NPUBackend` in `src/npu/<vendor>_backend.py`
2. Register it in `src/npu/__init__.py`
3. Add corresponding unit tests that mock hardware calls
4. Document hardware requirements in `docs/backends.md`

### Model Format

- Models are stored in `models/` in ONNX or TFLite format
- Conversion scripts live in `scripts/convert_model.py`
- Always version models (e.g., `rnnoise_v2_int8.onnx`) and never overwrite an existing model file

---

## Git Workflow

### Branch Naming

| Purpose            | Pattern                         |
|--------------------|---------------------------------|
| Feature            | `feat/<short-description>`      |
| Bug fix            | `fix/<short-description>`       |
| Refactor           | `refactor/<short-description>`  |
| AI/Claude work     | `claude/<description>-<id>`     |
| Documentation      | `docs/<short-description>`      |

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <short summary>

[optional body]
[optional footer]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`

Examples:
```
feat(npu): add Qualcomm QNN backend with INT8 quantization
fix(audio): correct sample rate mismatch in capture pipeline
docs: update CLAUDE.md with backend architecture notes
test(unit): add coverage for CPUBackend edge cases
```

### Pull Request Process

1. Create a feature branch from `main`
2. Implement changes with accompanying tests
3. Ensure all tests pass and linting is clean
4. Open a PR with a clear description of the change and its motivation
5. At least one reviewer approval required before merging
6. Squash-merge into `main`

---

## Configuration

Configuration files live in `configs/`. The project uses a layered config system:

```
configs/
├── default.yaml        # Base defaults
├── cpu.yaml            # CPU backend overrides
├── qnn.yaml            # Qualcomm QNN overrides
└── dev.yaml            # Local development overrides (gitignored)
```

Key configuration parameters:

| Parameter         | Default | Description                              |
|-------------------|---------|------------------------------------------|
| `sample_rate`     | 16000   | Audio sample rate in Hz                  |
| `chunk_size`      | 512     | Audio frames per processing chunk        |
| `model_path`      | auto    | Path to the inference model              |
| `backend`         | `cpu`   | Inference backend (`cpu`, `npu`, etc.)   |
| `log_level`       | `INFO`  | Logging verbosity                        |

---

## CI/CD

The CI pipeline (GitHub Actions or equivalent) runs on every pull request:

1. **Lint:** `ruff` / `flake8`, `black --check`, `mypy`
2. **Unit tests:** `pytest tests/unit/` (no hardware required)
3. **Build check:** Verify native extensions compile cleanly
4. **Coverage:** Fail if coverage drops below threshold (target: 80%)

Hardware-dependent integration tests run on a separate self-hosted runner with an NPU device attached.

---

## Dependency Management

- Python dependencies are pinned in `requirements.txt` (runtime) and `requirements-dev.txt` (dev/test tools)
- Update dependencies deliberately and test thoroughly after any update
- Use `pip-compile` (from `pip-tools`) to regenerate pinned requirements from `requirements.in`

```bash
pip-compile requirements.in -o requirements.txt
pip-compile requirements-dev.in -o requirements-dev.txt
```

---

## Important Files for AI Assistants

When making changes, always consider the impact on these key files:

| File / Directory          | Why it matters                                    |
|---------------------------|---------------------------------------------------|
| `src/npu/__init__.py`     | Backend registry — changes affect all backends    |
| `configs/default.yaml`    | Changing defaults affects all deployments         |
| `tests/unit/`             | Every code change should have corresponding tests |
| `models/`                 | Never delete or overwrite versioned model files   |
| `requirements.txt`        | Changes affect all users' environments            |

---

## Common Tasks for AI Assistants

### Adding a new NPU backend

1. Read `src/npu/__init__.py` and the existing backend interface
2. Create `src/npu/<vendor>_backend.py` implementing `NPUBackend`
3. Register the new backend in `__init__.py`
4. Write unit tests in `tests/unit/test_<vendor>_backend.py` using mocks
5. Update `docs/backends.md` and this CLAUDE.md if the architecture changes

### Adding a new configuration option

1. Add the option to `configs/default.yaml` with a sensible default
2. Parse it in the relevant module (follow existing patterns)
3. Document it in the configuration table above
4. Add a unit test covering the new option

### Debugging audio pipeline issues

- Enable verbose logging: `--log-level DEBUG`
- Use `scripts/record_chunks.py` to capture raw audio chunks for inspection
- Check sample rate consistency between input device, model, and output device

---

## Out of Scope / Do Not Do

- Do not commit model weights or large binary files (>10 MB) to the repository — use Git LFS or an external model registry
- Do not hardcode API keys, device serial numbers, or credentials anywhere in source
- Do not bypass the backend abstraction to call vendor SDKs directly from `src/core/` or `src/audio/`
- Do not modify `requirements.txt` by hand — always use `pip-compile`
