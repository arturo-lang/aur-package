# Maintainer: Yanis Zafirópulos (Dr.Kameleon) <yaniszaf@gmail.com>

pkgname=arturo
pkgver=0.11.0
pkgrel=1
pkgdesc="Simple, expressive & portable programming language for efficient scripting"
arch=('x86_64' 'aarch64')
url="https://arturo-lang.io"
license=('MIT')
depends=('glibc')
source_x86_64=("${pkgname}-${pkgver}-x86_64.zip::https://arturo-lang.io/files/arturo-${pkgver}-linux-amd64.zip")
source_aarch64=("${pkgname}-${pkgver}-aarch64.zip::https://arturo-lang.io/files/arturo-${pkgver}-linux-arm64.zip")
sha256sums_x86_64=('TODO')
sha256sums_aarch64=('TODO')

package() {
    cd "$srcdir"
    
    # Install binary
    install -Dm755 arturo "$pkgdir/usr/bin/arturo"
    
}
