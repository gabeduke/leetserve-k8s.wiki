### Logging IOT Data to Kubernetes

## Components:

The object of this process was certainly not to save myself time but serves as a good exercise in Linux Containers, Docker & container orchestration.

The script is a simple query to an IOT sensor and Post to InfluxDB.

```bash
DATA=$(curl -k "https://us.wio.seeed.io/v1/node/GenericAInA0/analog?access_token=${API_TOKEN}" | jq .analog)

curl -i \
  -XPOST 'http://influxdb-influxdb:8086/write?db=leetbase' \
  --data-binary "soil1,wionode=test1 \
  value=${DATA}
```

## Kubernetes LXD Setup

We'll use Canonical's Juju controller to deploy a single node Kubernetes cluster, with persistent storage and external access on the network.

### Bridge network

In order for LXC machines to get IP addresses, we need to create a bridge network in `/etc/network/interfaces`

```bash
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback

auto br0
iface br0 inet dhcp
    bridge_ports enp7s0
    bride_stp off
    bridge maxwait 0
```

### enable local storage
In order to persist data for the grafana dashboard, we need to set some flags

```bash
juju config kubernetes-worker kubelet-extra-args="feature-gates=PersistentLocalVolumes=true,MountPropagation=true,VolumeScheduling=true"
lxc storage volume attach default vol1 juju-f15373-1 /mnt/disks/vol1
```

### allow external access
Allow external access to resources & allow ingress

```bash
juju expose kubernetes-worker
juju config kubernetes-worker ingress=true
```