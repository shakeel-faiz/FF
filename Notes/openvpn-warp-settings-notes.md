# OpenVPN aur Cloudflare WARP Settings Notes (Before vs Current)

Yeh document aapki company ke OpenVPN (`gw.dynabic.com`) ko **StormFiber** aur **Jazz Mobile Hotspot + Cloudflare WARP** par chalane ke liye **Before (Purani)** aur **Current (Nayi/Working)** settings ka mukammal comparison aur guide hai.

---

## 1. OpenVPN App Settings Comparison (Global Settings)

Yeh settings poori **OpenVPN Connect** app par laagu hoti hain (har profile ke liye aik hi rehti hain):

| Setting Name | Before (Purani Setting) | Current (Nayi Working Setting) | Tabdeeli ki Wajah |
| :--- | :--- | :--- | :--- |
| **VPN Protocol** | `ADAPTIVE` | `ADAPTIVE` | Koi tabdeeli nahi ki gayi |
| **Connection Timeout** | `1 MIN` | `1 MIN` | Koi tabdeeli nahi ki gayi |
| **Seamless Tunnel** | `Unchecked (OFF)` | `Unchecked (OFF)` | Koi tabdeeli nahi ki gayi |
| **Security Level** | `Legacy` | `Legacy` | Company ke encryption (`AES-128-CBC` / `GCM`) ke liye zaroori hai |
| **Enforce TLS 1.3** | `Unchecked (OFF)` | `Unchecked (OFF)` | Koi tabdeeli nahi ki gayi |
| **Enable DCO** | `Unchecked (OFF)` | `Unchecked (OFF)` | Koi tabdeeli nahi ki gayi |
| **Block IPv6** | `No` | **`Yes`** | Jazz aur WARP ka IPv6 leak rokne ke liye taake sirf IPv4 (`udp4`) chale |
| **DNS Fallback** | `Checked (ON)` | **`Unchecked (OFF)`** | Google DNS (`8.8.8.8`) ko band karne ke liye taake company ka internal DNS kaam kare |
| **Allow using local DNS resolvers** | `Unchecked (OFF)` | `Unchecked (OFF)` | Koi tabdeeli nahi ki gayi |

---

## 2. `.ovpn` Configuration File Comparison (Profile-wise)

Yeh settings sirf aapki `.ovpn` profile file ke andar hoti hain:

### A. Before (Original File — StormFiber ke liye)
```text
dev tun
persist-tun
persist-key
data-ciphers AES-128-GCM:AES-128-CBC
data-ciphers-fallback AES-128-CBC
auth SHA256
tls-client
client
resolv-retry infinite
remote gw.dynabic.com 1194 udp4
nobind
auth-user-pass
remote-cert-tls server
explicit-exit-notify
```
*(Note: Iske neeche `<ca>` certificate aur `<tls-auth>` static key maujood rehti hai)*

### B. Current (Updated File — Jazz Hotspot + Cloudflare WARP ke liye)
```text
dev tun
persist-tun
persist-key
data-ciphers AES-128-GCM:AES-128-CBC
data-ciphers-fallback AES-128-CBC
auth SHA256
tls-client
client
resolv-retry infinite
remote gw.dynabic.com 1194 udp4
nobind
auth-user-pass
remote-cert-tls server
explicit-exit-notify
tun-mtu 1200
mssfix 1160
```
* **Nayi Add ki gayi Lines:**
  * `tun-mtu 1200`: Double tunnel (WARP + OpenVPN) ki wajah se data packets ka size chota rakhta hai.
  * `mssfix 1160`: TCP/HTTPS web pages ko hang ya load hone se rukne se bachata hai.

---

## 3. Network Switch Karne ka Tariqa (Quick Checklist)

### Jab Jazz Mobile Hotspot par hon:
1. Mobile par normal Hotspot on karein (mobile par WARP install karne ki zaroorat nahi).
2. Laptop par **Cloudflare WARP (1.1.1.1)** ko **Connect (ON)** karein.
3. OpenVPN Connect mein **Updated Profile (Current `.ovpn`)** ko **Connect** karein.
4. Browser mein site na khule to **Incognito Window (`Ctrl + Shift + N`)** istemal karein.

### Jab Wapas StormFiber par aayein:
1. Laptop par **Cloudflare WARP** ko **Disconnect (OFF)** kar dein.
2. OpenVPN ki Global Settings (`Block IPv6: Yes` aur `DNS Fallback: OFF`) ko **bilkul mat chherein** — yeh StormFiber par bhi behtar kaam karti hain.
3. OpenVPN mein apni **Original Profile (Before `.ovpn`)** ya Current Profile ko connect kar ke kaam karein.
