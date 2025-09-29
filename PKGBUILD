pkgname=python-pkgconfig
pkgver=1.5.5
pkgrel=1
pkgdesc="Python module to interface with the pkg-config command line tool"
arch=('x86_64')
url="https://github.com/matze/pkgconfig"
license=('MIT')
depends=(
    'pkgconf'
    'python'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-poetry-core'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/matze/pkgconfig/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(58ee1926b23ddb766a55eb9932441201a60e8e476d3798d0c5def167604f3b6c)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
