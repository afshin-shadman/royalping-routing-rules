# RoyalPing Routing Rules

Production-ready split-tunneling routing rules for **Clash Meta (Mihomo)**, **sing-box**, **Nekoray**, and **v2rayN** — Persian & Global low-latency presets by [RoyalPing Global](https://royalping.me/en) ([رویال پینگ](https://royalping.me)).

Generate or customize your own rules anytime using the [Routing Rules Generator](https://royalping.me/tools/routing-rules).

---

## English Guide: Low-Latency Split-Tunneling

### Overview
Modern multi-purpose connections require clean traffic separation so domestic services stay fast and direct while latency-sensitive or IP-sensitive traffic routes through optimized tunnels:

- **Low-Latency Gaming (WireGuard / VLESS Reality):** Route game traffic and matchmaking servers through low-jitter, low-ping nodes using WireGuard or VLESS Reality without adding extra hop overhead to local traffic.
- **Dedicated Static IP Trading:** Pin cryptocurrency exchanges and trading platforms to a clean, dedicated static IP outbound to prevent security flags and session resets while keeping everything else separated.
- **Domestic CIDR & Private Network Bypass:** Keep private subnets, domestic `.ir` domains, and domestic IP CIDRs on `DIRECT` so local banking, national services, and CDNs work natively.

### Example Rules (`sing-box` / `Clash Meta`)

#### `sing-box` Route Snippet (`json`)
```json
{
  "route": {
    "rules": [
      {
        "ip_cidr": [
          "10.0.0.0/8",
          "172.16.0.0/12",
          "192.168.0.0/16",
          "100.64.0.0/10"
        ],
        "outbound": "direct"
      },
      {
        "domain_suffix": [".ir"],
        "rule_set": ["geoip-ir", "geosite-ir"],
        "outbound": "direct"
      },
      {
        "domain_suffix": [
          "binance.com",
          "bybit.com",
          "okx.com",
          "coinbase.com"
        ],
        "outbound": "static-ip-trading"
      },
      {
        "process_name": ["VALORANT-Win64-Shipping.exe", "cs2.exe"],
        "outbound": "low-ping-gaming"
      }
    ],
    "final": "proxy"
  }
}
```

#### `Clash Meta` (Mihomo) Rules Snippet (`yaml`)
```yaml
rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - DOMAIN-SUFFIX,ir,DIRECT
  - GEOIP,IR,DIRECT
  - DOMAIN-SUFFIX,binance.com,Static-IP-Trading
  - DOMAIN-SUFFIX,bybit.com,Static-IP-Trading
  - DOMAIN-SUFFIX,okx.com,Static-IP-Trading
  - GEOSITE,category-games,Low-Ping-Gaming
  - MATCH,Proxy
```

Need tailored presets for your client? Use the [Routing Rules Generator](https://royalping.me/tools/routing-rules) or visit [RoyalPing Global](https://royalping.me/en).

---

## راهنمای فارسی مسیریابی هوشمند

استفاده از قوانین **مسیریابی هوشمند (Split-Tunneling)** به شما کمک می‌کند ترافیک داخلی و بین‌المللی را به‌شکل دقیق و بدون افت سرعت از هم جدا کنید:

- **اتصال مستقیم سایت‌های بانکی و داخلی (`DIRECT`):** تمام دامنه‌های `.ir`، درگاه‌های بانکی، سرویس‌های داخلی و رنج آی‌پی‌های ایران به‌صورت مستقیم (`DIRECT`) باز می‌شوند تا بدون تانل و با سرعت کامل کار کنند.
- **گیمینگ با پینگ پایین (WireGuard / VLESS Reality):** ترافیک بازی‌های آنلاین از طریق نودهای کم‌پینگ و پایدار هدایت می‌شود تا جیتر و پکت‌لاس به حداقل برسد.
- **ترید با آی‌پی ثابت اختصاصی:** پلتفرم‌ها و صرافی‌های معاملاتی روی تانل دارای آی‌پی ثابت اختصاصی قرار می‌گیرند تا امنیت حساب و پایداری نشست حفظ شود.

برای دریافت و ساخت سریع قوانین متناسب با نرم‌افزارهای **Clash Meta**، **sing-box**، **Nekoray** و **v2rayN** از ابزار [Routing Rules Generator](https://royalping.me/tools/routing-rules) یا وب‌سایت [رویال پینگ](https://royalping.me) (و نسخه بین‌المللی [RoyalPing Global](https://royalping.me/en)) استفاده کنید.
