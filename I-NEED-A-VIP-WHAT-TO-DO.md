# I Need a VIP — What to Do?

**Full path to this doc:** `Keepalived/I-NEED-A-VIP-WHAT-TO-DO.md`  
**This folder (`Keepalived/`) is the source of truth for VIP setup with Keepalived.**

---

## 1. What is a VIP and why do I need it?

A **Virtual IP (VIP)** is a single IP address that clients use to reach a service, while the actual service runs on one of several physical machines. If that machine fails, the VIP “moves” to another machine so clients keep using the same IP without reconfiguring.

**Typical use:**
- High availability: one IP for your API, database, or app; when the current host dies, another takes over the IP.
- No DNS or client changes: clients always use the VIP; only the backend that holds it changes.

**You need a VIP when:** You have two (or more) servers and want one stable IP that always points to a working server, with automatic failover.

---

## 2. How does Keepalived give me a VIP?

**Keepalived** uses the **VRRP** protocol (Virtual Router Redundancy Protocol):

- All nodes are on the same Layer 2 network (same subnet/VLAN).
- They agree who “owns” the VIP:
  - **MASTER** — currently holds the VIP and responds to traffic.
  - **BACKUP** — does not hold the VIP; takes over if the MASTER disappears or fails its health check.
- They send small “advertisements” (heartbeats). If the MASTER stops sending them or fails a check, a BACKUP with the next-highest **priority** becomes the new MASTER and takes the VIP.

So: you run Keepalived on each machine with the **same VIP** and **same virtual_router_id**; each node has a different **priority** and **state** (one MASTER, rest BACKUP). The VIP floats to the MASTER; when that node fails, it floats to the next BACKUP.

---

## 3. Step-by-step: what to do when you need a VIP

### Step 1 — Plan the IPs

| What | Example | Notes |
|------|---------|--------|
| Node 1 IP | `192.168.10.6` | Real interface IP on machine 1 |
| Node 2 IP | `192.168.10.10` | Real interface IP on machine 2 |
| **VIP** | `192.168.10.50` | Must be in the **same subnet** as the nodes and **not** used by any other device |

- All three must be on the same L2 segment (same subnet/VLAN).
- The VIP is only configured by Keepalived on the current MASTER; no static assignment elsewhere.

### Step 2 — Choose which node is preferred (MASTER)

- The node that should hold the VIP when both are healthy = **MASTER**, higher **priority** (e.g. 150).
- The other = **BACKUP**, lower priority (e.g. 140).
- If you have more nodes, order them by priority (e.g. 150, 140, 130); highest = MASTER, others BACKUP.

### Step 3 — Install Keepalived on each node

**Option A — Docker (recommended, same image as in your setups)**

- Install Docker (and Docker Compose) on each machine.
- Use the `docker-compose.yml` template from this folder; it uses `arcts/keepalived:latest`.
- You will mount `keepalived.conf` and optionally a check script (see templates).

**Option B — System package**

- **Debian/Ubuntu:** `sudo apt-get install keepalived`
- **RHEL/CentOS:** `sudo yum install keepalived`
- Config file: `/etc/keepalived/keepalived.conf`
- Start: `sudo systemctl enable --now keepalived`

### Step 4 — Pick the network interface

- The VIP will be added on the same interface where your node IP lives (e.g. `eth0`).
- **Detect it:**  
  `ip route | grep default` → use the interface name (e.g. `eth0`).
- You will put this in Keepalived as `interface <name>`.

### Step 5 — Write `keepalived.conf` for each node

- Use the template in this folder: **`Keepalived/keepalived.conf.template`**.
- Replace every placeholder with your values:
  - `ROUTER_ID` — unique per node (e.g. `NODE1`, `NODE2`).
  - `STATE` — `MASTER` on the preferred node, `BACKUP` on the others.
  - `INTERFACE` — the interface from Step 4 (e.g. `eth0`).
  - `PRIORITY` — higher = MASTER (e.g. 150 / 140).
  - `MY_IP` — this node’s real IP.
  - `PEER_IP` — the other node’s IP (for 2 nodes); for 3+ nodes, list all other IPs in `unicast_peer { }`.
  - `AUTH_PASS` — same password on all nodes (VRRP authentication).
  - `VIP_ADDRESS` — your chosen VIP (no /32 in the template; we add /32 in config).

- **Important:**  
  - `virtual_router_id` must be **the same** on all nodes (e.g. 51).  
  - `auth_pass` must be **the same** on all nodes.  
  - Only `state`, `priority`, `unicast_src_ip`, and `router_id` differ per node.

### Step 6 — Optional: health check script

- If you want the VIP to move when an app fails (e.g. API down), add a **track_script** that runs a script:
  - Script exits **0** → node is OK, can hold VIP.
  - Script exits **non-zero** → node is considered bad; VIP moves to a BACKUP.
- Use **`Keepalived/check_script.sh.template`** and point `vrrp_script` to it (e.g. `/etc/keepalived/check_script.sh`).
- If you don’t need this, you can use a script that always `exit 0` so failover is only by heartbeat (MASTER gone = BACKUP takes over).

### Step 7 — Start Keepalived on all nodes

- **Docker:**  
  - Put `keepalived.conf` and (if used) `check_script.sh` where the compose file expects them.  
  - Run: `docker compose up -d` in the directory with `docker-compose.yml`.
- **System:**  
  - Copy config to `/etc/keepalived/keepalived.conf`, script to `/etc/keepalived/check_script.sh` (mode 755).  
  - `sudo systemctl start keepalived` (and `enable` if you want it on boot).

