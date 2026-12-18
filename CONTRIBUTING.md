# Contributing

Thank you for considering a contribution!

## Before you start

- Check existing issues and pull requests to avoid duplicate work.
- For a significant change, open an issue first to discuss the proposed approach.
- Keep changes focused and explain the reason for the change.

## Development setup

Python 3.8 or newer is required. The project has no third-party runtime dependencies.

```bash
git clone https://github.com/<your-github-username>/file-type-identification.git
cd file-type-identification
python -m pip install -e .
```

## Run tests

```bash
python -m unittest discover -s tests -v
```

Please add or update tests when changing detection behaviour. Tests should use temporary files and should not depend on personal files or external services.

## Pull requests

Please include:

- A clear description of the change.
- The reason the change is useful.
- Tests demonstrating the expected behaviour.
- Documentation updates when commands, supported formats or limitations change.

By submitting a contribution, you agree that it may be distributed under this project's MIT License.
