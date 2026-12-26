<p align="center">
  <img src="server/web/icons/logo.svg" width="96" alt="Server-VPN logosu">
</p>

<h1 align="center">Self-Hosted WireGuard VPN ve İzleme Paneli</h1>

<p align="center">
  Oracle Cloud Always Free üzerinde kendi WireGuard VPN'ini kurmak için adım adım bir rehber;<br>
  durumunu takip etmek için küçük bir panel ve bir Chrome eklentisiyle birlikte.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WireGuard-UDP%20443-0F5E66" alt="UDP 443 üzerinde WireGuard">
  <img src="https://img.shields.io/badge/Docker-Compose-0F5E66" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Oracle%20Cloud-Always%20Free-555" alt="Oracle Cloud Always Free">
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-555" alt="Chrome eklentisi, Manifest V3">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/yavuzmeteafsar/self-hosted-wireguard-dashboard?color=555" alt="MIT lisansı"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/cover-dark.png">
    <img src="docs/cover-light.png" width="100%" alt="Web paneli ve Chrome eklentisinin popup'ı">
  </picture>
</p>

<p align="center"><a href="README.md">🇬🇧 English</a></p>

## Neler kuracaksın

- Laptop, telefon ve tabletin için kişisel bir **WireGuard VPN**. Varsayılan WireGuard portunu engelleyen kampüs ve şirket ağlarından bile bağlanabilirsin.
- Sunucunun durumunu, hangi cihazların çevrimiçi olduğunu ve Oracle'ın ücretsiz giden trafik kotasının ne kadarını kullandığını gösteren bir **izleme paneli**.
- Aynı bilgileri araç çubuğundaki bir popup'ta gösteren bir **Chrome eklentisi**.

Hepsi tek bir ARM VM üzerinde Docker ile çalışır ve Oracle'ın Always Free limitleri içinde kalır.

Bu sırada bulut güvenlik duvarı kurallarını, alan adı satın almadan otomatik HTTPS'i, bir reverse proxy'yi ve Docker socket'ine erişmeden WireGuard'ın durumunu okuyan container'ları kurmuş olacaksın.

## Bölümler

