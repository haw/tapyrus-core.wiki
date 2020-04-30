[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/tapyrus-core)

The official packages are available on [Snap Store](https://snapcraft.io/store). This guide assumes you're using Ubuntu, however [snap is also available on other distributions](https://en.wikipedia.org/wiki/Snappy_(package_manager)). It should work on other distributions.

## Disclaimer

This guide doesn't mention how to configure tapyrus-core. See other documents to configure the tapyrus-core.

## Install

```
$ sudo snap install tapyrus-core
```

To see the version installed, perform the `snap list` command.

```
$ snap list tapyrus-core
Name          Version     Rev  Tracking       Publisher  Notes
tapyrus-core  v0.4.0-rc1  22   latest/stable  chaintope  -
```

## Run in foreground

The default data directory of tapyrus-core is `$HOME/snap/common/.tapyrus` however it doesn't exist at first.

Run `tapyrus-core.daemon` to create the directory. You'll see some errors and the daemon doesn't start but no worries. The data directory will be created successfully.

```
$ tapyrus-core.daemon
(snip)
Error: ReadGenesisBlock: unable to read genesis file "/home/ubuntu/snap/tapyrus-core/common/.tapyrus/genesis.dat"
```

`$HOME/snap/common/.tapyrus` is the directory where to put `tapyrus.conf` and genesis block file et cetra.

After you configured tapyrus-core, here we go.

```
$ tapyrus-core.daemon
```

Also `tapyrus-cli` is available as `tapyrus-core.cli`.

## Run as a service 

tapyrus-core daemon installed by snap is to be run under root privilege so far. The data directory should be `/root/snap/common/.tapyrus`. Please make sure that the files like `tapyrus.conf` should be put in the directory before starting the tapyrus-core service.


### See the service state 

In the beginning, you'll see the tapyrus-core service is an inactive state.

```
$ snap services
Service               Startup  Current   Notes
tapyrus-core.service  enabled  inactive  -
```

### Start the service
```
$ sudo snap start tapyrus-core
Started.
```

If the service is successfully started, you'll see it is an active state.

```
$ snap services
Service               Startup  Current  Notes
tapyrus-core.service  enabled  active   -
```

### See daemon logs 

```
$ sudo snap logs -n=20 tapyrus-core.service
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Validating signatures for all blocks.
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using the 'sse4(1way),sse41(4way),avx2(8way)' SHA256 implementation
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using RdSeed as additional entropy source
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using RdRand as an additional entropy source
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Default data directory /root/snap/tapyrus-core/common/.tapyrus
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using data directory /root/snap/tapyrus-core/common/.tapyrus/prod-1939510133
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using config file /root/snap/tapyrus-core/common/.tapyrus/tapyrus.conf
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Using at most 125 automatic connections (1024 file descriptors available)
2020-04-30T04:47:49Z tapyrus-core.service[4883]: 2020-04-30T04:47:49Z Reading Genesis Block from [/root/snap/tapyrus-core/common/.tapyrus/genesis.1939510133]
```

## For developers

Snap has a few different channel named `stable`, `candidate`, `beta`, and `edge`. See [the official snap document](https://snapcraft.io/docs/channels) to know the meaning.

The `edge` channel is for users wanting to closely track development. It is always built from the latest head of [chaintope/tapyrus-core](https://github.com/chaintope/tapyrus-core) master branch. In other words, you can test the latest tapyrus-core head easily using snap.

To update the tapyrus-core to the latest head, perform the following command.

```
$ sudo snap refresh --channel=edge tapyrus-core
```