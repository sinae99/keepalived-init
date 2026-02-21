# I Need a VIP — What to Do?

**Full path to this doc:** `Keepalived/I-NEED-A-VIP-WHAT-TO-DO.md`  
**This folder (`Keepalived/`) is the source of truth for VIP setup with Keepalived.**

This guide is **universal**: it works for **2 nodes or more** (3, 4, …). Two-node setups are just one example; the same rules and config apply to any number of nodes.

---

## 1. What is a VIP and why do I need it?

A **Virtual IP (VIP)** is a single IP address that clients use to reach a service, while the actual service runs on one of several physical machines. If that machine fails, the VIP “moves” to another machine so clients keep using the same IP without reconfiguring.

**Typical use:**
- High availability: one IP for your API, database, or app; when the current host dies, another takes over the IP.
- No DNS or client changes: clients always use the VIP; only the backend that holds it changes.

**You need a VIP when:** You have two or more servers and want one stable IP that always points to a working server, with automatic failover. The number of nodes can be 2, 3, 4, or more.

---

## 2. How does Keepalived give me a VIP?

**Keepalived** uses the **VRRP** protocol (Virtual Router Redundancy Protocol):

- All nodes are on the same Layer 2 network (same subnet/VLAN).
- They agree who “owns” the VIP:
  - **MASTER** — currently holds the VIP and responds to traffic.
  - **BACKUP** — does not hold the VIP; takes over if the MASTER disappears or fails its health check.
- They send small “advertisements” (heartbeats). If the MASTER stops sending them or fails a check, a BACKUP with the next-highest **priority** becomes the new MASTER and takes the VIP.

So: you run Keepalived on **every** machine with the **same VIP** and **same virtual_router_id**; each node has a different **priority** and **state** (one MASTER, all others BACKUP). The VIP floats to the MASTER; when that node fails, it floats to the BACKUP with the next-highest priority. Works the same for 2 nodes or 10.

---

## 3. Step-by-step: what to do when you need a VIP

### Step 1 — Plan the IPs

| What | Example | Notes |
|------|---------|--------|
| Node 1 IP | `192.168.10.6` | Real interface IP on machine 1 |
| Node 2 IP | `192.168.10.10` | Real interface IP on machine 2 |
| … | … | Add one row per node (Node 3, 4, …) |
| **VIP** | `192.168.10.50` | Must be in the **same subnet** as all nodes and **not** used by any other device |

- **All node IPs and the VIP** must be on the same L2 segment (same subnet/VLAN).
- The VIP is only configured by Keepalived on the current MASTER; no static assignment elsewhere.
- Works for **any number of nodes** (2, 3, 4, …).

### Step 2 — Choose which node is preferred (MASTER)

- **One** node should hold the VIP when everyone is healthy → that one is **MASTER** with the **highest priority** (e.g. 150).
- **All other** nodes are **BACKUP** with **lower priorities** (e.g. 140, 130, 120, …).
- Order by preference: 1st choice = highest priority, 2nd = next, etc.  
  Examples:  
  - 2 nodes: MASTER 150, BACKUP 140.  
  - 3 nodes: MASTER 150, BACKUP 140, BACKUP 130.  
  - 4+ nodes: same idea — one highest, then descending.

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
- **Copy the template once per node** and replace placeholders with that node’s values:
  - `ROUTER_ID` — unique per node (e.g. `NODE1`, `NODE2`, `NODE3`, …).
  - `STATE` — `MASTER` on the preferred node, `BACKUP` on all others.
  - `INTERFACE` — the interface from Step 4 (e.g. `eth0`).
  - `PRIORITY` — higher = preferred; one MASTER (e.g. 150), rest BACKUP (140, 130, …).
  - `MY_IP` — **this** node’s real IP.
  - **`unicast_peer`** — list **every other node’s IP**, one per line. Do **not** include this node’s IP.  
    - 2 nodes: one line (the other node).  
    - 3 nodes: two lines (the other two).  
    - N nodes: N−1 lines (all nodes except this one).
  - `AUTH_PASS` — same password on **all** nodes (VRRP authentication).
  - `VIP_ADDRESS` — your chosen VIP (template adds /32 in config).

