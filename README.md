# Clay Graph C++20 Extension Template (`clay-plugin-template`)

[![CI](https://github.com/claygraph/clay-plugin-template/actions/workflows/ci.yml/badge.svg)](https://github.com/claygraph/clay-plugin-template/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Click **Use this template** on GitHub to start a cross-platform native C++20 extension for [Clay Graph](https://github.com/claygraph) (Host ABI 1.0).

## Quickstart

1. Update `id`, `displayName`, and `repository` in [`clay-plugin.json`](clay-plugin.json).
2. Update `PACKAGE_ID` in [`CMakeLists.txt`](CMakeLists.txt).
3. Implement your commands, tools, custom prims, deformers, GPU compute passes, mesh operators, rig solvers, retarget/animation modifiers, procedural render primitives, or shaders in [`Native/src/extension.cpp`](Native/src/extension.cpp) against [`claygraph/clay-sdk`](https://github.com/claygraph/clay-sdk).
4. Push to GitHub — CI automatically builds & validates your plugin on Windows, Linux, and macOS via [`claygraph/actions`](https://github.com/claygraph/actions).
