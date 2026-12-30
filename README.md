# jinja2.mojo

[![Mojo Forge](https://img.shields.io/badge/Mojo_Forge-jinja2--mojo-0ea5e9)](https://prefix.dev/channels/mojo-forge/packages/jinja2-mojo) [![CI](https://github.com/magmalake/jinja2.mojo/actions/workflows/ci.yml/badge.svg)](https://github.com/magmalake/jinja2.mojo/actions/workflows/ci.yml)

Part of [**magmalake**](https://magmalake.org) — data lake building blocks in Mojo.

A Mojo implementation of the **Jinja2 subset used by chat templates** —
render LLM prompt templates (messages loops, conditionals, filters) without
Python in the loop.

## Install

From [Mojo Forge](https://forge.mojolang.org), in a pixi project:

```sh
pixi workspace channel add https://conda.modular.com/max https://forge.mojolang.org
pixi add "mojo==1.3.0" "https://forge.mojolang.org::jinja2-mojo"
```

The package is `jinja2-mojo`, since `jinja2` is the Python one on conda-forge. The
Mojo module is `jinja2`.

## Test

```sh
pixi run test
```