- [Özellikler](#özellikler)
- [Ekran görüntüleri](#ekran-görüntüleri)
- [Mimari](#mimari)
- [Ön koşullar](#ön-koşullar)
- [Kurulum](#kurulum)
  1. [Oracle Cloud VM](#1-oracle-cloud-vm)
  2. [Güvenlik duvarı](#2-güvenlik-duvarı)
  3. [wg-easy](#3-wg-easy)
  4. [Panel, izleme API'si ve Caddy](#4-panel-izleme-apisi-ve-caddy)
  5. [Cihazları bağlama](#5-cihazları-bağlama)
  6. [Chrome eklentisi](#6-chrome-eklentisi)
  7. [Oracle Cloud maliyet kartı (isteğe bağlı)](#7-oracle-cloud-maliyet-kartı-isteğe-bağlı)
- [Güncelleme ve bakım](#güncelleme-ve-bakım)
- [Sorun giderme](#sorun-giderme)
- [API](#api)
- [Tasarım kararları](#tasarım-kararları)
- [Bilinen sınırlamalar](#bilinen-sınırlamalar)
- [Klasör yapısı](#klasör-yapısı)
- [Lisans](#lisans)

## Özellikler

- **WireGuard VPN**: [wg-easy](https://github.com/wg-easy/wg-easy) ile yönetiliyor ve **UDP 443**'ten dinliyor. Böylece varsayılan 51820 portunu engelleyen kurumsal ağların çoğundan geçebiliyor.
- **Otomatik HTTPS**: Caddy ve Let's Encrypt ile, ücretsiz bir [nip.io](https://nip.io) hostname'i kullanılarak (alan adı satın almaya gerek yok).
- **wg-easy yönetim paneli yalnızca HTTPS arkasında**: portu internete açık değil.
- **İzleme API'si** (`GET /api/status`, Bearer token) şunları raporluyor:
  - cihaz başına son el sıkışma zamanı, çevrimiçi durumu ve RX/TX byte'ları (`wg show wg0 dump`)
  - CPU, RAM, disk ve uptime (`psutil`)
  - Oracle'ın 10 TB Always Free limitine göre tahmini aylık giden trafik
  - isteğe bağlı olarak bu ayın Oracle Cloud maliyeti ([7. adım](#7-oracle-cloud-maliyet-kartı-isteğe-bağlı))
- **Web paneli**: PWA olarak kurulabilir, açık ve koyu temayı sistem ayarına göre seçer.
- **Chrome eklentisi**: aynı API'yi kullanır ve yalnızca girdiğin panel adresine erişim ister.
- **Cihaz isimleri ve sırası** tek bir `devices.json` dosyasından gelir.
- **En az yetki ilkesiyle tasarlanmış container'lar**: API'nin Docker socket'ine erişimi yok.

## Ekran görüntüleri

**Web paneli**, açık ve koyu tema:

<p align="center">
  <img src="docs/screenshots/web-light.png" width="49%" alt="Açık temada web paneli">
  <img src="docs/screenshots/web-dark.png" width="49%" alt="Koyu temada web paneli">
</p>

**Chrome eklentisi**, açık ve koyu tema:

<p align="center">
  <img src="docs/screenshots/popup-light.png" width="40%" alt="Açık temada eklenti popup'ı">
  <img src="docs/screenshots/popup-dark.png" width="40%" alt="Koyu temada eklenti popup'ı">
</p>

Ekran görüntülerinde örnek veriler kullanıldı.

## Mimari

```mermaid
flowchart LR
    subgraph İstemciler
        D[Laptop / Telefon / Tablet<br/>WireGuard uygulaması]
        B[Tarayıcı / Chrome eklentisi]
    end

    subgraph VM["Oracle Cloud VM (Ubuntu 24.04, VM.Standard.A1.Flex)"]
        direction LR
        C[Caddy<br/>:80 / :443 TCP]
        subgraph NS["ortak ağ namespace'i"]
            W[wg-easy<br/>wg0, UDP 443<br/>yönetim paneli :51821]
            A[wg-dashboard<br/>Flask + gunicorn :8080]
        end
    end

    D -- "UDP 443 (WireGuard)" --> W
    W -- NAT --> I((İnternet))
    B -- "HTTPS 443" --> C
    C -- "vpn.example.com" --> A
    C -- "admin.vpn.example.com" --> W
```

| Container | Image | Görev |
|---|---|---|
| `wg-easy` | `ghcr.io/wg-easy/wg-easy` | WireGuard sunucusu ve peer/QR yönetim arayüzü |
| `wg-dashboard` | `server/api`'den build edilir | İzleme API'si ve statik web paneli |
| `wg-dashboard-caddy` | `caddy:2-alpine` | TLS sonlandırma ve reverse proxy |

`wg-dashboard`, `network_mode: "container:wg-easy"` ile WireGuard container'ının ağ namespace'ini paylaşır. Bu sayede `/var/run/docker.sock` mount etmeden doğrudan `wg show wg0 dump` çalıştırabilir, Caddy de ona `wg-easy:8080` adresinden ulaşır.

## Ön koşullar

- Bir **Oracle Cloud hesabı**. Kayıt sırasında kimlik doğrulaması için bir ödeme kartı istenir.
- Bir **SSH istemcisi** ve Linux terminalinde temel rahatlık.
- Bağlamak istediğin her cihazda **WireGuard uygulaması** (macOS, Windows, Linux, iOS, Android).
- **Google Chrome**, yalnızca eklentiyi kullanacaksan.

> [!TIP]
> Oracle, boşta gördüğü Always Free compute instance'larını geri alabilir. Hesabı **Pay As You Go**'ya yükseltmek bu riski ortadan kaldırır ve Always Free limitleri içindeki kaynaklar yine ücretsiz kalır. Yükseltirsen OCI Console'da küçük bir bütçe uyarısı (örneğin 1 €) kur, böylece bir ücret çıkarsa hemen haberin olur. Panelin [maliyet kartı](#7-oracle-cloud-maliyet-kartı-isteğe-bağlı) da aynı rakamı gösterir.

## Kurulum

### 1. Oracle Cloud VM

1. Bir instance oluştur:
   - Shape: `VM.Standard.A1.Flex` (Ampere ARM), burada 2 OCPU / 12 GB RAM kullanıldı
   - Image: Ubuntu 24.04
   - Oluşturulan SSH anahtar çiftini indir
2. Instance'ın public IPv4 adresi olduğundan emin ol.
3. Bağlan: `ssh -i <private-key> ubuntu@<PUBLIC_IP>`
4. Docker Engine ve Compose eklentisini [resmi rehbere](https://docs.docker.com/engine/install/ubuntu/) göre kur, kullanıcını `docker` grubuna ekle.

### 2. Güvenlik duvarı

OCI'de trafik iki katmanda filtrelenir.

**OCI (bulut katmanı)**

| Yer | Yön | Protokol / Port | Kaynak | Amaç |
|---|---|---|---|---|
| Default Security List (subnet) | Ingress | TCP 22 | 0.0.0.0/0 | SSH (OCI varsayılanı) |
| Default Security List (subnet) | Ingress | ICMP 3, 4 | 0.0.0.0/0 | Path MTU keşfi (OCI varsayılanı) |
| Network Security Group (VM) | Ingress | **UDP 443** | 0.0.0.0/0 | WireGuard |
| Network Security Group (VM) | Ingress | **TCP 80** | 0.0.0.0/0 | Let's Encrypt HTTP doğrulaması, HTTP→HTTPS yönlendirmesi |
| Network Security Group (VM) | Ingress | **TCP 443** | 0.0.0.0/0 | Caddy üzerinden panel ve yönetim arayüzü |
| Network Security Group (VM) | Egress | Tümü | 0.0.0.0/0 | Giden trafik |

Sadece üç NSG ingress kuralı elle eklendi, diğerleri OCI varsayılanı.

**VM (sunucu katmanı)**

Elle eklenmiş bir kural yok, `ufw` kurulu değil. Oracle'ın Ubuntu imajı, `iptables` `INPUT` zincirinde SSH'a izin verip geri kalan her şeyi reddeden kurallarla gelir. Docker'ın yayınladığı portlar yine de çalışır, çünkü Docker bunları `nat` tablosunda DNAT'lar ve paketler `INPUT` değil `FORWARD` zincirinden (`DOCKER` / `DOCKER-USER`) geçer.

> [!NOTE]
> Docker dışında, doğrudan sunucuda bir servis çalıştırırsan onun portunu `iptables`'ta da açman gerekir.

### 3. wg-easy

Yönetim şifresi için bir bcrypt hash'i [wg-easy dokümantasyonunda](https://github.com/wg-easy/wg-easy) anlatıldığı gibi üret, sonra:

```bash
mkdir -p ~/wg-dashboard
cp server/wg-easy.env.example ~/wg-dashboard/wg-easy.env
nano ~/wg-dashboard/wg-easy.env
```

`WG_HOST`'u VM'in public IP'si, `PASSWORD_HASH`'i ürettiğin hash olarak ayarla. Ardından container'ı başlat:

```bash
docker run -d \
  --name=wg-easy \
  --env-file ~/wg-dashboard/wg-easy.env \
  -v ~/.wg-easy:/etc/wireguard \
  -p 443:443/udp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --restart unless-stopped \
  ghcr.io/wg-easy/wg-easy
```

Yalnızca UDP 443 yayınlanır. Yönetim arayüzü (51821 portu) bilerek **açılmaz**, bir sonraki adımda Caddy üzerinden erişilir.

> [!WARNING]
> Bu kurulum wg-easy'nin `WG_HOST` / `WG_PORT` / `PASSWORD_HASH` ortam değişkenlerini kullanır. wg-easy'nin yeni ana sürümleri bunları farklı şekilde yapılandırabilir; güncellemeden önce sürüm notlarına bak.

### 4. Panel, izleme API'si ve Caddy

`server/` klasörünü VM'de `~/wg-dashboard` içine kopyala, sonra:

```bash
cd ~/wg-dashboard
cp .env.example .env
cp devices.example.json devices.json
cp Caddyfile.example Caddyfile
```

- `.env`: `DASHBOARD_TOKEN`'ı ayarla, örneğin `openssl rand -hex 24` ile.
- `devices.json`: her cihazın WireGuard adresini (wg-easy'de göründüğü gibi) okunabilir bir isimle eşle. Panel cihazları bu dosyadaki sırayla listeler.
- `Caddyfile`: `vpn.example.com` yerine kendi hostname'ini yaz. Alan adın yoksa nip.io kullan: `203.0.113.10` IP'si `203-0-113-10.nip.io` ve `admin.203-0-113-10.nip.io` olur.

Stack'i başlat ve Caddy'nin wg-easy'yi isimle bulabilmesi için onu Compose ağına bağla:

```bash
docker compose up -d --build
docker network connect wg-dashboard_default wg-easy
```

Kontrol et:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://<hostname>
curl -s -H "Authorization: Bearer <DASHBOARD_TOKEN>" https://<hostname>/api/status
```

İlki `308` (HTTPS'e yönlendirme), ikincisi JSON döndürmeli.

### 5. Cihazları bağlama

Yönetim arayüzünü `https://admin.<hostname>` adresinden aç, her cihaz için bir peer oluştur ve resmi WireGuard uygulamasına aktar (masaüstünde config dosyası, iOS / Android'de QR kod).

### 6. Chrome eklentisi

1. `chrome://extensions` sayfasını aç, **Geliştirici modu**'nu etkinleştir.
2. **Paketlenmemiş öğe yükle**'ye tıkla ve `extension/` klasörünü seç.
3. Popup'ı aç, dişli simgesine tıkla ve şunları gir:
   - **Dashboard URL**: `https://<hostname>`
   - **Token**: `DASHBOARD_TOKEN` değerin
4. İzin isteğini onayla. Eklenti tüm sitelere değil, yalnızca girdiğin adrese erişim ister (`optional_host_permissions`).

URL ve token `chrome.storage.local` içinde saklanır.

### 7. Oracle Cloud maliyet kartı (isteğe bağlı)

Panel, bu ayın Oracle Cloud maliyetini OCI Usage API ile gösterebilir. Kimlik doğrulama Instance Principals ile yapılır, sunucuda API anahtarı saklanmaz. Varsayılan olarak kapalıdır.

1. VM'de instance OCID'ni al: `curl -s -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/instance/id`
2. OCI Console → Identity & Security → Domains → Default → Dynamic groups: `instance.id = '<instance-ocid>'` kuralıyla `wg-dashboard-dg` grubunu oluştur
3. Root compartment'ta şu policy'yi oluştur: `Allow dynamic-group wg-dashboard-dg to read usage-report in tenancy`
4. `server/.env` içinde `COST_ENABLED=true` yap ve yeniden build et: `docker compose up -d --build wg-dashboard`

Ayın maliyeti sıfırken kartta **No charges**, değilse **Charges detected** rozeti görünür. Maliyet verisi 6 saat önbellekte tutulur, Oracle'ın fatura verisi de 24 saate kadar gecikebilir.

## Güncelleme ve bakım

**Panel (web dosyaları).** `server/web` container'a salt okunur olarak bağlı olduğu için yeni dosyaları kopyalamak yeterli, yeniden başlatma gerekmez:

```bash
scp -i <private-key> -r server/web/* ubuntu@<PUBLIC_IP>:~/wg-dashboard/web/
```

Tarayıcı eski ikonları göstermeye devam ederse sayfayı zorla yenile (Cmd+Shift+R / Ctrl+Shift+R).

**API.** `server/api` içinde değişiklik yaptıktan sonra container'ı yeniden build et: `docker compose up -d --build wg-dashboard`.

**Chrome eklentisi.** Değişiklikleri çektikten sonra `chrome://extensions` sayfasında eklentinin kartındaki yenile düğmesine bas.

**Sunucu.** `unattended-upgrades` güvenlik yamalarını kendiliğinden kurar. Düzenli olarak `sudo apt update && sudo apt upgrade -y` çalıştır, kernel güncellemelerinden sonra reboot et. Tüm container'lar `restart: unless-stopped` ile kendiliğinden geri gelir.

**wg-easy.** Docker image'ları `apt` kapsamında değil; wg-easy'yi bilinçli şekilde, önce sürüm notlarını okuyarak güncelle.

## Sorun giderme

<details>
<summary><b>wg-easy'yi güncelledikten ya da yeniden oluşturduktan sonra panel 502 veriyor</b></summary>

`docker network connect` var olan wg-easy container'ını Compose ağına bağlar. Yeni bir container (örneğin güncelleme sırasında `docker rm` ve `docker run` sonrası) bu ağa bağlı gelmez, bu yüzden Caddy ona ulaşamaz. Komutu tekrar çalıştır:

```bash
docker network connect wg-dashboard_default wg-easy
```

</details>

<details>
<summary><b>HTTPS sertifikası bir türlü alınamıyor</b></summary>

Let's Encrypt hostname'i düz HTTP üzerinden doğrular, bu yüzden Network Security Group'ta TCP 443'ün yanında **TCP 80** de açık olmalı. Hatanın tam metni Caddy'nin logunda görünür:

```bash
docker logs wg-dashboard-caddy
```

</details>

<details>
<summary><b>Tüm cihazlar çevrimdışı görünüyor ya da panelde <code>wg show</code> hatası var</b></summary>

API, WireGuard'ın durumunu wg-easy'nin ağ namespace'i içinden okur. `docker-compose.yml` içinde `wg-dashboard`'un hâlâ `network_mode: "container:wg-easy"` ayarına ve `NET_ADMIN` yetkisine sahip olduğunu, wg-easy'nin de çalıştığını kontrol et. Bir cihaz son el sıkışması 3 dakikadan yeniyse çevrimiçi sayılır; tüneli boşta duran bir telefon kısa bir süre çevrimdışı görünebilir.

</details>

<details>
<summary><b>Sunucunun ağ sayaçları neden <code>/proc/net/dev</code> dosyasından okunmuyor?</b></summary>

Bu dosya, onu okuyan sürecin ağ namespace'ini gösterir, sunucununkini değil. Container'a bind mount edildiğinde container'ın kendi arayüzlerini gösterir. Panelin bunun yerine ortak namespace içinde `wg show` kullanmasının sebebi bu.

</details>

<details>
<summary><b>Eklenti URL'nin geçersiz olduğunu ya da iznin reddedildiğini söylüyor</b></summary>

URL `https://` ile başlamalı ve **Save**'e bastıktan sonra Chrome'un gösterdiği izin isteği onaylanmalı. Ayarları dişli simgesiyle tekrar açabilirsin.

</details>

<details>
<summary><b>VPN evde bağlanıyor ama kampüs ya da şirket ağında bağlanmıyor</b></summary>

UDP 443 port tabanlı güvenlik duvarlarının çoğundan geçer, ama derin paket incelemesi (DPI) yapan ağlar WireGuard'ı yine de tanıyıp engelleyebilir. [Bilinen sınırlamalar](#bilinen-sınırlamalar) bölümüne bak.

</details>

## API

`Authorization: Bearer <token>` başlığıyla `GET /api/status`:

```json
{
  "peers": [
    {
      "name": "Laptop",
      "allowed_ips": "10.8.0.2/32",
      "endpoint": "198.51.100.7:51234",
      "latest_handshake": 1761400000,
      "connected": true,
      "rx_bytes": 123456,
      "tx_bytes": 654321,
      "public_key": "..."
    }
  ],
  "system": {
    "cpu_percent": 3.1, "memory_percent": 6.0, "disk_percent": 11.0,
    "uptime_seconds": 2419200
  },
  "egress": { "used_bytes": 8900000000, "limit_bytes": 10995116277760, "percent": 0.08, "month": "2026-10" },
  "cost": { "amount": 0.0, "currency": "EUR", "month": "2026-10", "updated_at": 1761400000 },
  "wg_error": null,
  "egress_error": null,
  "cost_error": null,
  "generated_at": 1761400000
}
```

Bir peer'ın son el sıkışması 3 dakikadan yeniyse bağlı sayılır. [Maliyet kartı](#7-oracle-cloud-maliyet-kartı-isteğe-bağlı) açık değilse `cost` alanı `null` döner.

## Tasarım kararları

- **SOCKS5 proxy yerine WireGuard.** iOS'ta güvenilir, sistem geneli SOCKS5 desteği yok; WireGuard'ın ise her platformda resmi istemcisi var.
- **51820 yerine UDP 443.** Birçok kampüs ve şirket ağı yalnızca bilinen portlara izin veriyor.
- **API container'ında Docker socket yok.** `/var/run/docker.sock` mount etmek API'ye fiilen sunucuda root yetkisi verirdi. wg-easy'nin ağ namespace'ini paylaşmak (artı `NET_ADMIN`) `wg show` okumak için yeterli.
- **Yönetim arayüzü Caddy arkasında.** 51821 portu internetten kaldırıldı, yalnızca HTTPS üzerinden erişilebiliyor.
- **Sabit zamanlı token karşılaştırması** (`hmac.compare_digest`): zamanlama yan kanalını önlemek için.
- **Maliyet kartında Instance Principals.** VM kimliğini OCI'ye doğrudan kanıtlar, böylece sunucuda API anahtarı tutmak gerekmez.

## Bilinen sınırlamalar

- Giden trafik WireGuard `tx_bytes` toplamından tahmin ediliyor, VPN dışı trafiği saymıyor. WireGuard sayaçları container yeniden başladığında sıfırlandığı için reboot sonrası aylık değer eksik kalabiliyor.
- Derin paket incelemesi (DPI) yapan ağlar WireGuard'ı UDP 443'te bile engelleyebilir. Bir sonraki adım trafiği TLS içinde tünellemek olur (ör. wstunnel).
- SSH kuralı `0.0.0.0/0`'a açık (yalnızca anahtar tabanlı giriş). Bilinen IP'lerle sınırlamak daha sıkı olur.
- Web paneli ve eklenti popup'ı ayrı dosyalar. Görsel bir değişiklik ikisinde de yapılmalı.

## Klasör yapısı

```
extension/                 Manifest V3 Chrome eklentisi (popup)
server/
├── docker-compose.yml     wg-dashboard + Caddy
├── Caddyfile.example      reverse proxy ayarı (Caddyfile olarak kopyalanır)
├── .env.example           DASHBOARD_TOKEN, COST_ENABLED
├── devices.example.json   WireGuard IP → cihaz adı eşlemesi (sırayı da belirler)
├── wg-easy.env.example    wg-easy container'ının ortam değişkenleri
├── api/                   Flask API (app.py, Dockerfile, requirements.txt)
└── web/                   panel (index.html, PWA manifest, ikonlar)
docs/                      README görselleri
```

## Lisans

[MIT](LICENSE) © 2026 Yavuz Mete Afşar
