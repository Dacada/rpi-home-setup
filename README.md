# What is this

This repository includes scripts and documentation to set up the Raspberry Pi that host the services in my home server.

# Initial setup

## Raspberry Pi

The Raspberry Pi need some initial manual configuration.

1. Burn Raspbian into the SD card (`rpi-imager` in whatever package manager, run it under `sudo -E` if running via CLI, remember to select a headless image)
2. As for settings. We want...
   - A hostname, as per my hardware spreadsheet.
   - A username (dacada) and password (check password manager, different for each device)
   - The right locale and keyboard layout (just in case we need to actually physically log in)
   - Enable ssh with the automation public key (check the ansible vault).
3. Configure in a static IP address. Mount /dev/sdX1 and edit cmdline.txt to put the following at the end:
```
ip=192.168.1.XXX::192.168.1.1:255.255.255.0::eth0:off
```
   Make sure to choose the right static IP according to the hardware spreadsheet.
4. Run Ansible

NOTE FOR FIRST TIME SETUP

Passwordless sudo is not set up yet. You need to pass the user's password, as configured above, as well as the vault password (both in password manager). The full incantation should be:

```
ansible-playbook -i ansible/inventories/hosts ansible/playbooks/site.yml --limit HOSTNAME --ask-vault-pass --ask-become-pass
```

Followup runs can drop the `--limit HOSTNAME` and `--ask-become-pass` to run for the whole fleet without needing a sudo password.

# Trusting keys

I am a lazy man. I don't want to copy over a new key each time I need to let a new device into each of my devices. Instead, we're using a **Certificate Authority**. Within the encrypted vault we have the key pair for the CA. To let a new device into the bastion (geode), simply sign its public key using the CA's private key.

```
ssh-keygen -s ca -I "Some description" -n dacada -V +3550w device.pub
```

This uses `ca`, a private key, to sign `device.pub`, a device's public key. The signature expires after around 70 years.

When signing a key, use the `-n` flag to specify the principal(s) for that certificate. The principal must match the username on the target system. For example:

- To sign a key for the `dacada` user: `ssh-keygen -s ca -I "My Laptop" -n dacada -V +3550w laptop.pub`

The principal is enforced on each host—a certificate signed with `-n dacada` can only authenticate as the `dacada` user, and cannot be used to log in as any other user, even if the signed certificate is presented.

What if a key is compromised?

1. We replace the CA in `secrets.yml` with a new one (generated like any other key pair, `ssh-keygen -t rsa -b 4096 -f ca`)
2. We run ansible to make the replacement effective.
3. We go and re-sign every other key.

This is a huge pain. But the way I use keys, they are unlikely to be compromised. This also means I need to be sure to replace keys if they become cryptographically insecure. Which is also something that shouldn't happen often.

In this same repository there is a sample ssh configuration for connecting to the devices from both the LAN and the internet (WAN).

# Manually formatting the SSD

I didn't want to have Ansible automatically reformat the SSD if it can't detect it. Sounds a bit too dangerous. Instead, if it can't find the expected mountpoints it will fail loudly. And point you to the README. Here!

These are the steps to manually set up a new SSD:

1. Ensure the SSD is connected
   ```
   $ lsblk
   ```
   The output should be something like
   ```
   NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
   mmcblk0     179:0    0  59.5G  0 disk
   ├─mmcblk0p1 179:1    0   512M  0 part /boot/firmware
   └─mmcblk0p2 179:2    0    59G  0 part /
   nvme0n1     259:0    0 931.5G  0 disk
   ```
2. Partition the SSD. We want a 25 GB partition for logs (honestly, way too much). And the rest for files.
   ```
   # fdisk /dev/nvme0n1
   ```
   We want the partition table to look something like this:
   ```
   Device            Start        End    Sectors   Size Type
   /dev/nvme0n1p1     2048   20973567   20971520    10G Linux filesystem
   /dev/nvme0n1p2 20973568 1953523711 1932550144 921.5G Linux filesystem
   ```
3. Format the filesystems
   ```
   # mkfs.ext4 /dev/nvme0n1p1
   # mkfs.ext4 /dev/nvme0n1p2
   ```
