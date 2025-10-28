pkgname=xdg-desktop-portal-gtk
pkgver=1.15.3
pkgrel=1
pkgdesc="A backend implementation for xdg-desktop-portal using GTK"
arch=('x86_64')
url="https://github.com/flatpak/xdg-desktop-portal-gtk"
license=('LGPL-2.0-or-later')
depends=(
    'fontconfig'
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'gsettings-desktop-schemas'
    'gtk3'
    'xdg-desktop-portal'
)
makedepends=(
    'git'
    'glib2-devel'
    'meson'
    'python'
    'python-packaging'
)
source=(git+ssh://git@github.com/flatpak/xdg-desktop-portal-gtk#tag=${pkgver})
sha256sums=(0bc0f0155b1c1113d36f0c0ff78c4f09104049beac7e459925cdcdc81555dcac)

build() {
    cd ${pkgname}

    local meson_args=(
        -D wallpaper=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}

    # fix detection with x-d-p 1.18
    install -Dm644 /dev/stdin ${pkgdir}/usr/share/xdg-desktop-portal/gtk-portals.conf <<END
[preferred]
default=gtk
END
}