### Step 8 — Verify

- On the node that should be MASTER:
  - `ip addr show INTERFACE` — you should see the VIP (e.g. `192.168.10.50/32`) on that interface.
- From another machine:
  - `ping VIP` — should reply from the current MASTER.
- Stop Keepalived (or break the health check) on the MASTER: the VIP should appear on the BACKUP within a few seconds (depends on `interval` / `fall`).

---

## 4. What the Keepalived config does (section by section)

Below is what each part of the config means. Your actual file should look like the template, with your values filled in.

### global_defs

```text
global_defs {
  router_id MY_ROUTER_ID
}
```

- **router_id** — A name that identifies this node in logs. Must be **different per node** (e.g. `NODE1`, `NODE2`). No spaces.

### vrrp_script (optional but useful)

```text
vrrp_script chk_script {
  script "/etc/keepalived/check_script.sh"
  interval 2
  timeout 1
  fall 2
  rise 2
}
```

- **script** — Path to a script. Run every `interval` seconds (e.g. 2).
- **timeout** — Script must finish within this time (seconds).
- **fall** — How many failures before the node is considered down (VIP released).
- **rise** — How many successes after a failure before the node is considered up again.
- Exit 0 = OK; non-zero = failure. If you don’t use a script, you can remove `vrrp_script` and the `track_script` block; then only VRRP heartbeat decides who holds the VIP.

### vrrp_instance

```text
vrrp_instance VI_1 {
  state MASTER
  interface eth0
  virtual_router_id 51
  priority 150
  advert_int 1
  unicast_src_ip 192.168.10.6
  unicast_peer {
    192.168.10.10
  }
  authentication {
    auth_type PASS
    auth_pass YourSecretPassword
  }
  virtual_ipaddress {
    192.168.10.50/32
  }
  track_script {
    chk_script
  }
}
```

- **state** — `MASTER` or `BACKUP`. Hint for initial election; priority decides if both start.
- **interface** — Interface where the VIP will be added (e.g. `eth0`).
- **virtual_router_id** — **Same number on all nodes** (1–255). Identifies the VRRP group.
- **priority** — Higher = more likely to be MASTER (e.g. 150 for MASTER, 140 for BACKUP).
- **advert_int** — Seconds between VRRP advertisements (e.g. 1).
- **unicast_src_ip** — **This node’s** real IP. Required when using unicast.
- **unicast_peer** — IP(s) of the **other** node(s). No multicast; only these peers get VRRP messages. List every other node’s IP.
- **authentication** — `auth_type PASS` and same `auth_pass` on all nodes (prevents rogue VRRP).
- **virtual_ipaddress** — Your VIP with `/32` (single host). Same on all nodes.
- **track_script** — (Optional) Run the named `vrrp_script`; if it fails, this node drops the VIP so a BACKUP can take it.

---

## 5. Example: full Keepalived config (2 nodes)

**Node 1 (192.168.10.6) — MASTER, priority 150**

```text
global_defs {
  router_id NODE1
}

vrrp_script chk_script {
  script "/etc/keepalived/check_script.sh"
  interval 2
  timeout 1
  fall 2
  rise 2
}

vrrp_instance VI_1 {
  state MASTER
  interface eth0
  virtual_router_id 51
  priority 150
  advert_int 1
  unicast_src_ip 192.168.10.6
  unicast_peer {
    192.168.10.10
  }
  authentication {
    auth_type PASS
    auth_pass MySecretVRRPPass
  }
  virtual_ipaddress {
    192.168.10.50/32
  }
  track_script {
    chk_script
  }
}
```

**Node 2 (192.168.10.10) — BACKUP, priority 140**

Same as above, but change:

- `router_id NODE2`
- `state BACKUP`
- `priority 140`
- `unicast_src_ip 192.168.10.10`
- `unicast_peer { 192.168.10.6 }`

Everything else (virtual_router_id, auth_pass, virtual_ipaddress, script path) must be identical.

---

## 6. Templates in this folder

| File | Purpose |
|------|--------|
| **keepalived.conf.template** | Copy and replace placeholders for each node. |
| **check_script.sh.template** | Optional health check; exit 0 = OK. Customize (e.g. curl your API). |
| **docker-compose.yml.template** | Run Keepalived in Docker (arcts/keepalived:latest). Adjust paths and image if needed. |

Use these as the source of truth; copy out of this folder and edit for your environment (no Cursor or automation required).

---

## 7. Quick reference: “I need a VIP” checklist

1. Choose **VIP** in the same subnet as the nodes; ensure it’s free.
2. Decide **MASTER** (higher priority) and **BACKUP(s)** (lower priorities).
3. Install Keepalived (Docker or system package) on every node.
4. Detect **interface** (e.g. `eth0`) and use it in config.
5. For each node: copy **keepalived.conf.template**, fill in **ROUTER_ID**, **STATE**, **PRIORITY**, **MY_IP**, **PEER_IP(s)**, **AUTH_PASS**, **VIP**, **INTERFACE**; keep **virtual_router_id** and **auth_pass** the same everywhere.
6. (Optional) Deploy **check_script.sh** and reference it in **vrrp_script** / **track_script**.
7. Start Keepalived on all nodes (compose or systemd).
8. Verify: `ip addr` on MASTER shows VIP; ping VIP from elsewhere; test failover by stopping Keepalived on MASTER.

This document and the templates in **Keepalived/** are the single source of truth for “I need a VIP, what to do?” — you can follow them without Cursor or any other tool.
