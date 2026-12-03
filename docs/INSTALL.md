# Install Spelunk

Spelunk is published as the package `spelunk-ml`.

The installed command is:

```bash
spelunk
```

The Python import is:

```python
import spelunk
```

## pip

```bash
python -m pip install spelunk-ml
```

For local capture workflows with PyTorch and array datasets:

```bash
python -m pip install "spelunk-ml[pytorch,arrays,datasets]"
```

Verify:

```bash
spelunk --version
spelunk doctor
```

## Homebrew

The tap installs the base CLI. For the capture walkthrough, use the pip command above
with the PyTorch and array dependencies.

```bash
brew install sre0089/spelunk/spelunk-ml
spelunk --version
spelunk doctor
```

## From source

```bash
git clone https://github.com/sre0089/spelunk.git
cd spelunk
python -m pip install -e ".[dev,pytorch,arrays,datasets]"
```
