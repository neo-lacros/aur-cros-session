# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-session
pkgver=0.1.0
pkgrel=2
pkgdesc='ChromiumOS Ash session integration for Arch Linux'
arch=('x86_64')
url='https://github.com/neo-lacros/cros-session'
license=('BSD-3-Clause')
makedepends=('git')
depends=(
    'chromium-ash-shell'
    'dbus'
    'cros-sommelier'
    'xdg-desktop-portal-ash'
    'xdg-desktop-portal-gtk'
    'plasma-workspace'
    'cros-dbus-provider-audio'
    'cros-dbus-provider-network'
    'cros-dbus-provider-power'
    'cros-dbus-provider-session'
    'cros-dbus-provider-disks'
)
source=(
    "cros-session::git+https://github.com/neo-lacros/cros-session.git#tag=v${pkgver}"
    'LICENSE'
)
sha256sums=('SKIP'
            'ede2dc57b288bd1d61f23102f2115dea4b836eee44f2f9fb2172fcc3530210a4')

package() {
    install -Dm644 "${srcdir}/cros-session/ash.desktop" "${pkgdir}/usr/share/wayland-sessions/ash.desktop"
    install -Dm644 "${srcdir}/cros-session/ash-neo-lacros.desktop" "${pkgdir}/usr/share/wayland-sessions/ash-neo-lacros.desktop"
    install -Dm755 "${srcdir}/cros-session/ash-session" "${pkgdir}/usr/bin/ash-session"
    install -Dm755 "${srcdir}/cros-session/ash-neo-lacros-session" "${pkgdir}/usr/bin/ash-neo-lacros-session"
    install -Dm644 "${srcdir}/cros-session/ash-session.target" "${pkgdir}/usr/lib/systemd/user/ash-session.target"
    install -Dm644 "${srcdir}/cros-session/xembedsniproxy.service" "${pkgdir}/usr/lib/systemd/user/xembedsniproxy.service"
    install -Dm644 "${srcdir}/cros-session/50-ash-environment.conf" "${pkgdir}/usr/lib/environment.d/50-ash-environment.conf"
    install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
