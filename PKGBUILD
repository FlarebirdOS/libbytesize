pkgname=libbytesize
pkgver=2.11
pkgrel=1
pkgdesc='A tiny library providing a C "class" for working with arbitrary big sizes in bytes'
arch=('x86_64')
url="https://github.com/storaged-project/libbytesize"
license=('LGPL-2.1-or-later')
depends=(
    'mpfr'
    'pcre2'
)
makedepends=('python')
source=(https://github.com/rhinstaller/libbytesize/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(794fc1804dd16ff0d5a505dbab2dd84c174d1159f4a58f3764fee1c8e5d949ca)

prepare() {
    cd ${pkgname}-${pkgver}

    ./autogen.sh
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
