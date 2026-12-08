# MainRack automation

This repository has a first Ansible playbook for AWX and a Kubernetes manifest for a Tailscale gateway. Start by launching the Grafana check manually in AWX and reading its job output.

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
