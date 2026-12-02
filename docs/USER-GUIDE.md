# KubeOS — user guide

**KubeOS is a small Linux distribution that turns a machine into a Kubernetes node with a web
dashboard.** You install it from an ISO like an operating system, and the machine comes up as a
one-node Kubernetes cluster with its own dashboard. Attach more machines to it and they become
worker nodes of the same cluster — every node's dashboard shows the whole cluster.

This guide is written for the person running KubeOS: installing it, opening the dashboard,
running workloads, adding and removing machines, and getting out of trouble. It does not explain
how KubeOS is built (that is the project's own documentation).

> **Scope of this draft (remove this box before publishing):** everything described here exists
> and has been exercised on a live 4-node cluster (kubeos1–kubeos4). One caveat is about
> delivery, not behaviour: the dashboard currently has to be installed onto a node after the
> ISO install (a single command, section 3.3); the next ISO build ships it automatically.

---

## Quick start (about five minutes)

1. **Install the ISO** on one machine with a static IP (section 3).
2. **Open** `https://<that-address>:30443` in a browser, accept the certificate, sign in as `root`
   with the node's password (section 4).
3. **Run something**: Workloads → Deployments → Create, image `nginx`, 2 replicas (section 6).
4. **Add a machine**: install the ISO on it, then on the first node open **Join Cluster** →
   **Generate token**, and paste that string into **Join Cluster** on the new machine's dashboard
   (section 7).
5. **Watch it join**: the new node appears in **Nodes** on every dashboard, and the cluster is
   ready for work.

---

## Contents

1. [What KubeOS is](#1-what-kubeos-is)
2. [Requirements](#2-requirements)
3. [Install KubeOS](#3-install-kubeos)
4. [First login](#4-first-login)
5. [A tour of the dashboard](#5-a-tour-of-the-dashboard)
6. [Run your first workload](#6-run-your-first-workload)
7. [Add a node to the cluster](#7-add-a-node-to-the-cluster)
8. [Remove a node](#8-remove-a-node)
9. [Rebalance pods onto an empty node](#9-rebalance-pods-onto-an-empty-node)
10. [Storage](#10-storage)
11. [Backups: etcd snapshots](#11-backups-etcd-snapshots)
12. [Node operations](#12-node-operations)
13. [Command line reference](#13-command-line-reference)
14. [Troubleshooting](#14-troubleshooting)
15. [Limits and known constraints](#15-limits-and-known-constraints)
16. [Appendix: ports, services and paths](#16-appendix-ports-services-and-paths)

---

## 1. What KubeOS is

- **An operating system with Kubernetes inside.** Install it, boot it, and the machine is already a
  cluster: no `kubeadm init` by hand, no CNI installation, no dashboard to deploy.
- **Managed from a browser.** Each node serves the KubeOS dashboard on
  `https://<node-address>:30443`. Log in with the node's root account.
- **A cluster you grow by installing more machines.** Any node's dashboard shows every node of the
  cluster, and the dashboard can hand you a one-line "join" code for the next machine.
- **A container platform, not a virtualisation host.** KubeOS runs containers (Pods, Deployments,
  Services, PersistentVolumes). It does not create virtual machines — there is no hypervisor
  management, on purpose.

What it is **not**: a multi-tenant cloud, a high-availability control plane, or a general purpose
distribution for running arbitrary software on the host. See section 15 for the honest limits.

---

## 2. Requirements

| | |
|---|---|
| Machines | 1 for the control plane (the first machine you install) + any number of worker nodes |
| CPU / RAM | 2 cores / 2 GB minimum for the first node; workers can be smaller |
| Disk | 20 GB minimum. The installer creates LVM volumes and asks for the data volume size |
| Network | A wired connection with a **static IPv4 address** (the installer asks for address, gateway and DNS) |
| Network topology | All nodes must reach each other on the same Layer-2 segment (or a routed network between them) |
| Browser | A current Chrome, Firefox or Edge. Chromium-based browsers offer the best experience |
| Internet | Only needed during install (packages) and to pull container images you use |
| Firmware | **UEFI Secure Boot must be OFF.** KubeOS ships its own kernel, which is not signed; with Secure Boot enabled the firmware refuses to load it and the machine will not boot past GRUB. Both BIOS and UEFI boot work — only Secure Boot has to be disabled in the firmware settings |

The first machine becomes the **control plane**; every machine you add afterwards becomes a
**worker**. The control plane also runs workloads.

---

## 3. Install KubeOS

### 3.1 Boot the ISO

1. Write the ISO to a USB stick or mount it in a virtual machine.
2. Boot it. The boot menu, the installer and the boot splash are KubeOS-branded.
3. Choose **KubeOS Install** (graphical) or **KubeOS Install (Text Mode)** if the graphical
   installer is not usable on your hardware.

### 3.2 Answer the installer

The questions that matter:

- **Hostname** — this becomes the node's name in the cluster (for example `kubeos1`). Choose
  something short and unique; changing it later means re-joining the machine.
- **Network** — enter the static IPv4 address, netmask, gateway and DNS server. KubeOS refuses to
  install without a network configuration.
- **Disk and LVM** — accept the guided partitioning, or choose the size of the data volume when
  asked. The data volume holds container images and persistent volumes.
- **Root password** — this is also the **dashboard password**. Choose it carefully.

When the installer finishes, reboot without the ISO.

### 3.3 After the first boot

The machine boots with a KubeOS splash, then comes up as a one-node cluster. This takes a minute
or two on the first boot: the cluster initialises, the internal storage provisioner is prepared,
and the dashboard starts.

> **Dashboard installation (current draft state):** on the ISO builds available today the
> dashboard has to be installed once per node from the KubeOS dashboard package:
>
> ```sh
> tar -xzf kubeos-dashboard-<version>-linux-amd64.tar.gz
> cd kubeos-dashboard-<version>-linux-amd64
> sudo ./install.sh --kubeconfig /etc/kubernetes/admin.conf
> ```
>
> The installer prints the dashboard URL at the end. The next ISO build does this automatically.

You can find the machine's address at the console with:

```sh
ip -4 addr show scope global
```

---

## 4. First login

### 4.1 Open the dashboard

In a browser, open:

```
https://<node-address>:30443
```

### 4.2 Accept the certificate

Each KubeOS cluster has its **own certificate authority** (its own CA), created on the first node and
shared with every node that joins. Browsers do not know it, so the first visit shows a warning:

- **Chrome / Edge:** *Advanced* → *Proceed to `<address>` (unsafe)*
- **Firefox:** *Advanced* → *Accept the Risk and Continue*

You do not have to live with that warning. The sign-in page shows the cluster's **CA fingerprint**,
and you can make the browser trust the CA once:

```sh
sudo kubeos-trust-ca                    # show the CA, its fingerprint and all the options
sudo kubeos-trust-ca --system           # trust it for the whole machine (this node's root store)
sudo kubeos-trust-ca --browser alice    # trust it for one user's browsers on this node (NSS store)
sudo kubeos-trust-ca --desktop          # print import instructions for the browser on YOUR machine
sudo kubeos-trust-ca --system --remove  # undo the system-wide install
```

The same certificate can be downloaded from `https://<node-address>:30443/kubeos-ca.crt` and
imported by hand. Once the CA is trusted, every node of the cluster shows a padlock on both ports.

**Check the fingerprint** the first time you connect: it must match the one shown on the node's
console (`sudo openssl x509 -in /etc/kubeos-dashboard/ca.crt -noout -fingerprint -sha256`). Every
node of the cluster shows the same fingerprint — if two nodes show different ones, they are in
different clusters.

### 4.3 Sign in

- **User:** `root` (or any user that is a member of `sudo`)
- **Password:** that account's password on the node you are opening

The same credentials work on every node, because each node checks its own local accounts.

### 4.4 One-time step for the Shell button

The dashboard's **Shell** button opens a terminal on the node through a second port,
`https://<node-address>:30444`. A browser cannot accept a certificate warning for a WebSocket, so
open that address once per browser, accept the certificate, then close the tab. After that the
Shell button works.

---

## 5. A tour of the dashboard

| Page | What it is for |
|---|---|
| **Nodes** | The cluster's machines: status, roles, addresses, and the node detail page with the KubeOS **health card** (failed services, disk usage, versions) |
| **Join Cluster** | Hand out a join code for the next machine (section 7) |
| **Rebalance** | Move pods off nodes that carry too many (section 9) |
| **Snapshots** | Take, download and delete etcd backups (section 11) |
| **Disks** → LVM / LVM-Thin | The node's volume group and thin pool: usage, and what the data volume looks like |
| **NFS** | Attach an existing NFS export as a PersistentVolume |

The **top bar** has three buttons that act on the node serving the page:

- **Restart** — reboots the node (asks for confirmation).
- **Power off** — shuts it down; the dashboard and its workloads stop until you power it on again.
- **Shell** — a root terminal on the node, in a browser tab.

None of these buttons creates anything in the cluster: they run on the host through KubeOS's own
console service.

**One cluster, many doors:** you can open the dashboard of any node and see the whole cluster. There
is no "main" dashboard to remember. A node that has been removed from the cluster is the one
exception — it shows only itself (section 8).

---

## 6. Run your first workload

From the dashboard:

1. **Workloads → Deployments → Create** (or *+ Create* with a YAML manifest).
2. Give it a name, an image, and the number of replicas. **Set replicas to at least 2 if you want
   your service to survive a node going away** (section 8 explains why).
3. Save. The pod appears under **Workloads → Pods** within seconds; click it for logs, events and a
   terminal into the container.

From the command line, on any node:

```sh
kubectl create deployment web --image=nginx --replicas=2
kubectl expose deployment web --port=80 --type=NodePort
kubectl get pods -o wide          # the NODE column shows where each pod runs
```

KubeOS keeps the cluster free of its own Pods: the dashboard, the DNS service, the metrics service
and the storage provisioner all run as ordinary host services, so `kubectl get pods -A` shows only
what *you* run.

---

## 7. Add a node to the cluster

You need a second machine with KubeOS installed (section 3), reachable on the network, and not
joined to anything yet.

### 7.1 On the cluster (any existing node)

1. Open the dashboard → **Join Cluster**.
2. Press **Generate token** and copy the whole string. It starts with `KOSJOIN1.` and contains the
   control plane address, a temporary bootstrap token (valid for about an hour) and the cluster's
   CA fingerprint — everything the new machine needs.

### 7.2 On the new machine

1. Open **its own** dashboard (`https://<new-node-address>:30443`) and sign in.
2. Go to **Join Cluster**, paste the string into the box, press **Join this node**.
3. The screen turns into a spinner that says *"Joining… do not close this tab"*. The machine
   discards the one-node cluster its installation created and joins your cluster. This takes about
   a minute; the page reloads itself into the dashboard when the node is ready — you do not have to
   refresh anything.

### 7.3 Check it

The new machine appears in **Nodes** on every node's dashboard within a few seconds of joining.
Workloads that are already running stay where they are; see section 9 to spread them.

**If the join does not start**, the dashboard shows the reason (for example an expired token). Ask
for a fresh token with **Generate token** and paste the new string. A machine that has been removed
from a cluster and is now alone shows a page offering the join box — that is the normal way back in.

---

## 8. Remove a node

Removal is a two-part story: what Kubernetes does with the workloads, and what KubeOS does with the
machine.

### 8.1 Remove it from the cluster

In the dashboard, open **Nodes**, select the node and delete it. From the command line:

```sh
kubectl delete node kubeos4
```

### 8.2 What happens to its workloads (automatic)

Kubernetes notices the node is gone and deletes the pods that were running on it. Their controller
(a Deployment, StatefulSet or DaemonSet) creates replacements, and the scheduler places them on the
remaining nodes. That is why workloads should have **more than one replica** — with a single
replica, your service is unavailable until the replacement starts on another node.

A pod that you created **by hand** (a bare Pod, with no controller behind it) is *not* recreated.
Always run workloads as Deployments/StatefulSets.

### 8.3 What happens to the machine (automatic)

The removed machine notices within a few seconds that its cluster no longer knows it, and shows a
page saying **"This machine is not part of a cluster"**. After a two-minute safety window it
rebuilds itself as a standalone KubeOS node: its own one-node cluster, its own dashboard, and
nothing else. Pod data on its data volume is left untouched.

That page also explains how to put it back into a cluster: paste a join string from the cluster you
want it in (section 7).

---

## 9. Rebalance pods onto an empty node

Kubernetes chooses a pod's node **once**, when the pod is created, and never moves it afterwards.
Removing a node therefore re-places its pods automatically, but **adding a node does not move
anything**: the new machine stays empty and the old ones keep the work.

When you want to spread the load onto the new node, use **Rebalance**:

1. Open **Rebalance** in the sidebar. The table shows every Deployment and StatefulSet, the number
   of ready replicas, **how many pods sit on each node**, and **how many would move**.
2. If the number is more than zero, press **Move N pod(s)** and confirm.
3. Only the pods on over-full nodes are deleted; their own controller recreates them, and they land
   on the nodes with room. Well-placed pods keep running.

Notes:

- A workload with a single replica is unavailable for the few seconds its pod takes to be replaced.
- **Bare pods cannot be moved** — nothing would recreate them. The page tells you how many there
  are.
- If the table says *"Already spread"*, there is nothing to do: the cluster is balanced.

---

## 10. Storage

- **A default StorageClass is ready out of the box** (`local-path`), so a PersistentVolumeClaim works
  without any configuration. Each volume is a directory on ONE node's data volume and is pinned to
  that node, so the **pod is pinned there too**: if that node is removed, or its disk is gone, the pod
  waits in `Pending` instead of moving to another machine. Use NFS (below) for storage that must
  outlive a node.
- **Volume permissions:** each local-path volume is a directory on the node under
  `/opt/local-path-provisioner/`, created `0777` (the same as the upstream local-path provisioner)
  because a Pod may run as any UID and there is no CSI driver to translate ownership. A normal Pod
  only sees its own volume; a Pod with a `hostPath` or privileged mount can reach the parent
  directory and read the other volumes. That is the accepted trade-off on a single-user appliance.
  For isolation between workloads, use NFS or a CSI driver instead of local-path.
- **Disks → LVM / LVM-Thin** shows the volume group, the thin pool and how full they are.
- **NFS** attaches an existing NFS export (`server:/path`) as a PersistentVolume, which is the
  recommended way to get storage that is not tied to one node.
- Kubernetes' own **Storage** pages list StorageClasses, PersistentVolumes and Claims as usual.

---

## 11. Backups: etcd snapshots

The cluster's entire state lives in etcd, on the control plane. KubeOS can back it up from the
dashboard, on the **control plane's** dashboard (worker nodes say they have no etcd — that is
correct):

1. Open **Snapshots**.
2. **Take a snapshot** — a file appears in the list with its size and time.
3. **Download** it to keep a copy off the machine, and **Delete** it when you no longer need it.

Snapshots are stored in `/var/lib/kubeos/etcd-snapshots/` on the control plane.

**Restoring is a deliberate command-line procedure**, not a button: restoring stops and rewrites
etcd, which takes the API server and the dashboard down in the middle of the operation. On the
control plane, with the node otherwise idle:

```sh
systemctl stop kubeos-dashboard kubeos-dashboard-auth kubeos-console kube-apiserver etcd
ETCDCTL_API=3 etcdctl snapshot restore /var/lib/kubeos/etcd-snapshots/<file> --data-dir=/var/lib/etcd
systemctl start etcd kube-apiserver kubeos-dashboard kubeos-dashboard-auth kubeos-console
```

The Snapshots page shows these same three commands, so you do not have to remember them.

Take a fresh snapshot before any upgrade or risky change.

---

## 12. Node operations

### 12.1 Health card

On **Nodes → (a node) → Details** the KubeOS card shows what an appliance owner needs and the
Kubernetes API does not: **failed systemd units**, **disk usage** of `/`, `/var/lib/kubelet` and the
pod data volume, uptime and load, and the **kubelet / containerd / kubeadm versions**. A node can be
`Ready` while a service on it has failed — this card is how you see that.

### 12.2 Restart, Power off, Shell

The three top-bar buttons act on the node that serves the page. Restart and Power off ask for
confirmation first. The Shell button opens a root terminal on the node (see 4.4 for the one-time
certificate step).

### 12.3 Joining and leaving are covered in sections 7 and 8.

### 12.4 Notifications and alerts

KubeOS sends its own alerts by email: a disk that is almost full, certificates that are about
to expire, and a node that is not `Ready`. The installer asks for the administrator address;
the SMTP relay that actually delivers the mail is configured afterwards.

**The administrator address** is stored in `/etc/kubeos/admin-email`. It is a local "send
alerts to" setting: never verified, and never sent anywhere except the SMTP relay you
configure.

**The SMTP relay** is set on the dashboard's **Notifications** page: host, port, TLS
(STARTTLS, TLS or none), username, password, and an optional From address. **Save** writes
`/etc/kubeos/smtp.conf` and `/etc/msmtprc` (both `0600`, root only); the password is never sent
back to the page. **Send test email** sends one message to the administrator address, so you
know the relay works before an alert depends on it.

The same settings can be written from the CLI:

```sh
kubeos-alerts-config show
kubeos-alerts-config set --email admin@example.com \
    --smtp-host smtp.gmail.com --smtp-port 587 \
    --smtp-user you@gmail.com --smtp-from you@gmail.com --smtp-tls starttls \
    --smtp-password '<app password>'
kubeos-alerts-config test
```

**What is checked.** `kubeos-alerts` runs every 15 minutes from `kubeos-alerts.timer` and
checks the disks, the control-plane certificates and the node's `Ready` state. A check that
keeps failing is mailed once per day, not every run; the "already told them" record is
`/var/lib/kubeos/alerts-state.json`. `kubeos-alerts --dry-run` prints what would be sent and
sends nothing.

**Gmail example.** Gmail does not accept an account password over SMTP. Enable 2-Step
Verification, create an **App password** (Google Account → Security → App passwords), and use
`smtp.gmail.com`, port `587`, STARTTLS, with that app password. Revoke the app password when
you no longer need it.

**Without a relay.** A node with no SMTP relay is still a working node: `kubeos-alerts` says
"no SMTP relay … nothing can be delivered" and exits 0, and the Notifications page shows the
address with the test button disabled.

---

## 13. Command line reference

Everything is installed and configured; log in on any node.

```sh
kubectl get nodes -o wide          # the cluster's machines and their addresses
kubectl get pods -A -o wide        # everything running, and on which node
kubectl top nodes                  # CPU and memory per node (metrics-server is included)
kubectl -n <ns> logs <pod> -f      # follow a pod's logs
kubectl -n <ns> exec -it <pod> -- sh   # a shell inside a pod

sudo kubeos-trust-ca --system      # trust the cluster CA on this machine
systemctl status kubelet           # the node's Kubernetes agent
journalctl -u kubelet -f           # its log

kubeos-dashboard-status            # dashboard and node health
kubeos-node-token                  # print the join string for a new worker
kubeos-disks-create vg|thinpool    # create the data volume group / thin pool
kubeos-nfs attach|list|browse      # attach and browse an NFS export
kubeos-rebalance plan|run          # spread the pods over the nodes
kubeos-node-restart                # restart this node (typed confirmation)
kubeos-node-poweroff               # power off this node (typed confirmation)
kubeos-alerts                      # check and send the alerts now
kubeos-alerts-config show|set|test # notification settings
```

Versions on a current KubeOS node: Kubernetes v1.37, containerd 2.x, Debian 13 base.

---

## 14. Troubleshooting

| Symptom | Cause and what to do |
|---|---|
| **The dashboard shows a black page with three dots for more than a few seconds** | The dashboard cannot reach the cluster's API server (the control plane is off, restarting, or unreachable). KubeOS replaces that screen with a card explaining the wait, and reloads the page by itself once the API answers. Nothing to do — but if it stays, check the control plane: `systemctl status kube-apiserver` on it, and the network between the machines |
| **Node dashboard shows only that machine, with "This machine is not part of a cluster"** | The cluster removed this node (section 8). It rebuilds itself as a standalone node in about two minutes. To put it back into a cluster, paste a join string on that page |
| **Browser warns about the certificate** | Normal on the first visit: the cluster has its own CA. Accept once, or install the CA with `sudo kubeos-trust-ca --system` / `--browser <user>` (section 4.2) |
| **Sign-in answers "too many attempts" even with the right password** | After five wrong passwords the dashboard refuses that browser's address for five minutes. Wait five minutes (or use another machine) and sign in again |
| **`Join this node` fails** | The bootstrap token has expired (they last about an hour) or the network cannot reach the control plane. Generate a fresh token on the cluster and paste it again. Re-joining a machine whose record still exists is handled automatically |
| **Pods stay `Pending`** | Not enough CPU/memory on the nodes, or the pod asks for a volume that cannot be provisioned. The pod's Events in the dashboard say which |
| **A whole node is empty after joining** | Kubernetes does not move running pods. Use **Rebalance** (section 9) |
| **Pods on different nodes cannot reach each other** | The nodes must be on the same Layer-2 network (or route each other). KubeOS installs the routes between the nodes' pod networks; if a node was recently re-joined, give it 15 seconds for the routes to be refreshed |
| **Dashboard is slow or asks you to sign in again** | Sessions last 12 hours. After a restart of the dashboard service you may need to sign in again |
| **Shell button says the certificate is untrusted** | Open `https://<node-address>:30444` once in the same browser and accept the certificate (section 4.4) |

A one-screen health check of the whole fleet. It is a support tool that ships with the KubeOS
source (not installed on the nodes); run it from an administration machine that can SSH to the
nodes:

```sh
KUBEOS_NODES="192.168.122.5 192.168.122.6 192.168.122.7" \
  KUBEOS_VM_KEY=~/.ssh/id_ed25519 sh tools/kubeos-doctor.sh
# or one node at a time:
sh tools/kubeos-doctor.sh --node 192.168.122.5 --node 192.168.122.6
```

It reports per node: readiness, the services, both web ports, the certificate fingerprint, and
whether a new node could join.

---

## 15. Limits and known constraints

- **One control plane.** There is exactly one machine holding etcd and the API server. If it is off,
  the cluster's API is off; worker nodes keep running their existing containers, but nothing can be
  scheduled or changed until it is back. High availability (three control planes) is not part of
  KubeOS today.
- **No virtual machines.** KubeOS runs containers. It does not create or manage VMs.
- **Flat network assumed.** Nodes' pod networks are connected with host routes, which is what a
  typical switched network needs; pods on different nodes must be able to reach each other's node
  addresses.
- **The cluster CA's private key is stored in the cluster** (a Secret), so every node can sign its
  own dashboard certificate without one machine having to be online. That keeps adding nodes simple;
  treat every node as equally trusted.
- **The dashboard account is the node's account.** KubeOS does not have its own user database: you
  sign in with the node's Linux account, so account management is account management on the node.
- **Kubernetes never rebalances running pods.** That is by design in Kubernetes, not a KubeOS
  limitation — section 9 is the answer.
- **The kernel is KubeOS's own and unsigned.** A node runs `6.12.117-kubeos`
  (`dpkg-query -W linux-image-kubeos`), built by KubeOS and shipped from the KubeOS package
  repository, not Debian's kernel — the ISO installs it and `apt upgrade` can never move a node to
  a kernel KubeOS has not published. Because it is not signed, **UEFI Secure Boot must be off**
  (section 2); the alternative, signing it with a KubeOS key and enrolling that key on each
  machine (MOK), is not implemented today.

---

## 16. Appendix: ports, services and paths

### Ports

| Port | Protocol | What |
|---|---|---|
| 30443 | HTTPS | The KubeOS dashboard (sign-in, then the Kubernetes UI) |
| 30444 | HTTPS + WebSocket | The node's console: the Shell button, snapshots, node actions |
| 6443 | HTTPS | The Kubernetes API (used by kubectl and by every node) |
| 2379 / 2380 | HTTPS | etcd, control plane only (client / peer) |

Dashboard and console certificates are signed by the cluster CA. The console's token lives in the
cluster Secret `kubeos-system/kubeos-console-token` and never reaches the browser.

### Host services on every node

| Service | What it does |
|---|---|
| `kubelet` | Kubernetes node agent |
| `containerd` | Container runtime |
| `kubeos-dashboard` | The dashboard application |
| `kubeos-dashboard-auth` | Sign-in gateway, membership check, progress pages |
| `kubeos-console` | The host console (Shell, snapshots, node actions) |
| `kubeos-pod-routes` (timer) | Keeps the routes between the nodes' pod networks |

The control plane node additionally runs `etcd`, `kube-apiserver`,
`kube-controller-manager`, `kube-scheduler`, `kube-proxy`, `kubeos-coredns`,
`kubeos-metrics-server` and `kubeos-storage-provisioner`.

### Important paths

| Path | What |
|---|---|
| `/etc/kubeos-dashboard/` | Dashboard configuration, certificates, console token |
| `/var/lib/kubeos/etcd-snapshots/` | Backup files taken from the Snapshots page |
| `/etc/kubernetes/` | Kubernetes configuration (control plane only) |
| `/opt/local-path-provisioner` | Default storage location for PersistentVolumes |
| `/usr/bin/kubeos-trust-ca` | Installs the cluster CA into a trust store |
| `/usr/bin/kubeos-node-join` | The join helper the dashboard calls |
| `/usr/bin/kubeos-node-standalone` | The helper that rebuilds a removed node |

### Licence

KubeOS is free software under the **Apache License 2.0**. The licence, the notices and the list of
third-party components — with where to obtain their source — are installed on every node under
`/usr/share/doc/kubeos/` and `/usr/share/doc/kubeos-dashboard/`. The dashboard is based on Headlamp
(Apache-2.0, The Kubernetes Authors); KubeOS is not affiliated with, endorsed by or sponsored by the
Kubernetes project, the CNCF, the Debian project or the Headlamp maintainers.

### Glossary

- **Node** — a machine running KubeOS as part of a cluster.
- **Control plane** — the node that runs etcd and the Kubernetes API. The first machine installed.
- **Worker** — any other node of the cluster.
- **Pod** — the smallest unit Kubernetes runs (one or more containers).
- **Deployment** — a controller that keeps N copies of a pod running and recreates them when they
  die or their node goes away.
- **StorageClass `local-path`** — the default storage KubeOS provides.
- **Join string** — the `KOSJOIN1.…` code that adds a machine to a cluster.
