# Personal memory capability build

Based on SideStore/SideSign main, with upstream PR SideStore/SideSign#4 merged at 9d89dac1d391c934e5c69be1fadbb090d9a7f944.

Original Actions workflows are archived in .github/upstream-workflows-disabled. Repository Actions are disabled. This dependency is built only by the manually dispatched LiveContainer-memory-fix pipeline.

The patch requests INCREASED_MEMORY_LIMIT through Apple's developer services for free teams. No Apple credentials are used in CI. On-device provisioning and memory checks are still required.