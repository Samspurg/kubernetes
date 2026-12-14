uuh idk don't judge me for using ai I'm learning thx :D


# MainRack automation

## Running a job from Git

1. Edit `inventory/hosts.yml` for host names, groups and addresses. Keep SSH keys and passwords out of Git. A new machine must first trust the correct AWX public key for its login account.
2. Write a playbook in `playbooks/`. Set `hosts` to a group from the file. Use a specific group for changes, especially package updates.
3. Commit and push to `main`. In AWX, sync **Projects → MainRack Kubernetes** and check that the revision matches your commit.
4. For inventory changes, sync **Inventories → MainRack Hosts (Git) → Sources → GitHub hosts file** and verify the Hosts tab. This source overwrites imported hosts and variables. Maintain them in Git.
5. Launch the template. For a new playbook, create its job template once. Choose the project and inventory above, the file under `playbooks/`, and the appropriate Machine credential. Leave Limit blank unless narrowing the play's targets. Both the project and inventory source also refresh on launch.

| Template | File in playbooks/ | Group | Machine credential |
| --- | --- | --- | --- |
| K3s Connectivity Test | ping.yml | k8s | AWX - K3s SSH (ubuntu) |
| K3s Host Report | host_report.yml | k8s | AWX - K3s SSH (ubuntu) |
| Proxmox Host Audit | proxmox-audit.yml | proxmox | AWX - Proxmox SSH (root) |

The `k8s` group includes `k3s_masters` and `k3s_workers`. A template limit intersects with the play's hosts. Names are case-sensitive. Check the job recap for the expected hosts and zero unreachable or failed hosts. A successful project sync alone only confirms Git access.

The Proxmox audit reads system information. The separate `check-proxmox-hosts.yml` refreshes APT indexes and simulates upgrades. The `update-proxmox-hosts.yml` playbook installs updates in parallel and may interrupt services. Review it and plan cluster maintenance before using it.

## What each piece does

| Piece | Job |
| --- | --- |
| GitHub repository | Stores the files and their change history. |
| Ansible playbook | Defines the tasks to run in order. |
| AWX project | Pulls the playbooks from GitHub. |
| AWX inventory | Lists the hosts a playbook can target. |
| AWX job template | Combines a project, playbook, and inventory into a launchable job. |
| Kubernetes manifest | Describes a resource that a Kubernetes controller manages. |

## First AWX job

1. Open **Projects → MainRack Kubernetes**. It reads `main` from GitHub using a dedicated read-only Source Control credential. On `k8m1`, `mainrack-awx-sync.timer` checks GitHub about every 30 seconds and requests a Project sync when AWX is behind. The Project also checks for an update when a job is launched.
2. Open **Inventories → MainRack in-cluster**. It has one host, `localhost`, and uses `ansible_connection: local`. In this job, `localhost` is the AWX execution environment inside K3s.
3. Go to **Templates → Grafana health check** and click **Launch**. The first task asks Grafana for health information. The second checks that Grafana reports a healthy database. Read each task's result and the job summary. The check uses Grafana's in-cluster service and needs no Machine credential or Grafana password.

## Tailscale gateway

`kubernetes/tailscale/mainrack-gateway.yml` declares `mainrack-gateway`, a `Connector` that advertises both VLAN 1 ranges and acts as an exit node. Fleet's `fleet-local/mainrack-tailscale` GitRepo checks `main` every 30 seconds and manages the `kubernetes/tailscale` directory. The Tailscale operator creates the tailnet device `mainrack-gateway-0` from that Connector. Route and exit-node approval happen in the Tailscale admin console.

To validate the manifest from the Windows PowerShell session that has the `k8m1` SSH alias, open the repository directory and run:

```powershell
Get-Content -Raw kubernetes/tailscale/mainrack-gateway.yml |
    ssh k8m1 'sudo -n kubectl apply --dry-run=server -f -'
```

Keep the existing subnet router online until you've tested the new gateway from a client. Check Fleet with `sudo kubectl -n fleet-local get gitrepo mainrack-tailscale`. Check the AWX poller with `journalctl -u mainrack-awx-sync.service` on `k8m1`.

[AWX projects](https://docs.ansible.com/projects/awx/en/24.6.1/userguide/projects.html) · [AWX job templates](https://docs.ansible.com/projects/awx/en/24.6.1/userguide/job_templates.html) · [Tailscale Connectors](https://tailscale.com/docs/kubernetes-operator/connector/deploy-subnet-router)
