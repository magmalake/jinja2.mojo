# jinja2.mojo

[![Mojo Forge](https://img.shields.io/badge/Mojo_Forge-jinja2-0ea5e9)](https://prefix.dev/channels/mojo-forge/packages/jinja2) [![CI](https://github.com/magmalake/jinja2.mojo/actions/workflows/ci.yml/badge.svg)](https://github.com/magmalake/jinja2.mojo/actions/workflows/ci.yml)

Part of [**magmalake**](https://magmalake.org) — data lake building blocks in Mojo.

A Mojo implementation of the **Jinja2 subset used by chat templates** —
render LLM prompt templates (messages loops, conditionals, filters) without
Python in the loop.

## Install

From [Mojo Forge](https://forge.mojolang.org), in a pixi project:

```sh
pixi workspace channel add https://conda.modular.com/max https://forge.mojolang.org
pixi add "mojo==1.3.0" "https://forge.mojolang.org::jinja2"
```

Keep the channel in the package name: conda-forge's `jinja2` is the Python library.
An environment can hold only one of the two, so a project that also needs the Python
one, directly or through another package, needs a separate pixi environment for it.

## Test

```sh
pixi run test
```
