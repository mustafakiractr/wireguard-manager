# WireGuard Manager

MikroTik RouterOS v7+ WireGuard VPN yönetimi için modern web arayüzü.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/)
[![Node.js 20+](https://img.shields.io/badge/node-20+-green.svg)](https://nodejs.org/)

## Ekran Görüntüleri

> Dashboard — gerçek zamanlı WireGuard ve WAN trafik izleme, sürüklenebilir widget'lar

## Özellikler

- WireGuard interface & peer yönetimi (MikroTik RouterOS v7+)
- Gerçek zamanlı dashboard: anlık trafik, online peer sayısı, WebSocket
- IP Pool yönetimi ve otomatik IP ataması
- Peer grupları, şablonlar ve QR kod / config üretimi
- Telegram ve e-posta bildirimleri
- Aktivite günlüğü ve trafik geçmişi (saatlik / günlük / aylık / yıllık)
- JWT kimlik doğrulama, RBAC, rate limiting, 2FA desteği
- Yedekleme & geri yükleme
- Karanlık / açık mod, sürüklenebilir widget düzeni

## Gereksinimler

- Ubuntu 20.04+ veya Debian 11+ (sunucu)
- Python 3.9+
- Node.js 20+
- PostgreSQL 13+ (önerilen) veya SQLite (geliştirme)
- MikroTik RouterOS v7.1+ (WireGuard desteği olan)

## Hızlı Kurulum

### Production (Önerilen)

```bash
git clone https://github.com/mustafakiractr/wireguard-manager.git /opt/wireguard-manager
cd /opt/wireguard-manager
sudo bash install_production.sh
```

Kurulum sırasında sorulacaklar:
- PostgreSQL veritabanı şifresi
- Admin panel şifresi
- MikroTik bağlantı bilgileri (sonradan da girilebilir)
- Domain adı (opsiyonel — SSL için)

Kurulum tamamlanınca panel `http://sunucu-ip` adresinde erişilebilir olur.

### Development / Test

```bash
git clone https://github.com/mustafakiractr/wireguard-manager.git /opt/wireguard-manager
cd /opt/wireguard-manager
sudo bash quick-start.sh
```

İlk giriş: `http://sunucu-ip:5173`
Varsayılan kullanıcı: `admin` — şifre kurulum sırasında belirlenir.

## Yapılandırma

```bash
# Backend yapılandırması
cp backend/.env.example backend/.env
nano backend/.env   # MikroTik, veritabanı, SECRET_KEY düzenle

# Frontend yapılandırması (opsiyonel)
cp frontend/.env.example frontend/.env
```

Önemli `backend/.env` değişkenleri:

| Değişken | Açıklama |
|---|---|
| `MIKROTIK_HOST` | MikroTik IP adresi |
| `MIKROTIK_USER` | MikroTik API kullanıcısı |
| `MIKROTIK_PASSWORD` | MikroTik API şifresi |
| `DATABASE_URL` | PostgreSQL veya SQLite bağlantı dizesi |
| `SECRET_KEY` | JWT imzalama anahtarı — mutlaka değiştirin |

SECRET_KEY üretmek için:
```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

## Servis Yönetimi

```bash
bash start_all.sh          # Tüm servisleri başlat
bash restart_services.sh   # Yeniden başlat
bash status_services.sh    # Durum

# Admin şifresi sıfırlama
cd backend && source venv/bin/activate
python reset_admin_password.py

# Log takibi
tail -f backend/logs/backend.log
journalctl -u wg-backend -f   # systemd
```

## Mimari

```
wireguard-manager/
├── backend/          # FastAPI + SQLAlchemy + WebSocket
│   ├── app/
│   │   ├── api/      # REST endpoint'leri
│   │   ├── models/   # Veritabanı modelleri
│   │   └── security/ # JWT, 2FA, rate limiting
│   └── .env.example
├── frontend/         # React 18 + Vite + Tailwind CSS
│   └── src/
│       ├── pages/
│       ├── components/
│       └── services/
├── nginx/            # Nginx yapılandırması
├── systemd/          # Systemd servis dosyaları
├── install_production.sh
└── quick-start.sh
```

**Backend:** FastAPI · SQLAlchemy · PostgreSQL/SQLite · JWT · WebSocket
**Frontend:** React 18 · Vite · Tailwind CSS · Zustand · Chart.js
**Altyapı:** Systemd · Nginx · Let's Encrypt

## Production Deployment

```bash
# Tam otomatik deployment
sudo bash deploy.sh

# Manuel systemd
sudo systemctl enable wg-backend wg-frontend
sudo systemctl start wg-backend wg-frontend

# Nginx + SSL (domain varsa)
sudo apt install nginx certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

## Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun: `git checkout -b feature/my-feature`
3. Değişikliklerinizi commit edin: `git commit -m 'feat: Add my feature'`
4. Branch'i push edin: `git push origin feature/my-feature`
5. Pull Request açın

## Lisans

[MIT License](LICENSE)
