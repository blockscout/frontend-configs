# Blockscout frontend configs

Config files and assets that [Blockscout frontend](https://github.com/blockscout/frontend) instances fetch
by URL. `README.md` holds the commands and the schema validation.

This repo is a child of the home repo,
[`blockscout/frontend-home`](https://github.com/blockscout/frontend-home). Agent sessions start in home,
where the shared skills and rules load.

## A merge to `main` is live

Instances fetch the files from `main`. A merged change reaches an instance on its next restart, with no
release step in between.

## Featured networks: one file per cluster

A **cluster** is the networks that link to each other in the network menu, such as a chain's mainnet and
its testnets.

- **Write one file for the whole cluster, without `isActive`.** Every instance of the cluster points at
  that file. The frontend marks as active the item whose `url` has the same origin as the current page.
- **Set `isActive` only when the origin cannot tell the items apart.** Two items that share one origin are
  that case. Then each instance needs its own file.
- **Follow this rule, not the neighbouring files.** Many files in `configs/featured-networks/` predate the
  detection. They hard-code `isActive` and come as one file per network.
