# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari .deb resmi upstream (libracoder/kiri). Tidak memakai debtap dan tidak build dari source.

pkgbase=kiri-bin
pkgname=('kiri-bin' 'kiri-ui-bin')
pkgver=0.3.4
pkgrel=1
arch=('x86_64')
url='https://runkiri.com'
license=('Apache-2.0')
options=('!strip' '!debug')
_deb_main="kiri_${pkgver}_amd64.deb"
_deb_ui="kiri-ui_${pkgver}_amd64.deb"
noextract=("${_deb_main}" "${_deb_ui}")
source=(
  "${_deb_main}::https://github.com/libracoder/kiri/releases/download/v0.3.4/kiri_0.3.4_amd64.deb"
  "${_deb_ui}::https://github.com/libracoder/kiri/releases/download/v0.3.4/kiri-ui_0.3.4_amd64.deb"
)
sha256sums=(
  'e24797d0a8b37a54eced6e838103cee1b60815418ffd52a71b850d192198e444'
  '9a1d10959a3eb62a43888c37149ec993baaabb49ea3c541c45907956a1cccb2a'
)

prepare() {
  cd "$srcdir"

  rm -rf main ui
  mkdir -p main ui

  # File .deb adalah arsip ar. Keluarkan control.tar.* dan data.tar.* ke direktori terpisah.
  bsdtar -xf "$_deb_main" -C main
  bsdtar -xf "$_deb_ui" -C ui
}

package_kiri-bin() {
  pkgdesc='Tiny, fast container runtime with Docker API & bundled CLI (repack dari .deb resmi Kiri)'
  depends=('iproute2')
  optdepends=(
    'kiri-ui-bin: antarmuka desktop Kiri (kiri ui)'
    'polkit: prompt password grafis untuk setup engine'
    'nftables: dukungan firewall dan NAT container'
  )
  provides=("kiri=${pkgver}")
  conflicts=('kiri' 'kiri-lite' 'kiri-lite-bin')
  install='kiri-bin.install'

  cd "$srcdir/main"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi kiri .deb' >&2
    return 1
  fi

  bsdtar --no-same-owner -xf data.tar.* -C "$pkgdir"
  chown -Rh 0:0 "$pkgdir"

  # Arch Linux memakai merged-/usr (/lib adalah symlink ke /usr/lib).
  # Pindahkan /lib/systemd/system/* ke /usr/lib/systemd/system/.
  if [[ -d "$pkgdir/lib" ]]; then
    install -d "$pkgdir/usr/lib"
    cp -a "$pkgdir/lib/." "$pkgdir/usr/lib/"
    rm -rf "$pkgdir/lib"
  fi

  if [[ ! -f "$pkgdir/usr/bin/kiri" ]]; then
    echo 'Binary /usr/bin/kiri tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Buat grup sistem kiri lewat systemd-sysusers
  install -Dm644 /dev/stdin "$pkgdir/usr/lib/sysusers.d/kiri.conf" <<'EOF'
g kiri -
EOF

  # Normalisasi izin direktori & file tanpa mengikuti symlink
  find "$pkgdir" -type d -exec chmod 755 {} +
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.service' -o -name '*.conf' -o -name '*.policy' \) -exec chmod 644 {} +
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang lisensi Apache-2.0 & NOTICE upstream
  if [[ -f "$pkgdir/usr/share/doc/kiri/LICENSE" ]]; then
    install -Dm644 "$pkgdir/usr/share/doc/kiri/LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
  fi
  if [[ -f "$pkgdir/usr/share/doc/kiri/NOTICE" ]]; then
    install -Dm644 "$pkgdir/usr/share/doc/kiri/NOTICE" "$pkgdir/usr/share/licenses/${pkgname}/NOTICE"
  fi
}

package_kiri-ui-bin() {
  pkgdesc='Desktop window for the Kiri container runtime (repack dari .deb resmi kiri-ui)'
  depends=("kiri=${pkgver}" 'gtk3' 'webkit2gtk-4.1' 'hicolor-icon-theme')
  optdepends=(
    'polkit: prompt password grafis untuk setup engine'
  )
  provides=("kiri-ui=${pkgver}")
  conflicts=('kiri-ui')
  install='kiri-ui-bin.install'

  cd "$srcdir/ui"

  if ! compgen -G 'data.tar.*' > /dev/null; then
    echo 'data.tar.* tidak ditemukan setelah ekstraksi kiri-ui .deb' >&2
    return 1
  fi

  bsdtar --no-same-owner -xf data.tar.* -C "$pkgdir"
  chown -Rh 0:0 "$pkgdir"

  if [[ ! -f "$pkgdir/usr/lib/kiri/kiri-window" ]]; then
    echo 'Binary /usr/lib/kiri/kiri-window tidak ditemukan setelah ekstraksi .deb' >&2
    return 1
  fi

  # Normalisasi izin direktori & file tanpa mengikuti symlink
  find "$pkgdir" -type d -exec chmod 755 {} +
  find "$pkgdir" -type f -perm /111 -exec chmod a+x {} +
  find "$pkgdir" -type f \( -name '*.desktop' -o -name '*.png' -o -name '*.svg' -o -name '*.xml' \) -exec chmod 644 {} +
  chmod 755 "$pkgdir/usr/lib/kiri/kiri-window"
  find "$pkgdir" ! -type l -exec chmod go-w {} +

  # Pasang lisensi Apache-2.0 & NOTICE upstream
  if [[ -f "$pkgdir/usr/share/doc/kiri-ui/LICENSE" ]]; then
    install -Dm644 "$pkgdir/usr/share/doc/kiri-ui/LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
  fi
  if [[ -f "$pkgdir/usr/share/doc/kiri-ui/NOTICE" ]]; then
    install -Dm644 "$pkgdir/usr/share/doc/kiri-ui/NOTICE" "$pkgdir/usr/share/licenses/${pkgname}/NOTICE"
  fi
}
