# Contributing

Use Blood 0.0.24 for code, tests and tools. Keep every fixture fictional. Reproduce the behavior with a request or model test, run the checks in the README, and include the commands and results with your change. Leave local data, secrets and generated build outputs out of the repository.

The starting point is Vampiric Web 0.0.1, full-stack template 2 without WebAssembly. The [generator receipt](.vamp/generators/new.json) identifies the exact starting files by digest. The vendored framework and the lockfile are the build inputs. Preserve their attribution when updating them.

This app is part of the [Hemocortex comparison](https://github.com/maplepreneur/hemocortex). A provider must preserve the same user-visible behavior, including failures, before its measurements are comparable.
