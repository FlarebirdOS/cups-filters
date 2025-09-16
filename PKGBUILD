pkgname=cups-filters
pkgver=2.0.1
pkgrel=1
pkgdesc="OpenPrinting CUPS Filters"
arch=('x86_64')
url="https://wiki.linuxfoundation.org/openprinting/cups-filters"
license=('Apache-2.0 WITH LLVM-exception')
depends=(
    'bash'
    'glibc'
    'libcups'
    'libcupsfilters'
    'libppd'
)
makedepends=(
    'ghostscript'
    'mupdf'
)
source=(https://github.com/OpenPrinting/cups-filters/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(39e71de3ce06762b342749f1dc7cba6817738f7bf4d322c1bb9ab10b8569ab80)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i '/proc_func)()/s/()/(FILE*, FILE*, void*)/' filter/foomatic-rip/process.h
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        --enable-avahi
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
