# awesome-clis

A small, opinionated list of command-line tools I actually use for software,
research and agentic workflows. This is a personal toolkit, not an exhaustive
catalogue.

## Agentic work and GitHub

| CLI | What I use it for |
| --- | --- |
| [Codex CLI](https://github.com/openai/codex) | Working with coding agents directly inside a repository. |
| [GitHub CLI (`gh`)](https://github.com/cli/cli) | Pull requests, issues, Actions and GitHub API queries without leaving the terminal. |
| [Bitwarden Secrets Manager CLI (`bws`)](https://bitwarden.com/help/secrets-manager-cli/) | Injecting secrets into trusted local commands without putting values in scripts or shell history. |

## Finding things and moving around

| CLI | What I use it for |
| --- | --- |
| [ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep) | Fast code and text search with useful defaults for repositories. |
| [fzf](https://github.com/junegunn/fzf) | Fuzzy selection for files, history and shell workflows. |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | Jumping to frequently used directories without typing full paths. |
| [bat](https://github.com/sharkdp/bat) | Reading files with syntax highlighting and Git-aware output. |
| [eza](https://github.com/eza-community/eza) | A clearer, Git-aware directory listing. |
| [jq](https://github.com/jqlang/jq) | Inspecting and transforming JSON from APIs and agent tooling. |

## Project toolchains

| CLI | What I use it for |
| --- | --- |
| [uv](https://github.com/astral-sh/uv) | Python environments, locked dependencies, tools and scripts. |
| [Bun](https://github.com/oven-sh/bun) | Fast JavaScript and TypeScript package management and scripting. |
| [direnv](https://github.com/direnv/direnv) | Loading project-specific environment variables when entering a directory. |

## Shell quality of life

| CLI | What I use it for |
| --- | --- |
| [Atuin](https://github.com/atuinsh/atuin) | Searchable shell history across longer-running workflows. |
| [Oh My Posh](https://github.com/JanDeDobbeleer/oh-my-posh) | A compact prompt with useful Git and environment context. |

## What makes a CLI agent-friendly?

The tools I reach for most tend to have a few properties in common:

- a non-interactive path for common operations;
- structured output such as JSON;
- predictable exit codes and useful error messages;
- authentication that works without exposing secrets;
- composable commands that behave well in scripts.

Those qualities make a CLI pleasant for humans and dependable for coding
agents.