4. Create mountpoints (if they don't already exist) and mount the partitions. Make sure everything works smoothly.
   ```
   # mkdir -p /mnt/logs
   # mkdir -p /mnt/files
   # mount /dev/nvme0n1p1 /mnt/logs
   # mount /dev/nvme0n1p2 /mnt/files
   # ls /mnt/logs
   # ls /mnt/files
   ```
5. Get the UUIDs of the partitions (may need to run as root to see the new partitions)
   ```
   # blkid
   ```
6. Add partitions to `fstab`
   ```
    # echo "UUID=[UUID OF THE LOGS PARTITION] /mnt/logs ext4 defaults 0 2" >> /etc/fstab
    # echo "UUID=[UUID OF THE FILES PARTITION] /mnt/files ext4 defaults 0 2" >> /etc/fstab
   ```

# Creating a new Ansible Vault

Oopsie, we deleted the vault. To create a new one, first create the actual file: `ansible-vault create secrets.yml`. Then edit it `ansible-vault edit secrets.yml`. The password should be the one in your password manager.

It should contain the following, organized like this:

```yaml
ssh_keys:
  automation:
    private_key: |
      KEY HERE
    public_key: |
      KEY HERE
  geode:
    private_key: |
      KEY HERE
    public_key: |
      KEY HERE
  ca:
    private_key: |
      KEY HERE
    public_key: |
      KEY HERE
  tonic:
    private_key: |
      KEY HERE
    public_key: |
      KEY HERE
  haze:
    private_key: |
      KEY HERE
    public_key: |
      KEY HERE
```

And then we just generate all these keys!

You'll have to go and install the public automation key to every device (see above, in setup, for the format) and then run ansible to set up everything else. After that you'll have to re-sign the key on every device using the CA (see above, in Trusting Keys).

# Setting up VPN clients

Clients must have a private/public key pair, be added to the server so it knows to trust them, and be configured to talk to the server.

In the server config, a `[Peer]` entry has to exist with the client's public key and the IP it will have in the VPN network. There are already several of these here.

In the client, they must have a specific config. Here's an example where...

- `abc123` is the client's private key
- `def456` is the server's public key
- `10.69.42.0/24` is the subnet for the VPN (the current subnet in the playbooks)
- Within that subnet, the client will be on `.99`
- The server endpoint is example.com and it uses the port 99999

```
[Interface]
PrivateKey = abc123
Address = 10.69.42.99/32
DNS = 10.69.42.2  # Optional, if we want to use the pihole as DNS (assuming it lives in tonic)

[Peer]
PublicKey = def456
Endpoint = example.com:99999
AllowedIPs = 192.168.1.0/24, 10.69.42.0/24
```

# Pihole

Pihole is installed manually, using the instructions on the official website. Additionally, it must be configured (through the Web UI) to serve requests from any network. This is vital to get it working from the VPN, and safe as long as I never expose the service out on the Internet.

# DNS

Internal DNS is setup via this playbook and includes basically every interesting service, plus hostnames for connecting specifically to that device.

Public DNS includes ssh and vpn, outside of the scope of this playbook, set up manually.

# Permissions

The permissions for the fileserver role should be every file under the smb user and group, 770 permissions. And for the seedbox, within the directory, everything owned by the deluge running user and group, 775 so others (smb) can read. I couldn't find a good succint way to express this in ansible for existing files, but new files should work like this with the way ansible sets up things.

All users that matter should be created with stable UID/GID by Ansible already. But they might be claimed already by the default OS image. Good luck with that!

# Docker

Docker state is kept in the external SSD. It should be wiped beforehand if the OS is being recreated from scratch.

# Deluge

TCP and UDP ports NATed to haze (the fileserver), check Deluge config for the exact ones.

# SSH/VPN NAT

* WAN port 42420 for the ssh into the LAN port 22 of the bastion (geode)
* WAN and LAN port 51820 for the VPN into the bastion (geode)
* These are not really secrets, just random-ish ports to evade most automated bot spam. The services are secure by themselves.

# Syncthing Setup

## Initial Access

Access the Syncthing UI through an SSH tunnel:

```bash
ssh -L 9090:localhost:8384 haze
```

Then open:

```
http://localhost:9090
```

## UI Configuration

Configure the GUI username as `sync`, set the GUI password, disable "Start Browser", and change the GUI listen address to `0.0.0.0:8384`. Verify that the UI is reachable at `http://<haze-ip>:8384`, then the SSH tunnel is no longer required.

## Folder Setup

Delete the default folder.

## Device Setup

For each existing device (desktop, laptop, phone), add the `haze` device and accept the request on the haze UI. Share the existing Syncthing folder with `haze` and accept the folder on the haze UI, using `/mnt/files/syncthing` as the folder path.

The final state should be a single shared folder with all devices participating:

* desktop
* laptop
* phone
* haze

# Periodic testing

## VPN

- Connect laptop to a remote network (e.g. phone LTE)
- Connect laptop to VPN
- Connect phone to VPN
- Check `ansible/playbooks/roles/vpn/defaults/main.yml` and test every listed VPN IP via ping from laptop and from phone
- Check `ansible/inventories/hosts` and test every listed LAN IP via ping from laptop and phone

## Backup

Full disaster recovery:

- Find the database URL in the back of the phone case.
- Verify both files can be accessed and decrypted from an unauthenticated browser session.
- Roll a new VM in AWS (log in with decrypted credentials)
- Restore restic database into the VM

## Loss of power

Test unplugging the UPS

- Monitor each device in parallel, do they power off?

## Node goes offline

Test powering off a random node

- Monitor each other node's monitoring dashboard. Which alerts do we get?
