# Maintainer: Xilin Wu <sophon@radxa.com>

pkgname=qcom-sensinghub
pkgver=2.0.0
pkgrel=1
pkgdesc='Qualcomm Sensing Hub (QSH) APIs Library'
arch=('aarch64')
url='https://github.com/qualcomm/sensinghub'
license=('BSD-3-Clause')
depends=('protobuf' 'glib2')
makedepends=('autoconf' 'automake' 'libtool' 'pkgconf' 'protobuf' 'git')
source=(
    "$pkgname::git+https://github.com/qualcomm/sensinghub.git#tag=v$pkgver"
    'protobuf-nodiscard.patch'
)
sha256sums=(
    'SKIP'
    'e76950878e084df1988674c5bd7de6e058e01d1d699118453a98692b150338d1'
)

prepare() {
    cd "$pkgname"
    patch -Np1 -i "$srcdir/protobuf-nodiscard.patch"
}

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
