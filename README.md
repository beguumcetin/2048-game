# 2048 Oyunu

Bu proje, OpenClaw ve Telegram botu denemesi olarak basit bir oyunla başladı. Tarayıcıda çalışan bu 2048 oyununun kodu, Ubuntu sunucusundaki bota Telegram'dan mesaj atılarak yazdırıldı.

**Oyna:** https://beguumcetin.github.io/2048-game/

Bilgisayarda ok tuşlarıyla, telefonda kaydırarak oynanır. Tek HTML dosyasıdır, kurulum gerekmez.

## Nasıl yapıldı?

VBA3107 Linux Temelleri dersi kapsamında hazırlandı.

```
Telegram mesajı → OpenClaw (Ubuntu) → Gemini modeli → index.html → Cloudflare Tunnel / GitHub Pages
```

### 1. Ubuntu sunucusu

VirtualBox üzerinde bir Ubuntu sanal makinesi kuruldu ve terminalden SSH ile bağlanıldı.

### 2. OpenClaw kurulumu

Sunucuya OpenClaw kuruldu ve yapay zekâ modeli olarak Gemini bağlandı. OpenClaw, arka planda çalışan bir systemd kullanıcı servisi olarak ayarlandı:

```bash
systemctl --user status openclaw-gateway
```

### 3. Telegram botu

Telegram'da BotFather ile yeni bir bot oluşturuldu ve bot OpenClaw'a bağlandı. Botun yalnızca izin verilen hesaba cevap vermesi için eşleştirme kodu onaylandı.

### 4. Oyunun Telegram'dan yazdırılması

Bundan sonra oyunun kodu için sunucuda elle dosya düzenlenmedi, istekler Telegram'dan yazıldı:

- Bottan 2048 oyunu istendi; bot kodu yazıp sunucuya `index.html` olarak kaydetti.
- İlk sürümde yukarı ve aşağı tuşları ters çalışıyordu. Hata Telegram'dan bota yazıldı, bot kodu kendisi düzeltti.

### 5. Yayınlama

Oyun önce sunucuda yerel olarak açıldı, sonra Cloudflare Tunnel ile internete verildi:

```bash
python3 -m http.server 8090 --bind 127.0.0.1 --directory ~/2048
~/cloudflared tunnel --url http://127.0.0.1:8090
```

Tünel adresi geçici olduğu için oyun ayrıca GitHub Pages'te yayınlandı.

## Kullanılanlar

Ubuntu, VirtualBox, SSH, OpenClaw, Gemini, Telegram Bot, Cloudflare Tunnel, GitHub Pages, HTML/CSS/JavaScript
