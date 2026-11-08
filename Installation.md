# Installation

EzyTools requires **Python 3.10 or newer**. Check your Python version before installing:

```bash
python --version
```

## Install EzyTools

Run this in the same Python environment you use for your Yapper bot:

```bash
python -m pip install ezytools
```

## Check that it works

```bash
python -c "import ezytools; print('EzyTools is ready')"
```

To see which version is installed, run `python -m pip show ezytools`.

## Upgrade EzyTools

```bash
python -m pip install --upgrade ezytools
```

## Common problems

- **`python` is not recognized:** Try `py` on Windows or `python3` on macOS or Linux. Use the same command for installation and for running your bot.
- **`ModuleNotFoundError: No module named 'ezytools'`:** Activate your bot’s virtual environment, then run the install command again.

Once EzyTools is installed, head to the [Quickstart](Quickstart) to build your first command with it.