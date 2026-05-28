# 🛡️ BIND9 RPZ Windows Update Sinkhole

A BIND9 **Response Policy Zone (RPZ)** configuration that blocks Windows Update, Delivery Optimization, and Microsoft telemetry traffic at the DNS layer across your entire network.

---

## Table of Contents

- [How It Works](#how-it-works)
- [What Gets Blocked](#what-gets-blocked)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Ubuntu / Debian](#ubuntu--debian)
  - [Fedora / RHEL / CentOS](#fedora--rhel--centos)
- [Post-Installation Testing](#post-installation-testing)
- [Architectural Limitations](#architectural-limitations)
- [Intentionally Excluded Domains](#intentionally-excluded-domains)
- [Updating the Zone File](#updating-the-zone-file)
- [License](#license)

---

## How It Works

This repository provides a BIND9 RPZ zone file (`db.rpz.windowsupdate`) that intercepts DNS queries for Microsoft Update domains and returns `0.0.0.0`, preventing clients from reaching update servers entirely. Because it operates at the resolver level, it applies to **every device** on your network that uses this BIND9 instance for DNS — no per-host configuration required.

RPZ is preferred over a standard authoritative zone because it supports wildcard matching (e.g. `*.windowsupdate.microsoft.com`) correctly, which standard BIND zones do not.

---

## What Gets Blocked

| Category | Examples |
|---|---|
| Core Windows Update | `windowsupdate.microsoft.com`, `update.microsoft.com` |
| Download CDN | `download.microsoft.com`, `download.windowsupdate.com` |
| Delivery Optimization | `delivery.mp.microsoft.com`, `*.do.dsp.trafficmanager.net` |
| Front-end servers | `fe2.update.microsoft.com`, `fe3.delivery.mp.microsoft.com` |
| Service Locator | `sls.update.microsoft.com`, `slscr.update.microsoft.com` |
| Certificate Trust List | `ctldl.windowsupdate.com` |
| Windows Store updates | `store.microsoft.com`, `displaycatalog.mp.microsoft.com` |
| Office / M365 updates | `officeclient.microsoft.com` |
| Telemetry / Diagnostics | `v10.events.data.microsoft.com`, `watson.telemetry.microsoft.com` |
| Update redirects | `go.microsoft.com`, `mp.microsoft.com` |

---

## Prerequisites

- BIND9 (`named`) installed and running
- Root or `sudo` access on the DNS server
- BIND9 version **9.8+** (RPZ support)

---

## Installation

### Ubuntu / Debian

**1. Install BIND9**

```bash
sudo apt update && sudo apt install bind9 bind9utils -y
```

**2. Deploy the zone file**

```bash
sudo cp db.rpz.windowsupdate /etc/bind/db.rpz.windowsupdate
sudo chown bind:bind /etc/bind/db.rpz.windowsupdate
sudo chmod 644 /etc/bind/db.rpz.windowsupdate
```

**3. Enable Response Policy Zones**

Edit `/etc/bind/named.conf.options`:

```dns
options {
    // ... existing configuration ...

    response-policy {
        zone "windowsupdate-sinkhole";
    };
};
```

**4. Define the local zone**

Edit `/etc/bind/named.conf.local`:

```dns
zone "windowsupdate-sinkhole" {
    type master;
    file "/etc/bind/db.rpz.windowsupdate";
    allow-query { none; };
};
```

**5. Validate configuration**

Always check syntax before reloading to avoid DNS outages:

```bash
# Check global configuration
sudo named-checkconf

# Check the specific RPZ zone file
sudo named-checkzone windowsupdate-sinkhole /etc/bind/db.rpz.windowsupdate
```

**6. Reload BIND9**

```bash
sudo systemctl reload bind9
```

---

### Fedora / RHEL / CentOS

**1. Install BIND9**

```bash
sudo dnf install bind bind-utils -y
```

**2. Deploy the zone file**

On Fedora/RHEL the named configuration lives under `/var/named/` and `/etc/named.conf`:

```bash
sudo cp db.rpz.windowsupdate /var/named/db.rpz.windowsupdate
sudo chown named:named /var/named/db.rpz.windowsupdate
sudo chmod 640 /var/named/db.rpz.windowsupdate
```

**3. Enable Response Policy Zones**

Edit `/etc/named.conf` and add the `response-policy` directive inside the `options` block:

```dns
options {
    // ... existing configuration ...

    response-policy {
        zone "windowsupdate-sinkhole";
    };
};
```

**4. Define the local zone**

Add the zone definition to `/etc/named.conf` (or a file included by it):

```dns
zone "windowsupdate-sinkhole" {
    type master;
    file "/var/named/db.rpz.windowsupdate";
    allow-query { none; };
};
```

**5. Validate configuration**

```bash
# Check global configuration
sudo named-checkconf

# Check the specific RPZ zone file
sudo named-checkzone windowsupdate-sinkhole /var/named/db.rpz.windowsupdate
```

**6. Reload named**

```bash
sudo systemctl reload named
```

---

## Post-Installation Testing

From a client machine using your BIND9 server for DNS resolution, verify the sinkhole is active:

```bash
dig update.microsoft.com @<your-dns-server-ip>
```

A successful sinkhole returns:

```
;; ANSWER SECTION:
update.microsoft.com.   3600  IN  A  0.0.0.0
```

Test a wildcard entry as well:

```bash
dig fe3.delivery.mp.microsoft.com @<your-dns-server-ip>
```

Both should resolve to `0.0.0.0`.

---

## Architectural Limitations

DNS sinkholes are an effective network-layer control but are **not sufficient alone** on modern Windows 10/11 systems, which include multiple fallback mechanisms:

| Threat | Mitigation |
|---|---|
| Hardcoded update IPs (bypass DNS) | Firewall: block outbound TCP/UDP 80 & 443 to **ASN AS8075** (Microsoft) |
| DNS-over-HTTPS (DoH) bypass | Firewall: block `8.8.8.8:443`, `1.1.1.1:443`, and other DoH resolvers |
| Windows Update Medic Service (`WaaSMedicSvc`) auto-repair | Group Policy (`gpedit.msc`): disable Windows Update and Medic Service |
| Delivery Optimization peer traffic | Group Policy: set DO download mode to `Bypass (100)` |

For a fully locked-down environment, combine all four layers.

---

## Intentionally Excluded Domains

The following domains are **deliberately not blocked** to avoid breaking core Windows functionality:

| Domain | Reason |
|---|---|
| `dns.msftncsi.com`, `www.msftncsi.com` | Network Connectivity Status Indicator (NCSI) — blocking causes false "No Internet" warnings |
| `login.microsoftonline.com` | Azure AD / Entra ID authentication |
| `login.live.com` | Microsoft account sign-in |

---

## Updating the Zone File

When adding or modifying records, increment the **serial number** in the SOA record. The format used is `YYYYMMDDnn` where `nn` is a two-digit sequence for multiple changes on the same day:

```dns
2026052701   ; first change on 2026-05-27
2026052702   ; second change on the same day
```

After editing, always re-validate before reloading:

```bash
sudo named-checkzone windowsupdate-sinkhole /etc/bind/db.rpz.windowsupdate
sudo systemctl reload bind9   # or: sudo systemctl reload named
```

---

## License

MIT — use freely, modify as needed. Contributions and updated domain lists welcome via pull request.
