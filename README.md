# Pi-hole Network-Wide Ad Blocking Setup

Complete guide for setting up Pi-hole on Windows 11 with Docker and configuring ASUS router for network-wide ad blocking.

---

## Overview

Pi-hole is a network-level ad blocker that acts as a DNS sinkhole. Instead of blocking ads in each browser/device, Pi-hole blocks them at the network level — every device on your network gets ad blocking automatically.

```
┌─────────────────────────────────────────────────────────────────┐
│                        YOUR NETWORK                             │
│                                                                 │
│  Internet ──► Router ──► Pi-hole (192.168.0.14) ──► Devices     │
│                              │                                  │
│                              ▼                                  │
│                    ┌─────────────────┐                          │
│                    │ DNS Query:      │                          │
│                    │ ads.google.com  │                          │
│                    │       ↓         │                          │
│                    │ Returns: 0.0.0.0│                          │
│                    │ (Ad blocked!)   │                          │
│                    └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

---

## System Architecture

| Component | Details |
|-----------|---------|
| Pi-hole Host | Mini PC (192.168.0.14) |
| Router | ASUS TUF Gaming BE3600 (WiFi 7) |
| Pi-hole Port | 53 (DNS), 8082 (Web UI) |
| Docker | Running on Windows 11 + WSL2 |

---

## What Pi-hole Blocks

### ✅ Effectively Blocked

- Banner ads on websites
- Tracking scripts (Google Analytics, Facebook Pixel)
- Malware domains
- Telemetry (Windows, smart TVs, IoT devices)
- Mobile app ads (many, not all)
- Pop-up ads
- Crypto miners

### ❌ Cannot Block (First-Party Ads)

| Service | Why | Alternative |
|---------|-----|-------------|
| YouTube ads | Served from same domain as videos | uBlock Origin, YouTube Premium |
| Twitch ads | Same domain as streams | uBlock Origin |
| Facebook/Instagram in-app | First-party ads | No easy solution |
| Reddit promoted posts | Same domain | uBlock Origin |

---

## Installation

### Prerequisites

- Docker Desktop running on mini PC
- Mini PC has static IP: 192.168.0.14
- Windows Firewall access

### Step 1: Create Pi-hole Directory

```powershell
mkdir C:\pihole
cd C:\pihole
```

### Step 2: Create Docker Compose File

Create `C:\pihole\compose.yaml`:

```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8082:80/tcp"
    environment:
      TZ: 'Australia/Sydney'
      WEBPASSWORD: 'your-secure-password-here'
      DNSMASQ_LISTENING: 'all'
      FTLCONF_LOCAL_IPV4: '192.168.0.14'
    volumes:
      - pihole_data:/etc/pihole
      - dnsmasq_data:/etc/dnsmasq.d
    restart: unless-stopped

volumes:
  pihole_data:
  dnsmasq_data:
```

**Important Notes:**
- Port `8082` is used for web UI to avoid conflicts with Ente (8080) and Nextcloud (8081)
- Replace `your-secure-password-here` with a strong password
- Update `TZ` to your timezone
- Update `FTLCONF_LOCAL_IPV4` to your mini PC's IP

### Step 3: Start Pi-hole

```powershell
cd C:\pihole
docker compose up -d
```

### Step 4: Set Admin Password

The default password may not work. Set a new one.
Open the Exec of the running pi-hole docker container and type the following

```powershell
pihole setpassword
```

Enter your desired password when prompted.

### Step 5: Open Windows Firewall Ports

Run PowerShell as Administrator on mini PC:

```powershell
New-NetFirewallRule -DisplayName "Pi-hole DNS UDP" -Direction Inbound -LocalPort 53 -Protocol UDP -Action Allow
New-NetFirewallRule -DisplayName "Pi-hole DNS TCP" -Direction Inbound -LocalPort 53 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "Pi-hole Web UI" -Direction Inbound -LocalPort 8082 -Protocol TCP -Action Allow
```

### Step 6: Verify Pi-hole is Running

```powershell
# Check container is running
docker ps | Select-String pihole

# Test DNS resolution locally
nslookup google.com 127.0.0.1
```

### Step 7: Access Web UI

Open: http://192.168.0.14:8082/admin

Login with the password you set in Step 4.

---

## Router Configuration (ASUS TUF BE3600)

### Access Router Admin

1. Open: http://192.168.0.1
2. Login with your router credentials

### Configure WAN DNS (Optional)

1. Go to **WAN** (left sidebar)
2. Under **WAN DNS Setting**:
   - **DNS Server**: Manual Setting
   - **DNS Server1**: `192.168.0.14`
   - **DNS Server2**: `8.8.8.8`
3. **Prevent client auto DoH**: **Yes** (Important!)
4. Click **Apply**

### Configure DHCP DNS (Required)

This is the critical step that makes all devices use Pi-hole:

1. Go to **LAN** (left sidebar)
2. Click **DHCP Server** tab
3. Under **DNS and WINS Server Setting**:
   - **DNS Server 1**: `192.168.0.14`
   - **DNS Server 2**: `8.8.8.8` (fallback)
   - **Advertise router's IP in addition to user-specified DNS**: **No**
4. Click **Apply**

### Why Both Settings?

| Setting | Purpose |
|---------|---------|
| WAN DNS | Router's own DNS lookups |
| DHCP DNS | What devices receive when connecting |
| Prevent auto DoH | Stops browsers bypassing Pi-hole |

---

## Verify Pi-hole is Working

### Step 1: Renew DHCP on Your Device

On Windows:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

Or simply toggle WiFi off/on.

### Step 2: Check DNS Server

```powershell
nslookup google.com
```

Expected output:
```
Server:  192.168.0.14    <-- Should be Pi-hole IP
Address: 192.168.0.14

