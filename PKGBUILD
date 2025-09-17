pkgname=sbc
pkgver=2.1
pkgrel=1
pkgdesc="Bluetooth Subband Codec (SBC) library"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/bluetooth/sbc"
license=('GPL-2.0-or-later' 'LGPL-2.1-or-later')
depends=('glibc')
makedepends=('libsndfile')
source=(https://www.kernel.org/pub/linux/bluetooth/${pkgname}-${pkgver}.tar.xz)
sha256sums=(426633cabd7c798236443516dfa8335b47e004b0ef37ff107e0c7ead3299fcc2)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
