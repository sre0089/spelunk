# Inspect a tiny autoencoder

Start in the repository root using Python 3.11 or later. The dataset generator writes
four input vectors to `examples/samples.npy`.

```bash
python -m pip install -e ".[pytorch,arrays,datasets]"
python examples/generate_samples.py
spelunk layers --model-path examples/model_factory.py --factory build_model
```

The model has two linear layers, `encoder` and `decoder`. Capture the encoder
activations, run diagnostics, and generate reports in one command:

```bash
spelunk quickstart \
  --run runs/tiny-autoencoder.spelunk \
  --model-path examples/model_factory.py \
  --factory build_model \
  --dataset examples/samples.npy \
  --layers encoder
spelunk open runs/tiny-autoencoder.spelunk
```

Press `i` to inspect a feature, `r` to preview a report, or `q` to quit.
You can also inspect the same run from the shell:

```bash
spelunk scan runs/tiny-autoencoder.spelunk
spelunk inspect runs/tiny-autoencoder.spelunk --layer encoder --feature 0
spelunk report runs/tiny-autoencoder.spelunk --format markdown
spelunk report runs/tiny-autoencoder.spelunk --format json
```

For config-based capture, use `spelunk capture examples/capture.json` or
`spelunk capture examples/capture.toml`. Both configs target the same run as the
quickstart. To make another capture, set the config's `run` to a fresh path.
