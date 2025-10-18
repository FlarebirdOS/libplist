pkgname=libplist
pkgver=2.7.0
pkgrel=1
pkgdesc="Library to handle Apple Property List files"
arch=('x86_64')
url="https://libimobiledevice.org/"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'git'
    'python-cython'
    'python-setuptools'
)
source=(git+ssh://git@github.com/libimobiledevice/libplist.git#tag=${pkgver})
sha256sums=(5303c27ebed48091cc305773a2b8adb38c415eeb1045cb0372189d3caa2d567b)

prepare() {
    cd ${pkgname}

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        PYTHON=/usr/bin/python3
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
