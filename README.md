# VirtualBox Networking Lab

**Previous NAT Network and Current Host-Only Adapter Test**

This lab report documents two stages of a Debian client-server networking lab using Oracle VirtualBox. The first stage used a VirtualBox NAT Network with both virtual machines on one physical computer. The later test used Host-Only Adapter settings while the VMs were running on two separate physical computers.

## Lab Overview

- **Server VM:** `shop-server` (Debian)
- **Client VM:** `staff-pc` (Debian)
- **Virtualization:** Oracle VirtualBox
- **Previous network mode:** NAT Network (`shops_server`)
- **Current test network mode:** Host-Only Adapter

## 1. Previous Lab – NAT Network

Initially, both VMs were connected to a VirtualBox NAT Network named `shops_server` on the same physical computer.

| VM | Role | Observed IP |
|---|---|---|
| `shop-server` | Server | `10.0.2.4` |
| `staff-pc` | Client | `10.0.2.5` |

### How NAT Network Worked

A VirtualBox NAT Network is a VirtualBox-managed virtual network. VMs attached to the same NAT Network can communicate with one another. They can also normally access external networks through NAT when the network and host internet connection are available.

Commands used:

```bash
ip -br addr
ping -c 4 10.0.2.4
ssh shop@10.0.2.4
```

This setup allowed the two VMs to ping one another and use SSH.

## 2. Current Test – Host-Only Adapter

For the later exercise, `shop-server` was run on one physical computer and `staff-pc` on another physical computer. The VirtualBox network attachment was changed to **Host-Only Adapter** for this test.

| VM | Role | Observed IP |
|---|---|---|
| `shop-server` | Server | `192.168.56.118` |
| `staff-pc` | Client | `192.168.56.119` |

### Configuration Changes

1. Shut down the VMs before changing their network settings.
2. Changed **Adapter 1** to **Host-Only Adapter** in VirtualBox network settings.
3. Started both Debian VMs and checked their IP addresses.
4. Tested connectivity using `ping` in both directions.
5. Tested remote access using SSH from `staff-pc` to `shop-server`.

## 3. Connectivity Tests and Results

Check the network interfaces on each VM:

```bash
ip -br addr
```

The recorded addresses were:

- `shop-server`: `192.168.56.118`
- `staff-pc`: `192.168.56.119`

From `shop-server`, ping `staff-pc`:

```bash
ping -c 4 192.168.56.119
```

**Observed result:** Four replies were received from `staff-pc` — 4 packets transmitted, 4 received, 0% packet loss.

From `staff-pc`, ping `shop-server`:

```bash
ping -c 4 192.168.56.118
```

**Observed result:** Four replies were received from `shop-server` — 4 packets transmitted, 4 received, 0% packet loss.

### SSH Test

From `staff-pc`, connect to `shop-server` using the `pavan` account:

```bash
ssh pavan@192.168.56.118
```

The captured test showed the SSH host-key confirmation, password prompts, and a remote shell prompt for `pavan` on `shop-server`. This confirms that SSH access succeeded in the recorded test.

## 4. Why Did Host-Only Work?

A standard VirtualBox Host-Only network connects the host operating system and VMs attached to that host-only network. It is normally private to one physical host. Two independently created Host-Only networks on two physical computers do not automatically connect to each other.

In this test, the VMs had addresses `192.168.56.118` and `192.168.56.119`, successfully exchanged ping replies, and completed an SSH connection. This proves that the environment provided a working network path between the VMs.

However, the screenshots and test results do not show exactly how the two Host-Only environments became interconnected. Additional host-side networking, routing, bridging, or a shared network arrangement may be involved. To identify the exact mechanism, inspect the VirtualBox Host Network Manager and the physical computers' network adapter and routing settings.

> **Important:** Host-Only Adapter does not normally connect VMs on separate physical computers by itself. The successful result applies to the configuration used in this test; do not assume that every Host-Only setup will behave this way.

## 5. Network Mode Comparison

| Feature | NAT Network | Host-Only | Bridged |
|---|---|---|---|
| VMs on same virtual network | Yes | Yes | Yes, if LAN permits |
| Host-to-VM communication | Depends on NAT setup | Yes | Through physical LAN |
| Internet access | Usually via NAT | Not by itself | Usually via physical LAN |
| Default scope | VirtualBox NAT network | Private network on one host | Physical LAN |
| Typical purpose | VM-to-VM plus outbound internet | Private host/VM lab | VM joins physical LAN |

## 6. Earlier Connectivity Error

In an earlier attempt, pinging `169.254.176.170` returned:

```text
Network is unreachable
```

The `169.254.0.0/16` range is link-local and is commonly used when a usable DHCP address is not obtained. The error indicated that the client did not have a usable route to that destination at the time. It did not mean that SSH itself was faulty.

After changing network modes, always check the current IP address instead of reusing an old address.

```bash
ip -br addr
ip route
ping -c 4 <other-VM-IP>
```

Replace `<other-VM-IP>` with the current IP address of the other VM.

## 7. Learning Outcomes

- Understood the different purposes of NAT Network, Host-Only, and Bridged networking.
- Observed that changing network modes can change a VM's IP address.
- Used `ip -br addr` to inspect network interfaces.
- Used `ping` to test connectivity and packet loss.
- Used SSH to access the server remotely from the client.
- Learned that successful connectivity proves the current network path works, but does not establish the exact host-side network mechanism.

## 8. Conclusion

The earlier lab used a NAT Network, with both VMs on one physical computer and addresses `10.0.2.4` and `10.0.2.5`. In the later test, the VMs were on separate physical computers and used Host-Only Adapter settings. The recorded test showed addresses `192.168.56.118` and `192.168.56.119`, successful ping tests in both directions with zero packet loss, and a successful SSH session from `staff-pc` to `shop-server`.

Therefore, the tested environment provided working connectivity. The exact reason the separate Host-Only environments were interconnected would require further inspection of host-side network settings.

---

**Lab documentation:** Cyber Hub IT Academy  
**Report date:** 30 December 2026