- **Same on every node:** `virtual_router_id`, `auth_pass`, `virtual_ipaddress`, script path, `interface` (if same on all).  
- **Different per node:** `router_id`, `state`, `priority`, `unicast_src_ip`, and the list of IPs in `unicast_peer`.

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
- **unicast_peer** — IP(s) of **all other** nodes (every node except this one). One line per peer. 2 nodes = 1 line; 3 nodes = 2 lines; N nodes = N−1 lines. No multicast; only these peers get VRRP messages.
- **authentication** — `auth_type PASS` and same `auth_pass` on all nodes (prevents rogue VRRP).
- **virtual_ipaddress** — Your VIP with `/32` (single host). Same on all nodes.
- **track_script** — (Optional) Run the named `vrrp_script`; if it fails, this node drops the VIP so a BACKUP can take it.

---

## 5. Examples: full Keepalived config (2 nodes and 3 nodes)

### 5a. Two nodes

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

Same as above, but change only these per-node values:

- `router_id NODE2`
- `state BACKUP`
- `priority 140`
- `unicast_src_ip 192.168.10.10`
- `unicast_peer { 192.168.10.6 }` (the other node’s IP)

Everything else (virtual_router_id, auth_pass, virtual_ipaddress, script path) must be identical on both nodes.

---

### 5b. Three nodes (same idea for 4+)

**Node 1 (192.168.10.6) — MASTER, priority 150**

- `unicast_src_ip 192.168.10.6`
- `unicast_peer {` two lines: `192.168.10.10` and `192.168.10.12` (both other nodes)

**Node 2 (192.168.10.10) — BACKUP, priority 140**

- `router_id NODE2`, `state BACKUP`, `priority 140`
- `unicast_src_ip 192.168.10.10`
- `unicast_peer {` two lines: `192.168.10.6` and `192.168.10.12`

**Node 3 (192.168.10.12) — BACKUP, priority 130**

- `router_id NODE3`, `state BACKUP`, `priority 130`
- `unicast_src_ip 192.168.10.12`
- `unicast_peer {` two lines: `192.168.10.6` and `192.168.10.10`

Rule: on each node, **unicast_peer** lists **every other node’s IP**, one per line; never include this node’s IP. Same **virtual_router_id**, **auth_pass**, **VIP**, and **interface** on all. For 4+ nodes, add one line per extra node in **unicast_peer** and assign the next lower priority (e.g. 120, 110, …).

---

## 6. Templates in this folder

| File | Purpose |
|------|--------|
| **keepalived.conf.template** | Copy **once per node**; replace placeholders. **unicast_peer**: one line per *other* node (2 nodes → 1 line, 3 → 2 lines, N → N−1 lines). Same template for any number of nodes. |
| **check_script.sh.template** | Optional health check; exit 0 = OK. Customize (e.g. curl your API). |
| **docker-compose.yml.template** | Run Keepalived in Docker (arcts/keepalived:latest). Adjust paths and image if needed. |

Use these as the source of truth; copy out of this folder and edit for your environment (no Cursor or automation required). Works for 2 or more nodes.

---

## 7. Quick reference: “I need a VIP” checklist

1. Choose **VIP** in the same subnet as all nodes; ensure it’s free.
2. Decide **one MASTER** (highest priority) and **all others BACKUP** (lower priorities). Works for 2, 3, 4, or more nodes.
3. Install Keepalived (Docker or system package) on **every** node.
4. Detect **interface** (e.g. `eth0`) and use it in config.
5. For **each** node: copy **keepalived.conf.template**, fill in **ROUTER_ID**, **STATE**, **PRIORITY**, **MY_IP**, and **unicast_peer** (list **every other node’s IP**, one per line; N nodes → N−1 peer lines). Use the same **AUTH_PASS**, **VIP**, **INTERFACE**, and **virtual_router_id** on all nodes.
6. (Optional) Deploy **check_script.sh** and reference it in **vrrp_script** / **track_script**.
7. Start Keepalived on all nodes (compose or systemd).
8. Verify: `ip addr` on MASTER shows VIP; ping VIP from elsewhere; test failover by stopping Keepalived on MASTER (VIP should move to next-highest priority BACKUP).

This document and the templates in **Keepalived/** are the single source of truth for “I need a VIP, what to do?” — universal for 2 or more nodes, no Cursor or other tool required.