Name:    google.com
Address: 142.250.xxx.xxx
```

### Step 3: Test Ad Blocking

```powershell
nslookup ads.google.com 192.168.0.14
```

Expected output:
```
Name:    ads.google.com
Addresses:  ::
          0.0.0.0    <-- Blocked!
```

### Step 4: Check Pi-hole Dashboard

Visit http://192.168.0.14:8082/admin

You should see:
- **Total Queries**: Increasing
- **Queries Blocked**: Showing blocked requests
- **Clients**: Your devices listed

### Step 5: Browse Ad-Heavy Sites

Test sites:
- https://www.speedtest.net
- https://www.cnn.com
- https://www.msn.com

You should see significantly fewer (or no) ads.

---

## Troubleshooting

### Problem: DNS Timeout

**Symptom:**
```
nslookup google.com 192.168.0.14
DNS request timed out.
```

**Solutions:**

1. Check Pi-hole container is running:
   ```powershell
   docker ps | Select-String pihole
   ```

2. Open firewall ports (see Step 5 in Installation)

3. Restart Pi-hole:
   ```powershell
   cd C:\pihole
   docker compose restart
   ```

### Problem: Device Still Using Router DNS

**Symptom:**
```
nslookup google.com
Server:  TUF-BE3600-XXXX
Address:  192.168.0.1    <-- Wrong! Should be .14
```

**Solutions:**

1. Verify DHCP settings in router:
   - LAN → DHCP Server → DNS Server 1 = `192.168.0.14`
   - "Advertise router's IP in addition to user-specified DNS" = **No**

2. Renew DHCP lease:
   ```powershell
   ipconfig /release
   ipconfig /renew
   ipconfig /flushdns
   ```

3. Restart the device

### Problem: Some Ads Still Appearing

**Causes:**
- First-party ads (YouTube, Facebook) — cannot be blocked
- Cached DNS — flush with `ipconfig /flushdns`
- Browser DoH enabled — disable in browser settings
- Missing blocklists — add more lists in Pi-hole

**Add More Blocklists:**

1. Go to Pi-hole Admin → **Adlists**
2. Add popular lists:
   ```
   https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
   https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt
   https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Spam/hosts
   ```
3. Go to **Tools** → **Update Gravity**

### Problem: Pi-hole Blocking Too Much

**Symptom:** Legitimate sites not loading

**Solutions:**

1. Check Query Log for blocked domain
2. Whitelist the domain:
   - Pi-hole Admin → **Whitelist**
   - Add the blocked domain

### Problem: Internet Down When Mini PC is Off

**This is expected.** Pi-hole must be running for DNS to work.

**Solutions:**

1. Keep mini PC running 24/7 (recommended)
2. Or set DNS Server 2 in router DHCP to `8.8.8.8` (fallback)

### Problem: Wrong Password for Pi-hole Admin

**Solution:**
```powershell
docker exec -it pihole pihole -a -p
```

Enter new password when prompted.

---

## Management Commands

### View Pi-hole Status

```powershell
docker exec pihole pihole status
```

### View Recent Blocked Domains

```powershell
docker exec pihole pihole -t
```

### Update Pi-hole

```powershell
cd C:\pihole
docker compose pull
docker compose up -d
```

### Update Blocklists (Gravity)

```powershell
docker exec pihole pihole -g
```

### Restart Pi-hole

```powershell
cd C:\pihole
docker compose restart
```

### View Logs

```powershell
docker logs pihole --tail 50
```

### Temporarily Disable Blocking

Via Web UI: **Disable** → Choose duration

Or via CLI:
```powershell
# Disable for 5 minutes
docker exec pihole pihole disable 5m

# Re-enable
docker exec pihole pihole enable
```

---

## Recommended Blocklists

Add these in Pi-hole Admin → Adlists:

### Essential Lists

| List | URL |
|------|-----|
| StevenBlack Unified | `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts` |
| AdGuard DNS | `https://v.firebog.net/hosts/AdguardDNS.txt` |
| Easylist | `https://v.firebog.net/hosts/Easylist.txt` |

### Privacy & Tracking

| List | URL |
|------|-----|
| EasyPrivacy | `https://v.firebog.net/hosts/Easyprivacy.txt` |
| Prigent Ads | `https://v.firebog.net/hosts/Prigent-Ads.txt` |

