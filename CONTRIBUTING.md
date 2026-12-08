# Contributing

Thanks for taking a look. Issues and pull requests are welcome on any of my repositories.

## Before you start

- **Bugs:** open an issue with the steps to reproduce, what you expected and what happened. Include the version
  (`--version` where there is one), your OS, and for the llama.cpp tools the model preset you used.
- **Ideas:** open an issue first for anything larger than a small fix, so we can agree on the approach before you
  spend time on it.
- **Security problems:** please don't open a public issue; email **khandelwalv971@gmail.com** instead (see the
  repository's `SECURITY.md`).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the change focused: one fix or feature per pull request.
3. Run the checks the repository's README describes (most have an offline suite that needs no model, and CI runs it
   on every push). Add a check for the behaviour you changed.
4. Follow the existing style: the llama.cpp tools use only the Python standard library, so please don't add
   dependencies without discussing it first.
5. Write a commit message that says what changed and why.

## Code of conduct

Be kind, assume good intent, and keep discussion about the work. Harassment of any kind isn't acceptable.
