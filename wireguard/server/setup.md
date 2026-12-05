# Setup wireguard on Debian 13 Trixie on Azure VM

## Azure VM creation

```text
image: Debian 13 "Trixie" - Gen2
size: Standard B2ats v2 - 2 vcpu, 1 GiB memory (~$10/mo)
```

- login to Azure account

```bash
az login --use-device-code --tenant <yourdiretory.onmicrosoft.com>
```

- find available Debian images

```bash
# az location to use
az account list-locations --output table
# alternatively
az fzf location

# find Debian offers
az vm image list-offers --location <location> --publisher Debian --output table
```

- follow [this doc](https://docs.microsoft.com/en-us/azure/virtual-machines/ssh-keys-azure-cli) to add an RSA key on Azure.
- Azure VM currently only supports RSA keys, use the RSA key during creation.
- ED25519 key will be copied later.
- update the following variables in `run.sh`.

```text
AZURE_GROUP_NAME
AZURE_REGION

VM_NAME
VM_USERNAME
VM_SSH_PUBLIC_KEY
VM_SSH_PUBLIC_KEY_ED25519

WG_PORT
```

- `run.sh` will create the VM and setup wireguard configuration.

```bash
./run.sh
```

- `WG_PORT` and `mosh` ports (60000-61000) will be open.

## Configure wireguard

- clone this repo for the config template

```bash
git clone https://github.com/xatier/dockerfiles.git

# move things under home
mv dockerfiles/wireguard/server/wg .
mv dockerfiles/wireguard/server/wg.sh .

cd wg
```

- generate server key pairs

```bash
~/wg.sh keygen

# set server port and add the server key pairs to wg0.conf
vim wg0.conf
```

- generate client key pairs

```bash
mkdir client1
cd client1
~/wg.sh keygen
cd ..

# add the client key pairs to wg0.conf
vim wg0.conf
```

- add the client key pairs to client's wg0.conf

- start the server

```bash
cd ~/
~/wg.sh start
```

- update config or script with remote editing over `scp`.

```bash
vimdiff wg.sh scp://<server>//home/<user>/wg.sh
```

## IP management

Sometimes Azure public IPs may be acting weird, previous users of these
public IPs might have done some suspicious activities with them.

One can use the `new_ip.sh` script to allocate a new IP and switch to a new
one.

```bash
# update Azure resource group name and Azure region
vim ./new_ip.sh

./new_ip.sh
```

Once the new IP has been created, navigate to **Azure Public IP Addresses
service**, select the newly created IP, then *Associate* it to a VM's
network interface.

## Post-quantum SSH

```bash
# note: older OpenSSH may not have `mlkem768x25519-sha256`
EDITOR=vim sudoedit /etc/ssh/sshd_config.d/00-hardening.conf
```

```text
# Use Ed25519 only
HostKeyAlgorithms ssh-ed25519

# Use hybrid post-quantum key exchange algorithms: https://www.openssh.org/pq.html
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com

# Use 128-bit-or-better tags and encrypt-then-MAC
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com
```

```bash
sudo sshd -T | grep -i '^kex'
sudo sshd -t && sudo systemctl restart ssh
```
