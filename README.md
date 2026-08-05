# IPFS & IPFS Cluster Ansible
![Ansible](https://img.shields.io/badge/Ansible-Automation-red)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![IPFS](https://img.shields.io/badge/IPFS-Kubo-blue)
![IPFS Cluster](https://img.shields.io/badge/IPFS%20Cluster-Pinning-orange)
![Private IPFS](https://img.shields.io/badge/Network-Private-success)

Automated deployment and configuration of a private IPFS network and IPFS Cluster using Ansible.
## Features
- Install and configure a private IPFS
- Install and configure IPFS Cluster for pin management
- Secure secret management with Ansible Vault
- Dedicated system user for IPFS services

## Requirements

- Ansible >= 2.9
- Target hosts running a Debian-based distribution (the roles use the `apt` module)
- SSH access to target hosts
- Sudo privileges on target hosts
- Disk space on each node of at least `ipfs_storage_max` (default 60 GB)

### Ports

| Port | Protocol | Scope | Purpose |
|------|----------|-------|---------|
| 4001 | TCP/UDP  | between nodes | IPFS swarm (must be open node-to-node) |
| 9096 | TCP/UDP  | between nodes | IPFS Cluster swarm (must be open node-to-node) |
| 5001 | TCP      | localhost only | IPFS API |
| 8080 | TCP      | localhost only | IPFS Gateway |
| 9094 | TCP      | localhost only | Cluster REST API |
| 9095 | TCP      | localhost only | Cluster IPFS proxy |
| 8888 | TCP      | all interfaces | Prometheus metrics (when `ipfs_cluster_enable_stats: true`) |

The API, Gateway and Cluster REST endpoints are deliberately bound to `127.0.0.1`
and are not reachable from the network. Administer them over SSH.
## Repository Structure

```
Ansible/
├── site.yml                              # Main playbook 
├── ipfs.yml                              # Playbook IPFS only
├── ipfs-cluster.yml                      # Playbook Cluster only
├── inventory.yml                         # Inventory (IPs/hostnames)
├── README.md                           
├── LICENSE                               # MIT
├── .gitignore                            # keeps vault password files out of git
├── group_vars/
│   ├── ipfs/
│   │   ├── ipfs.yml                     # IPFS Configuration 
│   │   └── vault.yml                    # SECRET: vault_ipfs_swarm_key (encrypted)
│   └── ipfs-cluster/
│       ├── ipfs-cluster.yml             # Configuration Cluster
│       └── vault.yml                    # SECRET: vault_cluster_secret (encrypted)
├── host_vars/
│   ├── node0.yml                        # Host-specific configuration
│   ├── node1.yml
│   └── ...
└── roles/
    ├── ipfs/                             # Role installation IPFS
    │   ├── tasks/
    │   ├── templates/
    │   └── handlers/
    └── ipfs-cluster/                     # Role installation Cluster
        ├── tasks/
        ├── templates/
        └── handlers/
```

## Inventory Configuration

Edit `inventory.yml` and replace the example hosts with your own infrastructure.

Example:

```yaml
ipfs_cluster:
  hosts:
    node0:
      ansible_host: 192.168.1.10
    node1:
      ansible_host: 192.168.1.11
    node2:          
      ansible_host: 192.168.1.12
    node3:          
      ansible_host: 192.168.1.13

```

## Variables

General IPFS configuration is stored in:

```text
group_vars/ipfs/ipfs.yml
```

General IPFS Cluster configuration is stored in:

```text
group_vars/ipfs-cluster/ipfs-cluster.yml
```

Host-specific variables may be defined in:

```text
host_vars/<hostname>.yml
```

### IPFS variables (`group_vars/ipfs/ipfs.yml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `ipfs_dist_url` | `https://dist.ipfs.tech` | Where the Kubo tarball is downloaded from |
| `ipfs_version` | `v0.41.0` | Kubo version to install |
| `ipfs_arch` | `amd64` | Target architecture |
| `ipfs_home` | `/var/lib/ipfs` | Home of the `ipfs` service account; holds all data |
| `ipfs_fd_max` | `4092` | `LimitNOFILE` for the IPFS unit |
| `ipfs_enable_gc` | `false` | Adds `--enable-gc` to the daemon |
| `ipfs_discovery` | `false` | mDNS peer discovery; keep off on a private network |
| `ipfs_connmgr_low_water` | `100` | Connection manager low watermark |
| `ipfs_connmgr_high_water` | `400` | Connection manager high watermark |
| `ipfs_storage_max` | `60GB` | `Datastore.StorageMax` |
| `ipfs_gc_watermark` | `90` | GC watermark, percent of `StorageMax` |
| `ipfs_gc_period` | `1h` | GC interval |
| `ipfs_swarm_key` | from vault | Private network key, identical on every node |

### IPFS Cluster variables (`group_vars/ipfs-cluster/ipfs-cluster.yml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `ipfs_cluster_dist_url` | `https://dist.ipfs.tech` | Where the cluster tarballs are downloaded from |
| `ipfs_cluster_version` | `v1.1.6` | ipfs-cluster version to install |
| `ipfs_cluster_arch` | `amd64` | Target architecture |
| `ipfs_cluster_fd_max` | `10000` | `LimitNOFILE` for the cluster unit |
| `ipfs_cluster_consensus` | `crdt` | Consensus component |
| `ipfs_cluster_replication_factor_min` | `2` | Minimum replicas per pin |
| `ipfs_cluster_replication_factor_max` | `3` | Maximum replicas per pin |
| `ipfs_cluster_enable_stats` | `true` | Exposes Prometheus metrics on port 8888 |
| `ipfs_cluster_group_tag` | `default` | Value of the `group` tag used by the allocator |
| `ipfs_cluster_secret` | from vault | Cluster secret, identical on every node |

### Host variables (`host_vars/<hostname>.yml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `ipfs_cluster_peername` | `inventory_hostname` | Human-readable peer name shown by `ipfs-cluster-ctl peers ls` |

The swarm key and the cluster secret must be identical on every node. They are what
defines the private network: a node with a different value is silently unable to
join. Regenerating either one after deployment partitions the cluster.

## Secret Management

This project uses Ansible Vault to protect sensitive information.

#### IPFS Swarm Key

1. Generate a valid IPFS swarm key using the official tool:
```bash
go install github.com/Kubuxu/go-ipfs-swarm-key-gen/ipfs-swarm-key-gen@latest
```

2. Create the swarm key:
```bash
ipfs-swarm-key-gen > swarm.key
```

3. Encrypt it:
```bash
ansible-vault encrypt_string --vault-id ipfs_dev@prompt "$(cat swarm.key)" --name 'vault_ipfs_swarm_key'
```

4. edit and paste the encrypted output inside:
```text
group_vars/ipfs/vault.yml
```


Example:

```yaml
vault_ipfs_swarm_key: !vault |
          $ANSIBLE_VAULT;1.2;AES256;ipfs_dev
          ...
```

#### IPFS Cluster Secret

1. Generate a cluster secret:

Use
```bash
openssl rand -hex 32
```
or

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

2. Encrypt it:

```bash
ansible-vault encrypt_string --vault-id cluster_dev@prompt '<cluster-secret>' --name 'vault_cluster_secret'
```

3. edit and paste the encrypted output inside:
```text
group_vars/ipfs-cluster/vault.yml
```

Example:

```yaml
vault_cluster_secret: !vault |
          $ANSIBLE_VAULT;1.2;AES256;cluster_dev
          ...
```

#### Vault Password Files (Optional)

Instead of entering vault passwords interactively, password files may be used.
These files hold the vault passwords in plaintext and are excluded from version
control by `.gitignore`.

Example:

```bash
echo "my-ipfs-password" > .vault_ipfs_dev
echo "my-cluster-password" > .vault_cluster_dev

chmod 600 .vault_ipfs_dev
chmod 600 .vault_cluster_dev
```

Or use`--vault-id` with `@prompt` to enter the passwd interactively
 
```bash
ansible-vault encrypt_string "$SWARM_KEY" -vault-id ipfs_dev@prompt --name 'vault_ipfs_swarm_key'
```

```bash
ansible-vault encrypt_string "<cluster-secret>" --vault-id cluster_dev@prompt --name 'vault_cluster_secret'
```
##  Deployment

### Password in a file

```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@.vault_ipfs_dev --vault-id cluster_dev@.vault_cluster_dev -u <ssh-user>
```

### Password interactive

```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user>
```
### Other options 

`ipfs.yml` and `ipfs-cluster.yml` both load all four variable files (the cluster role
needs `ipfs_home`, the IPFS role shares the inventory group). Both vault IDs are
therefore required even for a partial deployment, otherwise Ansible fails to decrypt
the vault it was not given a password for.

#### Deploy everything
``` bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user>
```
#### Deploy IPFS only
```bash
ansible-playbook ipfs.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user>
```
#### Deploy IPFS Cluster only
```bash
ansible-playbook ipfs-cluster.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user>
```
This playbook requires `ipfs.yml` to have run on the target host already. The
ipfs-cluster role does not create the `ipfs` user and group, does not install the
`acl` package and does not install Kubo, all of which it depends on. On a host
where IPFS is not yet deployed, run `site.yml` instead. The role stops with an
explicit message if the `ipfs` user is missing.
#### Deploy a specific host
```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user> --limit node1
```
#### Verbose mode
```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user> -vv
```

### Password-Based Authentication

If SSH keys and passwordless sudo are not configured:

```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user> -k -K
```
Where:

- `-k` asks for the SSH password
    
- `-K` asks for the sudo password
    
## Why Create a Dedicated `ipfs` User?

This playbook automatically creates:

- An ipfs user with no interactive shell (/bin/false)
- An **`ipfs` group** used for file ownership and permissions

### Benefits

✔  **Security isolation:** IPFS services do not run as root

✔  **Least privilege:** The ipfs user owns and operates /var/lib/ipfs, limiting access for non-privileged users

✔ **Process management:** IPFS and IPFS Cluster services run under the `ipfs` account

✔  **Data protection:** Sensitive files such as swarm keys are protected with restrictive permissions

✔ **Easier maintenance:** File ownership and permissions remain consistent across deployments


## Data Directory Layout

All IPFS and IPFS Cluster data is stored under:

```text
/var/lib/ipfs/
├── .ipfs/
│   ├── config
│   ├── datastore
│   └── swarm.key
│   └── ...
└── .ipfs-cluster/
│   ├── service.json
│   ├── peerstore
│   └── identity.json
│   └── ...
└── ...
```


## Using IPFS Commands

Because the `ipfs` account has no interactive shell, administrators may execute IPFS commands through `sudo`.

### Optional Shell Aliases

Add the following aliases to your shell configuration file :

```bash
alias ipfs="sudo -u ipfs IPFS_PATH=/var/lib/ipfs/.ipfs ipfs"
alias ipfs-cluster-ctl="sudo -u ipfs IPFS_PATH=/var/lib/ipfs/.ipfs-cluster ipfs-cluster-ctl"
```

Reload your shell:

```bash
source ~/.bashrc
```

### Examples
#### List swarm peers

```bash
ipfs swarm peers
```

#### Display IPFS configuration
```bash
ipfs config show
```
#### Add a file
```bash
ipfs add /tmp/file.txt
```
#### List cluster peers
```bash
ipfs-cluster-ctl peers
```
#### Show cluster status
```bash
ipfs-cluster-ctl status
```
#### Display cluster information
```bash
ipfs-cluster-ctl info
```

## Verifying the Deployment

Before deploying, confirm the playbooks parse:

```bash
ansible-playbook --syntax-check -i inventory.yml site.yml
```

On hosts where IPFS is already installed, a dry run reports what a re-run would
change:

```bash
ansible-playbook site.yml -i inventory.yml --vault-id ipfs_dev@prompt --vault-id cluster_dev@prompt -u <ssh-user> --check --diff
```

Check mode is not supported on a host that has never been deployed. Ansible skips
the commands that install Kubo and read the peer identities, so the tasks building
the bootstrap list and the peerstore have nothing to work from. Deploy such hosts
directly.

After deploying, check on any node:

```bash
# both services running
sudo systemctl is-active ipfs ipfs-cluster

# each node should see the other N-1 nodes
ipfs swarm peers

# all nodes should be listed, all reporting the same cluster
ipfs-cluster-ctl peers ls

# no error state
ipfs-cluster-ctl status
```

End-to-end test. Add a file on one node and confirm it replicates:

```bash
echo "hello" > /tmp/test.txt
ipfs-cluster-ctl add /tmp/test.txt      # returns a CID
ipfs-cluster-ctl status <CID>           # should show PINNED on replication_factor_min nodes
```

The bootstrap list and the peerstore are built from facts gathered on the other
hosts of the play, so a run restricted to a single host skips peer discovery. The
bootstrap list is then left untouched rather than overwritten, but the node keeps
whatever peers it already had. Deploy all nodes together whenever the peer set
changes.

## Upgrading

Bump `ipfs_version` or `ipfs_cluster_version` and re-run the playbook. Binaries are
installed side by side under `/opt/kubo/<version>` and
`/opt/ipfs-cluster/<version>`, and `/usr/local/bin` symlinks are repointed, so a
rollback is a matter of setting the previous version and re-running. The deployed
version is recorded in `/var/lib/ipfs/ipfs_deployed_version` and
`/var/lib/ipfs/cluster_deployed_version`. Upgrading one node at a time with
`--limit` keeps the cluster available, and leaves the bootstrap list of that node
as it was. Run the playbook against all nodes once the upgrade is finished so the
peer lists are rebuilt from the full inventory.

## Troubleshooting

### Vault Decryption Failed

Verify that the vault IDs used during execution match the labels used when encrypting secrets.

Example:

```bash
--vault-id ipfs_dev@prompt
--vault-id cluster_dev@prompt
```

### Check IPFS Service

```bash
sudo systemctl status ipfs
sudo journalctl -u ipfs -f
```

### Check IPFS Cluster Service

```bash
sudo systemctl status ipfs-cluster
sudo journalctl -u ipfs-cluster -f
```

## Security Checklist

✔  Secrets stored in Ansible Vault
        
✔  Dedicated service account for IPFS
    
✔  Private swarm key shared across all cluster nodes
    
✔  Shared cluster secret across all cluster nodes
    
✔  SSH key authentication recommended
    
✔ Least-privilege permissions applied to deployed files
    

## Resources

- [Ansible Vault Documentation](https://docs.ansible.com/ansible/latest/user_guide/vault.html)
- [IPFS Documentation](https://docs.ipfs.io/)
- [IPFS Cluster Documentation](https://cluster.ipfs.io/)
- [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/FHS_3.0/fhs-3.0.html)


