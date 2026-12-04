<p align="center">
  <img src="https://img.shields.io/badge/proxies-2192%20live-brightgreen?style=for-the-badge" alt="Total Proxies" />
  <img src="https://img.shields.io/badge/updated-every%204%20hours-blue?style=for-the-badge" alt="Update Frequency" />
  <img src="https://img.shields.io/badge/protocols-HTTP%20HTTPS%20SOCKS4%20SOCKS5-purple?style=for-the-badge" alt="Protocols" />
  <img src="https://img.shields.io/badge/license-MIT-orange?style=for-the-badge" alt="License" />
</p>

# 🌐 Free Proxy List — HTTP, HTTPS, SOCKS4 & SOCKS5 (Updated Every 4 Hours)

**2192 tested & working free proxies** — auto-scraped, validated, and sorted by speed — updated **6 times a day**.

Free HTTP proxy list • Free HTTPS proxy list • Free SOCKS4 proxy list • Free SOCKS5 proxy list • Working proxy list 2025 • Daily updated proxy list • Proxy list for web scraping • Proxy list for Python • Best free proxy list GitHub

---

> ### 🚀 Need **production-grade proxies** that actually work?
>
> Free proxies are great for testing — but for **real workloads**, you need proxies that don't get banned, don't drop connections, and actually stay alive.
>
> **[AuraProxies.net](https://auraproxies.net)** delivers **premium residential, ISP & mobile proxies** with:
> - ⚡ **Sub-second latency** and **99.9% uptime**
> - 🏠 **Residential & ISP IPs** from 195+ locations — never blacklisted
> - 🔒 **Dedicated bandwidth** — no sharing, no throttling
> - 🛡️ **Clean IP reputation** — passes fraud-score checks
> - 📞 **24/7 live support** from real engineers
>
> 👉 **[Get started at auraproxies.net →](https://auraproxies.net)**

---

## 📥 Download Free Proxy Lists

| Protocol | Working Proxies | Direct Download | Raw URL |
|:--------:|:---------------:|:---------------:|:-------:|
| **HTTP** | `700` | [📥 http.txt](proxies/http.txt) | `https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/http.txt` |
| **HTTPS** | `276` | [📥 https.txt](proxies/https.txt) | `https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/https.txt` |
| **SOCKS4** | `516` | [📥 socks4.txt](proxies/socks4.txt) | `https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/socks4.txt` |
| **SOCKS5** | `700` | [📥 socks5.txt](proxies/socks5.txt) | `https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/socks5.txt` |

> 🕐 **Last Checked:** `2026-12-04 20:32:21 UTC`

---

## ⚖️ Free Proxies vs. Premium Proxies — Comparison

| Feature | Free Proxy List (this repo) | [AuraProxies.net](https://auraproxies.net) |
|:--------|:---------------------------:|:------------------------------------------:|
| **Uptime** | ~30-60% (rotating pool) | **99.9% guaranteed SLA** |
| **Average Latency** | 1–8 seconds | **< 300ms** |
| **IP Reputation / Fraud Score** | ⚠️ High risk — often flagged | ✅ **Clean — passes all checks** |
| **Residential / ISP / Mobile IPs** | ❌ Datacenter only | ✅ **All types — 10M+ IPs** |
| **Dedicated Bandwidth** | ❌ Shared & throttled | ✅ **Unmetered dedicated** |
| **Geo-Targeting** | ❌ Random countries | ✅ **Country, state & city** |
| **Authentication** | ❌ Open / unreliable | ✅ **User:Pass or IP whitelist** |
| **24/7 Support** | ❌ None | ✅ **Live chat & email** |
| **Best For** | Testing & learning | **Production scraping, bots & automation** |

> 💡 **Bottom line:** Free proxies work for quick tests. For anything you depend on — **[upgrade to AuraProxies →](https://auraproxies.net)**

---

## ⚡ How to Use — Quick Start

### Download Proxy List with `curl`

```bash
# Download the free HTTP proxy list
curl -sL https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/http.txt -o http_proxies.txt

# Download all free proxy lists at once
for proto in http https socks4 socks5; do
  curl -sL "https://raw.githubusercontent.com/ShadowwwGod/free-proxy-list/main/proxies/${proto}.txt" -o "${proto}_proxies.txt"
done
```

### Use Free Proxy in Python

```python
import requests

# Load a proxy from the free proxy list
proxy = open("http_proxies.txt").readline().strip()
resp = requests.get(
    "https://httpbin.org/ip",
    proxies={"http": f"http://{proxy}", "https": f"http://{proxy}"},
    timeout=10,
)
print(resp.json())
```

### Use AuraProxies Premium Proxy in Python

```python
import requests

# Authenticated AuraProxies residential proxy — blazing fast
proxies = {
    "http":  "http://USER:PASS@gate.auraproxies.net:PORT",
    "https": "http://USER:PASS@gate.auraproxies.net:PORT",
}
resp = requests.get("https://httpbin.org/ip", proxies=proxies, timeout=10)
print(resp.json())  # Clean residential IP — never blocked
```

> 🔑 Replace `USER`, `PASS`, and `PORT` with your AuraProxies credentials — **[sign up here](https://auraproxies.net)**.

---

## 📋 Supported Proxy Protocols

| Protocol | Description | Use Case |
|:---------|:------------|:---------|
| **HTTP** | Standard web proxy for HTTP traffic | Web scraping, browsing |
| **HTTPS** | Encrypted proxy via CONNECT tunneling | Secure scraping, APIs |
| **SOCKS4** | TCP-level proxy without authentication | Lightweight tunneling |
| **SOCKS5** | TCP/UDP proxy with auth & DNS support | Full tunneling, P2P, gaming |

---

## 🔄 How It Works

This repository is **automatically updated every 4 hours** (6 times per day):

1. 🕷️ Proxies are scraped from multiple public sources
2. ✅ Each proxy is **individually tested** against a live endpoint
3. ⚡ Working proxies are **sorted by response speed**
4. 📝 Only **verified working proxies** are saved — no dead IPs

---

## 🏷️ Topics

`free-proxy-list` `proxy-list` `free-proxies` `http-proxy` `https-proxy` `socks4-proxy` `socks5-proxy` `proxy-scraper` `web-scraping` `proxy` `proxy-list-updated` `free-proxy` `working-proxy-list` `daily-proxy` `proxy-list-2025` `rotating-proxies` `anonymous-proxy`

---

## ⚠️ Disclaimer

These free proxies are aggregated from publicly available sources and are provided **for educational and testing purposes only**. They are **not** suitable for production use. The maintainers of this repository:

- Make **no guarantees** about proxy availability, speed, or security
- Are **not responsible** for how you use these proxies
- **Strongly recommend** using a trusted commercial provider like **[AuraProxies.net](https://auraproxies.net)** for any real-world application

---

<p align="center">
  <b>⭐ Star this repo</b> to stay updated &nbsp;|&nbsp;
  <b><a href="https://auraproxies.net">🚀 AuraProxies.net</a></b> — Premium Residential, ISP & Mobile Proxies
</p>
