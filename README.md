# kiri-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`kiri-bin`** dan **`kiri-ui-bin`** (repack dari paket `.deb` Linux `x64` resmi [libracoder/kiri](https://github.com/libracoder/kiri) / [runkiri.com](https://runkiri.com)).

- **`kiri-bin`**: engine container Kiri (`kiri`, `kiri-init`, `kiri-forge`/`kfg`), `kiri.service` (systemd), konfigurasi `sysusers.d`, polkit, NetworkManager, serta `docker` CLI + Compose + buildx bawaan (ditautkan hanya jika `/usr/bin/docker` belum dipakai paket lain).
- **`kiri-ui-bin`**: antarmuka desktop Kiri (`/usr/lib/kiri/kiri-window`), launcher `kiri.desktop`, dan ikon `hicolor` (GTK 3 + WebKitGTK 4.1).

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish kiri-repo -> Run workflow**):

1. cek rilis stable terbaru upstream lewat GitHub API (`libracoder/kiri`);
2. kalau versi atau SHA-256 `.deb` berubah (atau asset/DB belum terbit), perbarui `pkgver`, `pkgrel`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build split package (`kiri-bin` & `kiri-ui-bin`) di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[kiri-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/kiri-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

Untuk memasang engine + antarmuka desktop sekaligus:

```bash
sudo pacman -Syu kiri-bin kiri-ui-bin
```

Atau hanya engine headless + CLI:

```bash
sudo pacman -Syu kiri-bin
```

### 3. Setup & Jalankan

```bash
sudo kiri host-access $USER
kiri ui
```

Atau buka lewat menu aplikasi (**Kiri**).

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
