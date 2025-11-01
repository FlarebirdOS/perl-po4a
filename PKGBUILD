pkgname=perl-po4a
pkgver=0.73
pkgrel=1
pkgdesc="Tools for helping translation of documentation"
arch=('x86_64')
url="https://po4a.org/"
license=('GPL')
depends=(
    'perl'
    'gettext'
    'perl-yaml-tiny'
    'perl-unicode-linebreak'
)
makedepends=(
    'perl-text-wrapi18n'
    'perl-locale-gettext'
    'perl-term-readkey'
    'perl-sgmls'
    'perl-module-build'
    'perl-pod-parser'
    'docbook-xsl'
)
options=('!emptydirs')
source=(https://github.com/mquinson/po4a/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(ad5edc38bf004807843622fddbf67bd5ac604fc16e14c2bfefa7b07718ad21f3)

build() {
    cd ${pkgname#*-}-${pkgver}

    perl Build.PL create_packlist=0
    # The script expects a UTF-8 locale
    LC_ALL=en_US.UTF-8 perl Build
}

package() {
    cd ${pkgname#*-}-${pkgver}

    perl Build destdir=${pkgdir} install
}
