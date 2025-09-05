pkgname=pahole
pkgver=1.30
_libbpf_ver=1.6.2
pkgrel=1
pkgdesc="Type info tools"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/devel/pahole/pahole.git"
license=('GPL-2.0-only')
depends=(
    'bash'
    'elfutils'
    'glibc'
    'zlib'
)
makedepends=(
    'cmake'
    'ninja'
)
source=(https://git.kernel.org/pub/scm/devel/pahole/pahole.git/snapshot/${pkgname}-${pkgver}.tar.gz
    https://github.com/libbpf/libbpf/archive/v${_libbpf_ver}/libbpf-${_libbpf_ver}.tar.gz
    0001-CMakeLists.txt-Install-ostra.py-into-Python3_SITELIB.patch)
sha256sums=(88b93515a09fa6df3ad554660fb115affa97439f3cc4d2fa0049b17c0f325f5c
    16f31349c70764cba8e0fad3725cc9f52f6cf952554326aa0229daaa21ef4fbd
    bba3a2c83aa300eb1a5423df127ea034bd6ea3be25b657812746d560d3a62eac)

prepare() {
    cd ${pkgname}-${pkgver}

    # https://bugs.archlinux.org/task/70013
    patch -Np1 -i ${srcdir}/0001-CMakeLists.txt-Install-ostra.py-into-Python3_SITELIB.patch

    cp -a ${srcdir}/libbpf-${_libbpf_ver}/* lib/bpf
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D LIBBPF_EMBEDDED=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package_pahole() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
