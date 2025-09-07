pkgname=lm-sensors
pkgver=3.6.2
pkgrel=1
pkgdesc="Collection of user space tools for general SMBus access and hardware monitoring"
arch=('x86_64')
url="https://hwmon.wiki.kernel.org/lm_sensors"
license=(
    'GPL-2.0-only'
    'LGPL-2.1-only'
)
depends=(
    'bash'
    'glibc'
    'which'
)
makedepends=(
    'perl'
    'rrdtool'
)
backup=(
    etc/sensors3.conf
    etc/healthd.conf
    etc/conf.d/sensord
)
source=(https://github.com/lm-sensors/lm-sensors/archive/V${pkgver//./-}/${pkgname}-${pkgver//./-}.tar.gz
    healthd
    healthd.conf
    healthd.service
    sensord.conf)
sha256sums=(c6a0587e565778a40d88891928bf8943f27d353f382d5b745a997d635978a8f0
    0ac9afb2a9155dd74ab393756ed552cd542dde1081149beb2ab4ec7ff55b8f4a
    5d17a366b175cf9cb4bb0115c030d4b8d91231546f713784a74935b6e533da9f
    2638cd363e60f8d36bcac468f414a6ba29a1b5599f40fc651ca953858c8429d7
    23bebef4c250f8c0aaba2c75fd3d2c8ee9473cc91a342161a9f5b3a34ddfa9e5)

prepare() {
    cd ${pkgname}-${pkgver//./-}

    sed -i 's|/etc/sysconfig|/etc/conf.d|' prog/{detect/sensors-detect,init/{sensord,lm_sensors}.service}
    sed -i 's/EnvironmentFile=/EnvironmentFile=-/' prog/init/lm_sensors.service
}

build() {
    cd ${pkgname}-${pkgver//./-}

    make CC="${CHOST}-gcc"     \
         CXX="${CHOST}-g++"    \
         PREFIX=/usr           \
         LIBDIR=/usr/lib64     \
         BUILD_STATIC_LIB=0    \
         MANDIR=/usr/share/man
}

package() {
    cd ${pkgname}-${pkgver//./-}

    make PREFIX=/usr           \
         LIBDIR=/usr/lib64     \
         BUILD_STATIC_LIB=0    \
         MANDIR=/usr/share/man \
         PROG_EXTRA=sensord    \
         DESTDIR=${pkgdir} install

    install -D -m755 ${srcdir}/healthd ${pkgdir}/usr/bin/healthd

    install -D -m644 ${srcdir}/healthd.conf ${pkgdir}/etc/healthd.conf
    install -D -m644 ${srcdir}/sensord.conf ${pkgdir}/etc/conf.d/sensord

    install -D -m644 ${srcdir}/healthd.service ${pkgdir}/usr/lib/systemd/system/healthd.service
    install -D -m644 prog/init/*.service ${pkgdir}/usr/lib/systemd/system/

    install -v -m755 -d ${pkgdir}/usr/share/doc/${pkgname}-${pkgver//./-}
    cp -rv              README INSTALL doc/* ${pkgdir}/usr/share/doc/${pkgname}-${pkgver//./-}
}
