# Maintainer: Your Name <your@email.com>

pkgname=qcom-sensinghub
pkgver=1.0.6
pkgrel=1
pkgdesc='Qualcomm Sensing Hub (QSH) APIs Library'
arch=('aarch64')
url='https://github.com/qualcomm/sensinghub'
license=('BSD-3-Clause')
depends=('protobuf' 'glib2')
makedepends=('autoconf' 'automake' 'libtool' 'pkgconf' 'protobuf' 'git')
source=("$pkgname::git+https://github.com/qualcomm/sensinghub.git#tag=v$pkgver")
sha256sums=('SKIP')

build() {
    cd "$pkgname"
    autoreconf -fi
    ./configure --prefix=/usr
    make -j"$(nproc)"
}

package() {
    cd "$pkgname"
    make DESTDIR="$pkgdir" install
    install -Dm644 LICENSE.txt "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
