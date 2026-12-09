# Machine Configuration

Each VM has a machine config directory at `machines/<name>/` containing:

- `profile` - Which profile to use
- `mutable` - VM mode: "true" for mutable (single read-write disk), "semi" for semi-mutable (read-only root + writable /nix overlay), absent for immutable
- `hostname` - VM hostname
- `machine-id` - Unique machine identifier
- `uuid` - VM UUID (preserves DHCP lease across upgrades)
- `mac-address` - Network MAC address
- `network` - Network mode (`nat` or `bridge:<name>`)
- `ssh_host_ed25519_key` / `.pub` - Optional pinned SSH host key. Absent (or `#`-comment-only template) → VM generates its own on first boot. See [SSH Host Key](#ssh-host-key).
- `admin_authorized_keys` - SSH public keys for admin user
- `user_authorized_keys` - SSH public keys for regular user
- `tcp_ports` - TCP ports to open in firewall (one per line)
- `udp_ports` - UDP ports to open in firewall (one per line)
- `root_password_hash` - Root password hash for console login (empty = disabled)
- `resolv.conf` - DNS configuration (default: Cloudflare 1.1.1.1, 1.0.0.1)
- `static_ip` - Static IP config (`address=` and `gateway=` lines); absent = DHCP
- `hosts` - Extra /etc/hosts entries (optional)
- `vmid` - Proxmox VMID (proxmox backend only)
- `pci_devices` - Proxmox PCI passthrough (proxmox backend only); one `--hostpciN` spec per line. See [PROXMOX.md](PROXMOX.md#gpu-passthrough).
- `usb_devices` - Proxmox USB passthrough (proxmox backend only); one `--usbN` spec per line. See [PROXMOX.md](PROXMOX.md#usb-passthrough).

These files are generated during `just create` and preserved across
`just upgrade`, `just sync-identity`, and `just recreate`.

## Proxmox disk storage

On the `proxmox` and `proxmox-lxc` backends, disks go to the global
`PVE_STORAGE` unless a machine pins a different storage. The pin is an
optional one-line file, `machines/<name>/storage`, that you create by hand
before `just create`. Create leaves an existing file in place and does not
write one. A missing or blank file means `PVE_STORAGE`.

```bash
# One storage id, as shown by `pvesm status` on the node.
mkdir -p machines/myvm
echo local-zfs > machines/myvm/storage
just create myvm
```

The id must match `[A-Za-z0-9_.-]+` (letters, digits, `_`, `.`, `-`).
`just clone` copies the source machine's `storage` file, so the clone is
created on that same storage. See [PROXMOX.md](PROXMOX.md) and
[PROXMOX_LXC.md](PROXMOX_LXC.md).

## Custom Firewall Ports

To open additional ports for a specific VM, edit `tcp_ports` and/or
`udp_ports` in the machine config directory:

```bash
# Open TCP ports 8080 and 3000
echo "8080" >> machines/myvm/tcp_ports
echo "3000" >> machines/myvm/tcp_ports

# Open UDP port 53
echo "53" >> machines/myvm/udp_ports

# Apply changes
just upgrade myvm
```

Lines starting with `#` are treated as comments.

**How firewall rules are applied:**

| VM Type | Rule Location | Applied By | Update Method |
|---------|---------------|------------|---------------|
| Immutable / Semi-mutable | `/var/identity/tcp_ports`, `/var/identity/udp_ports` | `firewall-identity.service` at boot | `just upgrade` syncs from machine config |
| Mutable KVM | `/etc/firewall-ports/tcp_ports`, `/etc/firewall-ports/udp_ports` | `firewall-ports.service` at boot | `just recreate` (or edit files in VM) |
| LXC | `/etc/firewall-ports/tcp_ports`, `/etc/firewall-ports/udp_ports` | `firewall-ports.service` at boot | `just sync-identity` (or edit files in VM) |

Both services use iptables to insert rules into the `nixos-fw` chain at boot.
For mutable VMs, you can also edit the files directly inside the VM and reboot,
or manually run `systemctl restart firewall-ports` to apply changes.

## Root Password

By default, all accounts are locked for password authentication (SSH
keys are the only way to log in). To enable root console access for
debugging, you can set a root password:

```bash
just passwd myvm              # Set root password (interactive)
just upgrade myvm             # Apply the change
```

The password hash is stored in `machines/<name>/root_password_hash`.
When this file is empty, root password login is disabled.

## SSH Host Key

Each machine dir ships with `ssh_host_ed25519_key` (0600) and
`ssh_host_ed25519_key.pub` as `#`-comment-only templates. Left as-is, the VM
generates its own key on first boot and the workstation holds no copy.

To pin a stable key across `just recreate`, overwrite the template:

```bash
cd machines/<name>
ssh-keygen -t ed25519 -N '' -f ssh_host_ed25519_key
just recreate <name>
```

Comment (`#`) and blank lines are stripped on install, so a real key with a
header comment still installs cleanly.

Only `create` and `recreate` apply the workstation-provided key. `sync-identity`
/ `upgrade` / `clone` never rotate a running VM's host key; they print a
WARNING when a real key is sitting in the machine dir unused, pointing to
`just recreate`.
