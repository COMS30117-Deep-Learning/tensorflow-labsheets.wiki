## Watching machine usage

The following command lists the usage of machines in the `gpu` partition in the `comsm0018` account:

```
$ squeue -p gpu --states=running -A comsm0018
```

## Check gpu node states

List the state of nodes in the `gpu` partition

```
$ sinfo -p gpu
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
gpu          up 7-00:00:00      1  down* gpu06
gpu          up 7-00:00:00     31   idle gpu[01-05,07-32]
```