[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/cconverse711/awesome-pre-commit/main.svg)](https://results.pre-commit.ci/latest/github/cconverse711/awesome-pre-commit/main)

# Awesome pre-commit

A curated list of awesome [pre-commit](https://pre-commit.com) hooks and related resources.

The official [list of supported hooks](https://pre-commit.com/hooks.html) was previously a [great resource](https://web.archive.org/web/20231005000108/pre-commit.com/hooks) for discovering new hooks. The new suggested approach of [finding hooks](https://pre-commit.com/hooks.html#finding-hooks) works ok, but it can still be difficult to find what you're looking for, or discover new hooks you didn't know you needed. This repo seeks primarily to serve as that resource.

<!-- mdformat-toc start --slug=github --no-anchors --maxlevel=6 --minlevel=2 -->

- [Hooks](#hooks)
  - [C/C++](#cc)
  - [CMake](#cmake)
  - [Dockerfile](#dockerfile)
  - [Documentation](#documentation)
  - [Images](#images)
  - [JSON](#json)
  - [Makefile](#makefile)
  - [Markdown](#markdown)
  - [OpenEmbedded](#openembedded)
  - [Protocol Buffers](#protocol-buffers)
  - [Python](#python)
  - [Typescript & Javascript](#typescript--javascript)
  - [Shell](#shell)
  - [Spellchecking](#spellchecking)
  - [YAML](#yaml)
- [Additional Resources and Tips](#additional-resources-and-tips)
  - [Installing with uv](#installing-with-uv)
  - [Replacements](#replacements)
  - [Tool Setup](#tool-setup)
    - [`additional_dependencies`](#additional_dependencies)
    - [Dev Environments](#dev-environments)

<!-- mdformat-toc end -->

## Hooks

### C/C++

- https://github.com/pre-commit/mirrors-clang-format - Formats C, C++, Objective-C, and Java code
- https://github.com/Takishima/cmake-pre-commit-hooks - Static analysis hooks leveraging `compile_commands.json` for CMake-based projects
  - clang-tidy - Linter
  - cppcheck - Static analyzer
  - include-what-you-use - `#include` linter

### CMake

- https://github.com/cheshirekow/cmake-format-precommit
  - cmake-format - Formatter
  - cmake-lint - Linter
- https://github.com/BlankSpruce/gersemi - Formatter
- https://github.com/cmake-lint/cmake-lint - Linter

### Dockerfile

- https://github.com/AleksaC/hadolint-py - Linter

### Documentation

- https://github.com/adamchainz/blacken-docs - Formats Python code blocks within documentation
- https://github.com/amperser/proselint - Linter

### Images

- https://github.com/shssoichiro/oxipng - PNG optimizer

### JSON

- https://github.com/maresb/check-json5 - Checks JSON syntax (allows comments, trailing commas, etc.)
- https://github.com/python-jsonschema/check-jsonschema - JSON schema validation
- https://github.com/tb91117/kaggle-dataset-pipelines - Lints Kaggle `dataset-metadata.json` against the data files and cover image (hook id: `kaggle-dataset-lint`)

### Makefile

- https://github.com/mrtazz/checkmake - Linter

### Markdown

- https://github.com/hukkin/mdformat - Formatter
- https://github.com/tcort/markdown-link-check - Checks for dead hyperlinks
- https://github.com/lycheeverse/lychee - Checks for dead hyperlinks (faster; works on all text files)
- https://github.com/adrianpeticila/grai-gate-action - Flags AI slop in markdown: flat cadence, em dashes, filler openers

### OpenEmbedded

- https://github.com/priv-kweihmann/oelint-adv - Linting for BitBake files

### Protocol Buffers

- https://github.com/bufbuild/buf
  - buf-generate - Auto-generates source code from proto file
  - buf-breaking - Enforces compatibility when proto file changes
  - buf-lint - Linter
  - buf-format - Formatter
  - buf-dep-update - Updates dependencies
  - buf-dep-prune - Removes unused dependencies
- https://github.com/yoheimuta/protolint - Linter

### Python

- https://github.com/ege-arhan/diffshield - Zero-overhead semantic diff firewall against silent LLM agent deletions

  - diffshield - Semantic AST diff analyzer catching dropped functions, error handlers, and assertions

- https://github.com/charliermarsh/ruff-pre-commit

  - ruff - Linter
  - ruff-format - Formatter

- https://github.com/psf/black

  - black - Formatter
  - black-jupyter - Formatter (for Jupyter Notebooks)

- https://github.com/be-wise-be-kind/thai-lint - Linters for anti-patterns common in AI-generated code; hooks also cover TypeScript, JavaScript and Rust

  - thailint-dry - Cross-file duplicate code detection
  - thailint-srp - Single Responsibility Principle violations
  - thailint-nesting - Excessive nesting depth
  - thailint-magic-numbers - Unnamed numeric literals
  - thailint-lazy-ignores - Linter suppressions added without justification
  - thailint-file-placement - Files outside their allowed directories
  - thailint-file-header - Missing or non-compliant documentation headers

- https://github.com/hamarshehmhmd/spdxify

  - spdxify - Checks `pyproject.toml` / `setup.cfg` license metadata for PEP 639 problems (deprecated license tables and `License ::` classifiers, non-SPDX license strings, too-old build backends)

- https://github.com/EyalSec/pre-commit-es-python - Run the pytest suite under es-python, which reports outside input that reaches a SQL query, shell command, file path or deserializer

  - es-python-pytest - Runs `es-python -m pytest` before a push
  - es-python-gate - Same run, and stops the push on a finding of high severity or above

### Typescript & Javascript

- https://github.com/bneijt/deno-pre-commit - Deno hooks for formatting, linting, and testing
  - deno-fmt - Formatter
  - deno-lint - Linter/fixer
  - deno-fmt-check - Formatting checker
  - deno-lint-check - Linter
  - deno-test-system - Test runner

### Shell

- https://github.com/MaxWinterstein/shfmt-py - Formatter
- https://github.com/shellcheck-py/shellcheck-py - Linter
- https://github.com/openstack/bashate - Linter/style checker
- https://github.com/lovesegfault/beautysh - Formatter

### Spellchecking

- https://github.com/crate-ci/typos - Spell checker/fixer
  - Alternatively, use https://github.com/adhtruong/mirrors-typos to avoid [autoupdate issues](https://github.com/crate-ci/typos/issues/390)
- https://github.com/YuniqueUnic/autocorrect-pre-commit - Linter/formatter for CJK copywriting, spacing, words, and punctuation
  - autocorrect-fix - Formatter/fixer
  - autocorrect-lint - Linter

### YAML

- https://github.com/mschuett/yaml-shellcheck
  - yaml-shellcheck - Lints shell scripts in yaml files (such as .gitlab-ci.yml)
- https://github.com/google/yamlfmt - Formatter
- https://github.com/adrienverge/yamllint - Linter

## Additional Resources and Tips

### Installing with uv

Use uv to speed up installation of python-based hooks:

```bash
uv tool install pre-commit --with pre-commit-uv
```

For more information, refer to
https://adamj.eu/tech/2025/05/07/pre-commit-install-uv/

### Replacements

- [prek](https://github.com/j178/prek)
  - Faster
  - Uses less disk space
  - Other enhancements

### Tool Setup

When using pre-commit on a development team, it is important for all developers to be using the same versions of the tools that their pre-commit hooks depend on. For many hooks, pre-commit will automatically bootstrap the appropriate package manager (if needed) and install the tools into a Python virtual environment for you; unfortunately other hooks rely on system-installed tools that pre-commit must assume are available. To work around this, there are several options:

#### `additional_dependencies`

When you need to use a hook whose [language](https://pre-commit.com/#supported-languages) supports the [`additional_dependencies`](https://pre-commit.com/#config-additional_dependencies) property, check if the language's package manager has an implementation of the tool, and specify it there. This is somewhat common for Python.

As an example, the hooks for the https://github.com/pocc/pre-commit-hooks repo will not install the tools automatically. But many of the tools can be installed automatically by pre-commit via pip, just by adding the appropriate values to `additional_dependencies`, such as [`clang-format`](https://pypi.org/project/clang-format/) or [`clang-tidy`](https://pypi.org/project/clang-tidy/) -- just remember to pin the package version!

#### Dev Environments

Set up a dev environment containing your desired pre-commit hook dependencies (as well as other dependencies) using one of the available options:

- [Dev Containers](https://containers.dev/)
  - Docker-based
  - Integrates into popular code editors
- [Nix](https://nix.dev/) Package Manager
- [Devbox](https://www.jetify.com/devbox/)
  - Nix-based (but more user-friendly)
  - Can be hosted in the Cloud
  - Can generate Dev Container definitions and Dockerfiles
- [Pixi](https://pixi.sh)
  - Conda-based

When using a non-Docker-based dev environment, it is highly recommended to use [direnv](https://direnv.net/) (or similar) to automatically activate your dev environment when you enter your project's directory.
