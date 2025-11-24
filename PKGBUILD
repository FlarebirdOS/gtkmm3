pkgname=(
    gtkmm3
    gtkmm3-docs
)
pkgbase=gtkmm
pkgver=3.24.10
pkgrel=1
pkgdesc="C++ bindings for GTK+ 3"
arch=('x86_64')
url="https://www.gtkmm.org/"
license=('LGPL-2.1-or-later')
depends=(
    'atkmm'
    'cairomm'
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'glibmm'
    'gtk3'
    'libsigc++'
    'pangomm'
)
makedepends=(
    'atkmm-docs'
    'cairomm-docs'
    'git'
    'glibmm-docs'
    'libsigc++-docs'
    'meson'
    'mm-common'
    'pangomm-docs'
)
options=('!emptydirs')
source=(git+https://gitlab.gnome.org/GNOME/gtkmm.git#tag=${pkgver})
sha256sums=(bec35506934e19eee6edbe52b4ca2ec302f502ec13758d1d37c40c9efe384b70)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D maintainer-mode=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_gtkmm3() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    # Split -docs
    _pick docs ${pkgdir}/usr/share/{devhelp,doc}
}

package_gtkmm3-docs() {
    pkgdesc+=" (documentation)"
    depends=()
    options=('!strip')

    mv docs/* ${pkgdir}
}
