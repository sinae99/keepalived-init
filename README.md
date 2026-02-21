# Keepalived — source of truth for VIP setup

This folder is the **source of truth** for “I need a VIP, what do I do?”. Use it to learn and to set up a Virtual IP with Keepalived without depending on any other tool.

## Full path to the main doc

**`Keepalived/I-NEED-A-VIP-WHAT-TO-DO.md`**

Read that document for:
- What a VIP is and why use Keepalived
- Step-by-step what to do (plan IPs, install, config, start, verify)
- What the Keepalived config does (section by section)
- Example full config for 2 nodes
- Checklist and quick reference

## Templates (copy and edit for your environment)

| File | Use |
|------|-----|
| **keepalived.conf.template** | Copy once per node; replace ROUTER_ID, STATE, INTERFACE, PRIORITY, MY_IP, PEER_IP, AUTH_PASS, VIP_ADDRESS. |
| **check_script.sh.template** | Optional health check; copy to e.g. `/etc/keepalived/check_script.sh`, chmod +x. |
| **docker-compose.yml.template** | Run Keepalived in Docker (`arcts/keepalived:latest`); set volume paths to your keepalived dir. |

You can use these templates anywhere, anytime — no Cursor or automation required. This folder stays the single reference for VIP + Keepalived.
