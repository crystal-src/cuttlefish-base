# Contributor: dreieck (https://aur.archlinux.org/account/dreieck)
# Contributor: Jacob McSwain (https://aur.archlinux.org/account/USA-RedDragon)
pkgname=cuttlefish-base
pkgver=1.27.0
pkgrel=1
pkgdesc="Cuttlefish Android Virtual Device companion package contains set of tools and binaries required to boot up and manage Cuttlefish Android Virtual Device that are used in all deployments."
arch=(x86_64)
license=(Apache)
url="https://github.com/google/android-cuttlefish"
depends=(
  "dnsmasq"
  "iproute2"
  "iptables-nft"
  "python"
)
source=(
  https://github.com/google/android-cuttlefish/archive/refs/tags/v${pkgver}.tar.gz
  "0001-Fixup-init.d-service-to-be-used-in-usr-bin-for-syste.patch"
  "cuttlefish-host-resources.service"
  "cuttlefish-base.install"
)
backup=(
  'etc/default/cuttlefish-host-resources'
  'etc/modules-load.d/cuttlefish-common.conf'
)
sha256sums=(
  'SKIP'
  'd7dab4e9ab06113793dce431654a825e934dc10d304ed6a4b95abfdd8f5cf82f'
  '910b61c6437d22f44171a8abd2522cddbfa99c66e54e2ab619237c48e654f259'
  'd280c00f37ba6876d87025d0e84ac4b8188e30871925a5cd3015e10df32828a0'
)
install="cuttlefish-base.install"

prepare() {
  cd "$srcdir/android-cuttlefish-$pkgver"

  sed -i "s/ebtables-legacy/ebtables/g" base/debian/cuttlefish-base.cuttlefish-host-resources.init
  patch base/debian/cuttlefish-base.cuttlefish-host-resources.init < "${srcdir}"/0001-Fixup-init.d-service-to-be-used-in-usr-bin-for-syste.patch
}

package() {
  cd "$srcdir/android-cuttlefish-$pkgver"

  install -Dvm0644 base/debian/cuttlefish-base.cuttlefish-host-resources.default "$pkgdir/etc/default/cuttlefish-host-resources"
  install -Dvm0755 base/debian/cuttlefish-base.cuttlefish-host-resources.init "$pkgdir/usr/bin/cuttlefish-host-resources"
  install -Dvm0644 base/debian/cuttlefish-base.udev "$pkgdir/usr/lib/udev/rules.d/60-cuttlefish-base.rules"

  install -Dvm0644 base/host/packages/cuttlefish-base/etc/modules-load.d/cuttlefish-common.conf "$pkgdir/etc/modules-load.d/cuttlefish-common.conf"

  # install -Dvm0755 base/host/deploy/install_zip.sh "$pkgdir/usr/bin/install_zip.sh"
  install -Dvm0755 base/host/deploy/capability_query.py "$pkgdir/usr/lib/cuttlefish-common/bin/capability_query.py"
  # install -Dvm0755 base/host/deploy/unpack_boot_image.py "$pkgdir/usr/lib/cuttlefish-common/bin/unpack_boot_image.py"

  install -Dvm0644 base/debian/copyright "$pkgdir/usr/share/licenses/$pkgname/LICENSE-debian"
  install -Dvm0644 LICENSE "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}

# vim: ft=sh:ts=4:sw=4:et:nowrap
