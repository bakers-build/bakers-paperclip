# bakers-paperclip — retired

Paperclip for bakers.build now lives in [`keytec/krew`](https://git.key-tec.de/keytec/krew) under
`paperclip/`: krew builds, tests and configures it there. **This repository is retired**; do not
change Paperclip here.

The last image built from this repository is `ghcr.io/bakers-build/bakers-paperclip`, from commit
`01d4fee`. Its versions stay on ghcr.io: the running Paperclip pulls one by digest until it is cut
over to krew's stack.

What is left here is reference for porting, not runnable on its own: the end-to-end suite
(`tests/e2e/`, `vitest.e2e.config.mjs`), the local stack (`docker-compose.yml`, `.env.example`) and
the bakers.build seed (`scripts/bakers-seed.*`). krew has no equivalent of these yet.
