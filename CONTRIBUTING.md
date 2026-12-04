# Contributing

Thanks for helping improve the AI/ML API plugin for Hermes Agent.

## Report a bug or request a feature

Open an [issue](https://github.com/aimlapi/hermes-provider-aimlapi/issues/new/choose). For a bug, include your Hermes version (`hermes --version`), the plugin version, and what you expected versus what happened. Never paste API keys.

Security problems: do not open a public issue, see [SECURITY.md](SECURITY.md).

## Development setup

```bash
git clone https://github.com/aimlapi/hermes-provider-aimlapi.git
cd hermes-provider-aimlapi
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

The plugin uses only the Python standard library. Please do not add runtime dependencies.

## Before you open a pull request

- Run the tests (command above) and, with Hermes installed, `hermes plugins validate --install-deps aimlapi`.
- Keep changes focused: one topic per pull request.
- Update `CHANGELOG.md` and the README when behaviour changes.
- If you change what the plugin sends over the network or stores, update the "What the plugin sends where" section of the README in the same pull request. The Hermes plugin catalog requires this disclosure to stay accurate.

## Plugin catalog rules to keep in mind

- No self-updating code, no shell commands, no background processes.
- Credentials are read only through Hermes routes.
- Declared capabilities must match what the plugin registers.

## License

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE).
