## Why can't I access the ipfs mirror?

### You're running an IPFS-version prior to 0.5.0.

The IPFS-versions 0.4.x and 0.5.x have some breaking capabilities. Make sure to use the latest version of IPFS to be able to access the mirror.

## Why does the Pacman downloads times out?

### Your IPFS-Client stalled

There's a known bug in the IPFS-Client which leaves your client in a very bad connection state to the network. This bug is reported and is currently worked on by the developers.

It's often triggered when the network setup changes or there are small outages in the Wifi connection.

https://github.com/ipfs/go-ipfs/issues/7211

### You haven't turned on `pubsub` and `namesys-pubsub`

The currently recommended flags for the IPFS daemon are `--enable-gc --enable-pubsub-experiment --enable-namesys-pubsub`.

* `enable-gc` turns on the garbage collection. This functionality will remove all cached items when you're exceeding the configured cache size.
* `enable-pubsub-experiment` and `enable-namesys-pubsub` turn on fast name-lookups, which are required for low latency download starts.

### Pacman has too low timeouts

Pacman waits 10 seconds for a startup of a download and will jump to the next server.

Especially on the first download(s), like the database files, IPFS has some trouble to fulfill the request in 10 seconds currently (2020-05-21). You can remove the Pacman timeouts with `--disable-download-timeout` on the Pacman call. The different solution is to add the same IPFS-Server URL multiple times to your mirror list, to give IPFS a second chance to fulfill the request (which should work fine).

### The cluster might have a known issue

Take a look at the [Status-Page](https://github.com/RubenKelevra/pacman.store/wiki/Status,-Announcements-&-Maintenance). If no issue is known, feel free file a [bugreport](https://github.com/RubenKelevra/pacman.store/issues/new/choose)