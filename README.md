# Ngrok Tutorial: Expose Local Services to Public Internet

## Apa Itu Ngrok?

Ngrok adalah alat untuk membuat **terowongan aman** ke `localhost` sehingga layanan lokal (misalnya server web, API, panel admin) bisa diakses melalui internet tanpa perlu mengubah pengaturan router atau membuka port firewall.

### Fitur Utama
- Expose service lokal ke public internet
- Secure tunnel (HTTPS auto)
- No port forwarding router
- Dashboard monitoring traffic
- Support multiple tunnel types (HTTP, TCP, TLS)

## Instalasi

### Linux (Debian/Ubuntu)
```bash
sudo apt update
sudo apt install ngrok
```

### Mac/Linux Manual Install
```bash
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update
sudo apt install ngrok
```

### Windows (PowerShell)
```powershell
scoop install ngrok
```

## Autentikasi

Anda harus login dan mendapatkan **auth token** dari dashboard ngrok:

1. Daftar di [ngrok.com](https://dashboard.ngrok.com)
2. Login ke dashboard, klik "Your Authtoken"
3. Salin token tersebut dan konfigurasi:

```bash
ngrok config add-authtoken <TOKEN_ANDA>
```

## Penggunaan Dasar

### Langkah 1: Jalankan service lokal
Misalnya Anda punya server web di port 8080:
```bash
# Contoh: Python HTTP server
python3 -m http.server 8080
```

### Langkah 2: Mulai ngrok
Buka terminal baru dan jalankan:
```bash
ngrok http 8080
```

### Langkah 3: Akses melalui browser
Output akan menunjukkan URL publik seperti:
- `https://abc123.ngrok.io`

Buka URL tersebut di browser, dan service lokal Anda sudah bisa diakses publik!

## Opsi Lanjutan

### 1. Basic Authentication
Jika service Anda sensitif, tambahkan username:password:
```bash
ngrok http -auth="user:password" 8080
```

### 2. Subdomain Sendiri (Paid Plan)
```bash
ngrok http -subdomain=namakhusus 8080
```

### 3. Port TCP (non-HTTP)
Untuk layanan lain seperti SSH, database:
```bash
ngrok tcp 22        # exposes SSH ke public
ngrok tcp 5432      # exposes PostgreSQL
```

### 4. TLS Tunnel
Untuk layanan yang butuh HTTPS:
```bash
ngrok tls 443
```

## Konfigurasi Tetap (`.ngrok2/ngrok.yml`)

Buat file `~/.ngrok2/ngrok.yml`:
```yaml
authtoken: <TOKEN_ANDA>

tunnels:
  web:
    proto: http
    addr: 8080
  ssh:
    proto: tcp
    addr: 22
```

Jalankan dengan konfigurasi:
```bash
ngrok start web ssh
```

## Systemd Service (Production)

Buat file service untuk menjalankan ngrok otomatis:

```bash
sudo tee /etc/systemd/system/ngrok.service <<'EOF'
[Unit]
Description=Ngrok tunnel
After=network.target

[Service]
User=root
ExecStart=/usr/local/bin/ngrok http 8080
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF
```

Aktifkan service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ngrok.service
```

## Daemon Mode & Background

### Running in Background
```bash
ngrok http 8080 &
```

### Check Status
```bash
curl http://127.0.0.1:4040/api/tunnels
```

Dashboard monitoring tersedia di `http://127.0.0.1:4040`.

## Pengingat Keamanan

🔒 **Langkah Penting untuk Keamanan Service Anda:**

1. **Hapus token autentikasi** setelah selesai:
   ```bash
   ngrok config add-authtoken --reset-no-prompt
   ```

2. **Gunakan Basic Auth** untuk layanan sensitif:
   ```bash
   ngrok http -auth="admin:rahasia" 8080
   ```

3. **Batasi waktu tunnel** — tunnel gratis ngrok berakhir setiap 2 jam

4. **Gunakan firewall** di server lokal untuk membatasi akses

## Troubleshooting

| Masalah | Solusi |
|---------|--------|
| `Error: address already in use` | Tunnel sudah berjalan, jalankan `ngrok kill` |
| `Connection refused` | Service lokal tidak berjalan, pastikan port benar |
| `Tunnel URL not loading` | Cek firewall, pastikan tidak ada proxy blokir |

## Daftar Pustaka

- [Official Ngrok Documentation](https://ngrok.com/docs)
- [Ngrok Dashboard](https://dashboard.ngrok.com)