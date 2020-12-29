# Status

Experiencing two bugs in the RC of 0.8. See [go-ipfs#7845](https://github.com/ipfs/go-ipfs/issues/7845) and [go-ipfs#7844](https://github.com/ipfs/go-ipfs/issues/7844). Therefore offline until they are fixed or there's a workaround found.

<!-- Import is currently suspended, due to maintenance. -->

# Announcements

## A new version of this cluster was released (2020-07-07)

The old cluster will unpin all pins and shut down in the next days.

To follow the new cluster, use the command in the [readme](https://github.com/RubenKelevra/pacman.store#join-the-cluster).

You'll need to manually remove the old cluster database (around 9 GB - usually found in `${HOME}/.ipfs-cluster-follow/pacman.store/`). The new cluster will significantly reduce the size of it's database.


## Cluster version 0.12.1 and 0.13 are incompatible.

Use only ipfs-cluster-follower in version 0.13. If you have an existing database, remove it and resync after the update.

# Maintenance log

