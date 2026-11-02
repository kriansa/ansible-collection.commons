Container Server
================

This prepares a host whose job is to run containers. It assumes the host sits on two networks: a
**public** one carrying the services the host exists to serve, which owns the only default route,
and a **private** one used for management, where SSH and Cockpit listen and which never becomes the
default route. Both are usually RFC1918 addresses — public and private describe the job each network
does, not their addressing.

On top of that it sets up remote access (SSH restricted to the private address, Cockpit on the same
address), a stratis pool that backs both podman's volumes and its image store, and fish as the login
shell for root and the admin user.

A firewall keeps the private network closed to everything except its own interface. Containers
cannot open connections to the host's private address or to any other machine on the private
network, and neither can machines on the public network routing through the host. See
[The private network firewall](#the-private-network-firewall).

The image store is mounted with `nofail`, so boot does not wait for it. The role therefore makes
every quadlet unit wait for that mount, through drop-ins in `/etc/containers/systemd/<type>.d/`.
Podman clears its record of containers and volumes once per boot, on the first podman command of
any kind. If that command runs before the mount, the clearing lands on a stale copy underneath it,
and podman goes on believing that volumes from the previous boot are still mounted.

Quadlet volumes default to the stratis plugin, and wait for it to be running, through
`/etc/containers/systemd/volume.d/20-stratis.conf`, so a `.volume` file only needs its size and
options. They depend on it with `Wants=` rather than `Requires=`, so restarting the plugin, as every
package upgrade does, leaves running containers alone: their volumes stay mounted. That file is read after the `.volume` itself, so a `Driver=` in a `.volume` file is ignored:
a volume that needs another driver has to set it from its own `<name>.volume.d/` directory.

Podman itself comes from the `podman` role, which this one depends on.

Role Variables
--------------

Networking:

* **public_network_name** / **private_network_name** - NetworkManager connection names, labels only
* **public_interface** / **private_interface** - the interfaces each network is wired to
* **public_ip** / **private_ip** - addresses, without the prefix
* **public_prefix** / **private_prefix** - netmask prefixes, both default to 24
* **public_gateway** - the host's only default route
* **public_dns** / **private_dns** - resolvers, as lists
* **public_dns_search** / **private_dns_search** - search domains
* **removed_network_connections** - connections to delete, for the auto-generated ones cloud images
  ship
* **private_network_trusted_interfaces** - other interfaces allowed into the private network, such
  as a WireGuard tunnel you come in through
* **private_network_exceptions** - containers allowed into the private network anyway, see
  [Letting a container in](#letting-a-container-in)

Everything else:

* **username** - the admin user, matching the one `os_base` creates
* **user_password** - crypted password for that user, which Cockpit needs to let anyone log in.
  Empty leaves the existing password alone
* **cockpit_port** - port Cockpit listens on, private network only
* **stratis_pool_name** / **stratis_pool_device** - the pool, and the device it consumes whole
* **podman_volume_stratis_version** - version of the volume plugin backing podman volumes

Example Playbook
----------------

    - hosts: servers
      roles:
        - role: kriansa.commons.os_base
        - role: kriansa.commons.container_server
          public_network_name: Svc
          public_interface: ens18
          public_ip: 192.168.4.22
          public_gateway: 192.168.4.1
          public_dns: [192.168.4.1]
          public_dns_search: svc.lan.cx
          private_network_name: Admin
          private_interface: ens19
          private_ip: 192.168.10.22
          private_dns: [192.168.10.1]
          private_dns_search: admin.lan.cx

The private network firewall
----------------------------

Podman turns on IP forwarding, and Linux answers on any of its addresses through any interface. So
without a firewall, any container could reach SSH and Cockpit on the private address, and every
other machine on the private network. A machine on the public network could do the same, by sending
its traffic for the private network through this host.

The rule names who may come in, rather than who may not: new connections into the private network
are accepted only from the private interface, from the host itself, and from
`private_network_trusted_interfaces`. Everything else is refused. That covers every podman network,
whatever its name, including ones added later, so there is nothing to remember when an app brings a
new network. Replies are never affected: a machine on the private network can still use a container
published on the private address, and the container's answers get back to it.

Refused connections fail at once, as "no route to host", rather than hanging until they time out.
`nft list table inet container_server` shows the rules, and how many connections have been refused.

The rules are in a table of their own, loaded at boot by `container-server-firewall.service`, before
any network comes up. They are not loaded through `nftables.service`: reloading or stopping that
service empties every table, podman's included. If it is in use anyway, the firewall unit is
stopped, started, restarted and reloaded along with it, so it puts its table back.

### Letting a container in

A container that genuinely needs the private network, such as a Caddy that proxies the web
interface of a machine on it, gets a network of its own, with a bridge name that does not change.
Its address can be pinned too, to let only that container in:

```ini
# quadlets/mgmt.network
[Network]
InterfaceName=podman-mgmt
Subnet=10.89.50.0/24

# quadlets/main.container
[Container]
Network=mgmt.network
IP=10.89.50.10
```

Then add an exception naming that bridge:

```yaml
private_network_exceptions:
  - name: proxmox-ui          # shown next to the rule in `nft list table inet container_server`
    interface: podman-mgmt    # required
    source: 10.89.50.10       # optional, every container on the network if unset
    destination: 192.168.10.5 # optional, an address or subnet; the whole private network if unset
    protocol: tcp             # tcp or udp, required with ports
    ports: [8006]             # optional, every port if unset
```

The bridge is required because no container on another network can pretend to come from it, while
a container with enough privileges can pretend to have someone else's address. Interface names are
at most 15 characters.

**A container on more than one network** gets a default route from each, with the same metric, and
uses whichever network was attached first. That can change from one restart to the next. Traffic
leaving through the other network's bridge does not match the exception, and is refused. Make the
exception's network win, either by giving it a lower metric than podman's default of 100:

```ini
# quadlets/mgmt.network
[Network]
InterfaceName=podman-mgmt
Options=metric=50
```

or, when the other network is one that many apps join, such as an ingress, by giving that one a
higher metric instead. Then every app's own network wins, not only the exception's, so traffic
leaves through a predictable bridge for every container on the host.

Podman applies a changed network definition only when it creates the network, so a network that
already exists has to be removed and created again for either setting to take effect.

### What it does not cover

* **Containers that share the host's network** (`Network=host`) and **rootless containers** look
  like the host itself, so they reach the private network like any other program on the host.
* **IPv6 addresses of the host itself on the private interface.** IPv6 traffic forwarded out of the
  private interface is refused, but podman networks only get IPv6 with `IPv6=true`.
* **DNS on the default `podman` network.** Containers there ask the host's resolvers directly, so a
  resolver on the private network is refused and they fall back to the next one. When every
  resolver is on the private network, those containers have no DNS at all. Containers on an app's
  own network are not affected: their queries go through the host.

License
-------

Apache 2.0
