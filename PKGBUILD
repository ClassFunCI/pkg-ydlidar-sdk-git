# Maintainer: BigfootACA <bigfoot@classfun.cn>

pkgname=ydlidar-sdk-git
pkgver=1.2.7.r7.g1140e64
pkgrel=1
pkgdesc="Driver for receiving YD LiDAR data and more"
arch=('aarch64' 'x86_64' 'armv7h')
url="https://github.com/YDLIDAR/YDLidar-SDK"
license=('MIT')
depends=('python')
makedepends=('cmake' 'git')
provides=('ydlidar-sdk')
replaces=('ydlidar-sdk')

sha256sums=('SKIP'
            'd14fe6cf25a708a7c316ddf53a11704e87ed508acfa21c11e6d7feeba6641c14'
            '162057b96470f61fd0ee944a1a586f72e8d42ddefab9722e971b729b6aecaa89')

source=(
	"git+https://gitea.classfun.cn:4443/mirrors/YDLidar-SDK.git"
	0000-ydlidar_help.patch
	YDLIDAR_SDK.pc
)

prepare() {
	cd "${srcdir}/YDLidar-SDK"
	local src
	for src in "${source[@]}"; do
		src="${src%%::*}"
		src="${src##*/}"
		[[ $src = *.patch ]] || continue
		echo "Applying patch $src..."
		patch -Np1 < "../$src"
	done
}

pkgver() {
	cd "${srcdir}/YDLidar-SDK"
	git describe --long --tags | sed 's/^[vV]//;s/\([^-]*-g\)/r\1/;s/-/./g'
}

build() {
	cd "${srcdir}/YDLidar-SDK"
	mkdir -p build
	cd build
	cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Debug -DBUILD_SHARED_LIBS=ON -DBUILD_TEST=OFF ..
	make -j$(nproc)
}

package() {
	cd "${srcdir}/YDLidar-SDK/build"
	make DESTDIR="${pkgdir}" install
	mv "${pkgdir}/usr/startup/initenv.sh" "${pkgdir}/usr/share/YDLIDAR_SDK/"
	mv "${pkgdir}/usr/bin" "${pkgdir}/usr/share/YDLIDAR_SDK/examples"
	rmdir "${pkgdir}/usr/startup"
	mkdir "${pkgdir}/usr/include/ydlidar"
	mv "${pkgdir}/usr/include/"{core,src,ydlidar_config.h} "${pkgdir}/usr/include/ydlidar"
	rm -f "${pkgdir}/usr/lib/pkgconfig/YDLIDAR_SDK.pc"
	cp "${srcdir}/YDLIDAR_SDK.pc" "${pkgdir}/usr/lib/pkgconfig/YDLIDAR_SDK.pc"
	mkdir -p "${pkgdir}/usr/share/licenses/ydlidar-sdk-git/"
	cp "${srcdir}/YDLidar-SDK/LICENSE.txt" "${pkgdir}/usr/share/licenses/ydlidar-sdk-git/LICENSE"
}
