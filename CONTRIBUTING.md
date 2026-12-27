# Contributing

Thank you for helping. This guide is for all open source projects of Grove Games. If a repository has its own contribution guide, that one counts there. By taking part you agree to our [code of conduct](https://github.com/grovegs/.github/blob/main/CODE_OF_CONDUCT.md).

## Ways to help

- **Report a bug.** Open an issue in the repository of the project, with the steps that lead to it or a short piece of code. A bug we can repeat is a bug we can fix.
- **Fix something small.** Bugs, unclear texts and wrong documentation can go straight into a pull request.
- **Suggest a feature.** Open an issue first and wait for an answer before you write the code. It would be a pity to turn down finished work.

Security problems never go into an issue. See the [security policy](https://github.com/grovegs/.github/blob/main/SECURITY.md).

## Set up a package

You need the [.NET SDK](https://dotnet.microsoft.com/download) in the version that `global.json` names, and [Node.js](https://nodejs.org) for the formatter of JSON and Markdown.

```bash
dotnet build
dotnet test
```

| Path        | What                                                        |
| ----------- | ----------------------------------------------------------- |
| `src/`      | The library, and its packages for Unity and Godot           |
| `tests/`    | The tests                                                   |
| `sandbox/`  | Small applications to try things with, and benchmarks       |
| `skills/`   | The rules for agents that write code which uses the package |
| `CLAUDE.md` | The rules for the code, for people and agents alike         |

Not every repository has all of them.

## Write the change

- Read `CLAUDE.md` first. It says what the package promises, for example that a path does not allocate.
- A change in behavior needs a test, and a change in the public API needs the README.
- Do not break the public API without agreeing on it in an issue.
- Every new file and folder in a Unity package needs its `.meta`.

### With an AI agent

We work with agents, so your change may be made with one too. The rule is the same as for code you typed: **you understand it, you tried it, and you can explain it.** Write the issue and the pull request for people: short, and only what you checked. We close pull requests whose author cannot answer questions about them.

## Open the pull request

1. Fork the repository and create a branch.
2. Run the checks:

   ```bash
   dotnet build
   dotnet format --verify-no-changes
   dotnet test
   npx prettier --check "**/*.{json,md}"
   ```

3. Keep it to one thing. Two small pull requests are read sooner than one large one.
4. Give it a title in the style of [Conventional Commits](https://www.conventionalcommits.org), such as `fix: keep the order of callbacks`. It becomes the commit, because we squash.
5. Say what changes for the person who uses the project, and how you tried it.

The checks of a first contribution start after a maintainer allows them. What you contribute is under the license of the repository.
