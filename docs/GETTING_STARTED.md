# Getting started

Follow the [autoencoder example](../examples/README.md) to capture activations from a
small PyTorch model. For your own model, create a Python factory function that returns
a `torch.nn.Module`. If the weights live in a separate file, pass `--checkpoint-path`
when capturing.

List the layer names before choosing which activations to record:

```bash
spelunk layers --model-path model_factory.py --factory build_model
```

Use a layer from that output when creating a reusable config. For example, for a layer
named `encoder` and a NumPy array saved as `samples.npy`:

```bash
spelunk init \
  --output spelunk.json \
  --run runs/experiment.spelunk \
  --model-path model_factory.py \
  --dataset samples.npy \
  --layers encoder
spelunk capture spelunk.json
```

Each capture needs a new run directory. See the [capture config reference](CAPTURE_CONFIG.md)
for checkpoint settings and supported dataset formats.
