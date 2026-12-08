# Contributing to sylph

Thanks for taking the time to help. This guide applies to every repository in the sylph-browser organization.

## Before you start

Check the [project board](https://github.com/orgs/sylph-browser/projects/1) and the open issues first, so you don't duplicate work someone has already picked up. For anything larger than a small fix, open an issue and describe what you want to change before you write the code. That way we can agree on the approach early.

By taking part you agree to follow the [code of conduct](CODE_OF_CONDUCT.md).

## Setting up

All sylph projects are Rust workspaces built with the stable toolchain. Install Rust with [rustup](https://rustup.rs), clone the repository, and run:

```sh
cargo build
cargo test --workspace
```

Each repository's README lists anything extra it needs.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the change focused on one thing. Unrelated cleanups belong in their own pull request.
3. Add or update tests when you change behaviour.
4. Run the same checks as CI before you push:

   ```sh
   cargo fmt --all --check
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   ```

5. Open a pull request against `main` and fill in the template.

## Code style

- `rustfmt` decides formatting. Don't fight it.
- Clippy warnings fail CI, so fix them rather than silence them. If an `allow` is really needed, add a one-line comment that says why.
- Write code comments in English and keep them rare. A comment should explain something the code can't, such as a workaround or a non-obvious constraint.

## Commit messages

Write the subject line in the imperative mood ("Add tab drag and drop", not "Added..."), keep it under about 70 characters, and use the body to explain why the change is needed when that isn't obvious.

## Licence

sylph is licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). By submitting a contribution you agree that it is licensed under the same terms.
