# Spelunk

Spelunk is a terminal tool for inspecting what PyTorch models are doing internally.
It captures activations from selected layers, stores them in a local `.spelunk` run, runs a few sanity checks, and lets you inspect the results from the CLI or a TUI.

It is built for people who train or debug neural networks and want a faster path from “the model ran” to “I can see what changed inside it.”

## Install

The package name is `spelunk-ml`. The command and Python import are both `spelunk`.

```bash
python -m pip install "spelunk-ml[pytorch,arrays,datasets]"
```

Homebrew packages the base CLI. See the [installation guide](docs/INSTALL.md#homebrew)
for that option. The pip command above includes the dependencies for this demo.

## Quickstart

Clone the example model and generate four sample inputs. Run these commands in the
same Python environment where you installed Spelunk:

```bash
git clone https://github.com/sre0089/spelunk.git
cd spelunk
python examples/generate_samples.py
spelunk capture examples/capture.json
spelunk scan runs/tiny-autoencoder.spelunk
spelunk open runs/tiny-autoencoder.spelunk
```

In the TUI, press `i` to inspect a feature or `?` for shortcuts. The
[example walkthrough](examples/README.md) also covers layer discovery and reports.

## Use Your Own Model

Spelunk loads models through a small Python factory function:

```python
# model_factory.py
import torch


def build_model() -> torch.nn.Module:
    return torch.nn.Sequential(torch.nn.Linear(8, 4), torch.nn.ReLU())
```

With eight input features per sample saved in `samples.npy`, capture the linear layer
with the following command.

```bash
spelunk quickstart \
  --run runs/experiment.spelunk \
  --model-path model_factory.py \
  --factory build_model \
  --dataset samples.npy \
  --layers 0
```

If your weights are saved separately, add:

```bash
--checkpoint-path weights.pt
```

## What Spelunk Shows

- layer statistics such as activation mean, standard deviation, min, and max
- activation health diagnostics for sparsity, dead features, saturation, and outliers
- feature-level statistics and top examples
- Markdown and JSON reports
- metric deltas between two captured runs
- a local TUI for browsing runs, diagnostics, reports, and comparisons

## Current Scope

Spelunk is an early local-first tool. It currently focuses on PyTorch models, local datasets, local run folders, and terminal workflows. It does not require a server, hosted storage, or notebook integration.

The main rough edge is that you need to provide a Python model factory and choose the layers you want to capture. Use `spelunk layers` first if you are unsure what the layer names are.

## Documentation

- [Getting Started](docs/GETTING_STARTED.md)
- [Install](docs/INSTALL.md)
- [CLI Reference](docs/CLI_REFERENCE.md)
- [Capture Configs](docs/CAPTURE_CONFIG.md)
- [Diagnostics](docs/DIAGNOSTICS.md)
- [Python API](docs/PYTHON_API.md)
- [Storage Format](docs/STORAGE_FORMAT.md)
- [Contributing](docs/CONTRIBUTING.md)
- [Release notes](https://github.com/sre0089/spelunk/releases)
- [Support](SUPPORT.md)
- [Security](SECURITY.md)

## Development

```bash
python -m pip install -e ".[dev,pytorch,arrays,datasets,tui]"
python -m pytest
python -m ruff check .
python -m mypy
```
