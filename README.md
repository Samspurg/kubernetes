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

1. Use a private GitHub repository for these files. The gateway manifest includes the lab's two internal network ranges. Store any credentials in AWX or the appropriate secret store.
2. For a private repository, add a read-only GitHub deploy key to the repository and put the private half in an AWX **Source Control** credential. Enter the GitHub SSH repository URL in a new Git project and select that credential. Sync the project and check that it succeeds.
3. Create an inventory with one host named `localhost`. In its variables, set `ansible_connection: local`. In this job, `localhost` is the AWX execution environment inside K3s.
4. Create a **Job Template** named `Grafana health check`. Select the project, inventory, and `playbooks/check-grafana.yml`. This check uses Grafana's in-cluster service and needs no Machine credential or Grafana password.
5. Click **Launch**. The first task asks Grafana for health information. The second checks that Grafana reports a healthy database. Read each task's result and the job summary.

## Tailscale gateway

`kubernetes/tailscale/mainrack-gateway.yml` declares a `Connector` that can advertise both VLAN 1 ranges and act as an exit node. The Tailscale operator already runs in K3s. This repository's Grafana job does not apply the gateway manifest.

To validate the manifest from the Windows PowerShell session that has the `k8m1` SSH alias, open the repository directory and run:

```powershell
Get-Content -Raw kubernetes/tailscale/mainrack-gateway.yml |
    ssh k8m1 'sudo -n kubectl apply --dry-run=server -f -'
```

When you decide to launch the gateway, repeat the command without `--dry-run=server`. Look for `mainrack-gateway-0` in Tailscale Machines, approve its two subnet routes and exit-node role, then test them from a client. Keep the existing subnet router online until the new path has been tested. Route approvals and firewall rules are separate from the Kubernetes manifest.

[AWX projects](https://docs.ansible.com/projects/awx/en/24.6.1/userguide/projects.html) · [AWX job templates](https://docs.ansible.com/projects/awx/en/24.6.1/userguide/job_templates.html) · [Tailscale Connectors](https://tailscale.com/docs/kubernetes-operator/connector/deploy-subnet-router)
