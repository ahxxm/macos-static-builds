# Goal

This repo exists to keep build toolchains off macbook: all builds happen in CI macos-latest runner, you only write yaml.

Never install any thing, including but not limited to: package manager, compiler, build toolchain. Leave system untouched.

Temporary dir usage: when diving into source codes helps, create a subdir under /tmp as work dir, every intermediates exist there for clean up.
