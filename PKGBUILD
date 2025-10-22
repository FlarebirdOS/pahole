pkgname=(
    pahole
    ostra-cg
)
pkgbase=pahole
pkgver=1.30
pkgrel=2
pkgdesc="Type info tools"
arch=('x86_64')
url="https://git.kernel.org/pub/scm/devel/pahole/pahole.git"
license=('GPL-2.0-only')
depends=(
    'bash'
    'libelf'
    'glibc'
    'zlib'
)
makedepends=(
    'cmake'
    'git'
    'ninja'
    'python'
    'python-matplotlib'
)
source=(git+https://git.kernel.org/pub/scm/devel/pahole/pahole.git#tag=v${pkgver}
    git+ssh://git@github.com/libbpf/libbpf
    0001-CMakeLists.txt-Install-ostra.py-into-Python3_SITELIB.patch)
sha256sums=(8b5db4cbd4499d1394c90824baa2e58ab10387025c2d2538b46bce6379763479
    SKIP
    bba3a2c83aa300eb1a5423df127ea034bd6ea3be25b657812746d560d3a62eac)

prepare() {
    cd ${pkgbase}

    # Fix linux 6.15 almost doubling in size
    git cherry-pick -n 042d73962d35fdd1466e056f1ea14590b1cdbb9b

    # https://bugs.archlinux.org/task/70013
    git apply -3 ${srcdir}/0001-CMakeLists.txt-Install-ostra.py-into-Python3_SITELIB.patch

    git submodule init
    git submodule set-url lib/bpf ${srcdir}/libbpf
    git -c protocol.file.allow=always -c protocol.allow=never submodule update
}

build() {
    cd ${pkgbase}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D GIT_SUBMODULE=OFF
        -D LIBBPF_EMBEDDED=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package_pahole() {
    cd ${pkgbase}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    _pick ostra ${pkgdir}/usr/{bin/ostra-cg,lib64/python*}
}

package_ostra-cg() {
    pkgdesc="Generate call graphs from encoded traces"
    depends=(
        'pahole'
        'python'
        'python-matplotlib'
    )

    mv ostra/* ${pkgdir}

    python3 -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64
    python3 -O -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64
}