### Malware Protection

| List | URL |
|------|-----|
| RPiList Malware | `https://v.firebog.net/hosts/RPiList-Malware.txt` |
| RPiList Phishing | `https://v.firebog.net/hosts/RPiList-Phishing.txt` |

After adding lists, update gravity:
```powershell
docker exec pihole pihole -g
```

---

## Pi-hole Web UI Reference

**URL:** http://192.168.0.14:8082/admin

### Dashboard

| Metric | Description |
|--------|-------------|
| Total Queries | All DNS requests processed |
| Queries Blocked | Ads/trackers blocked |
| Percent Blocked | Typically 15-30% |
| Domains on Blocklist | Total blocked domains |

### Key Sections

| Section | Use For |
|---------|---------|
| Query Log | See all DNS requests in real-time |
| Whitelist | Allow blocked domains |
| Blacklist | Manually block domains |
| Adlists | Manage blocklist subscriptions |
| Tools → Update Gravity | Refresh blocklists |
| Settings → DNS | Configure upstream DNS |

---

## Network Diagram

```
                           INTERNET
                               │
                               ▼
                    ┌──────────────────┐
                    │   ASUS Router    │
                    │   192.168.0.1    │
                    │                  │
                    │ DHCP DNS Server: │
                    │   192.168.0.14   │
                    └────────┬─────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │   Mini PC   │   │   Main PC   │   │   Phone     │
    │ 192.168.0.14│   │ 192.168.0.6 │   │ 192.168.0.x │
    │             │   │             │   │             │
    │ ┌─────────┐ │   │  DNS Query  │   │  DNS Query  │
    │ │ Pi-hole │◄├───┤─────────────│───┤─────────────│
    │ │ :53     │ │   │             │   │             │
    │ └─────────┘ │   │  Ad-Free!   │   │  Ad-Free!   │
    │ ┌─────────┐ │   └─────────────┘   └─────────────┘
    │ │  Ente   │ │
    │ │ :8080   │ │
    │ └─────────┘ │
    │ ┌─────────┐ │
    │ │Nextcloud│ │
    │ │ :8081   │ │
    │ └─────────┘ │
    └─────────────┘
```

---

## Port Reference

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| Pi-hole DNS | 53 | TCP/UDP | DNS queries |
| Pi-hole Web | 8082 | TCP | Admin dashboard |
| Ente API | 8080 | TCP | Photo sync |
| Ente Web | 3000 | TCP | Web interface |
| Ente MinIO | 3200 | TCP | Object storage |
| Nextcloud | 8081 | TCP | File sync |

---

## Backup & Recovery

### Backup Pi-hole Settings

```powershell
# Export settings via web UI
# Pi-hole Admin → Settings → Teleporter → Export
```

Or via CLI:
```powershell
docker exec pihole pihole -a -t
docker cp pihole:/etc/pihole/teleporter_*.tar.gz C:\pihole\backup\
```

### Restore Pi-hole Settings

```powershell
# Via web UI: Settings → Teleporter → Import
```

### Full Docker Volume Backup

```powershell
# Stop Pi-hole
cd C:\pihole
docker compose down

# Backup volumes
docker run --rm -v pihole_pihole_data:/data -v C:\pihole\backup:/backup alpine tar czf /backup/pihole_data.tar.gz /data
docker run --rm -v pihole_dnsmasq_data:/data -v C:\pihole\backup:/backup alpine tar czf /backup/dnsmasq_data.tar.gz /data

# Restart Pi-hole
docker compose up -d
```

---

## Quick Reference

### Access Points

| Service | URL |
|---------|-----|
| Pi-hole Admin | http://192.168.0.14:8082/admin |
| Router Admin | http://192.168.0.1 |

### Common Commands

```powershell
# Start Pi-hole
cd C:\pihole && docker compose up -d

# Stop Pi-hole
cd C:\pihole && docker compose down

# Restart Pi-hole
cd C:\pihole && docker compose restart

# View logs
docker logs pihole --tail 50

# Update blocklists
docker exec pihole pihole -g

# Change password
docker exec -it pihole pihole -a -p

# Check status
docker exec pihole pihole status

# Temporarily disable (5 min)
docker exec pihole pihole disable 5m

# Re-enable
docker exec pihole pihole enable
```

### Verify DNS is Working

```powershell
# Check which DNS server is being used
nslookup google.com

# Test ad blocking
nslookup ads.google.com 192.168.0.14

# Flush DNS cache
ipconfig /flushdns
```

---

## Files Location

| File | Path |
|------|------|
| Docker Compose | C:\pihole\compose.yaml |
| Pi-hole Config | Docker volume: pihole_data |
| DNS Config | Docker volume: dnsmasq_data |

---

## Version History

| Date | Change |
|------|--------|
| 2026-01-07 | Initial Pi-hole setup |
| 2026-01-07 | Configured ASUS TUF BE3600 router |
| 2026-01-07 | Added Windows Firewall rules |
| 2026-01-07 | Verified ad blocking working |

---

*Last updated: January 2026*