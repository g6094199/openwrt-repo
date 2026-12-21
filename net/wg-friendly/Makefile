include $(TOPDIR)/rules.mk

PKG_NAME:=wg-friendly
PKG_VERSION:=0.1.0
PKG_RELEASE:=16

PKG_SOURCE_PROTO:=git
# Hier ist deine exakte Wunsch-URL ohne .git Endung hinterlegt:
PKG_SOURCE_URL:=https://github.com/g6094199/wg-peer-names
PKG_SOURCE_VERSION:=e02a2aba26c22a9ef631fc2f5e11e22425de1775
PKG_HASH:=eb697e985c5c8ab8b6fb25cb9624341356b0ce9bc50bef5f337d75543d81d352
PKG_MIRROR_HASH:=eb697e985c5c8ab8b6fb25cb9624341356b0ce9bc50bef5f337d75543d81d352

PKG_MAINTAINER:=g6094199
PKG_LICENSE:=GPL-3.0

include $(INCLUDE_DIR)/package.mk

#PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

define Package/wg-friendly
  SECTION:=net
  CATEGORY:=Network
  TITLE:=WireGuard friendly CLI peer names
  DEPENDS:=+wireguard-tools +ucode +ucode-mod-uci
  PKGARCH:=all
  PKG_FLAGS:=nonshared

endef

define Package/wg-friendly/description
  Small helper script written in ucode to show WireGuard peers with friendly names from UCI.
endef

define Build/Compile
	# Reines ucode-Skript, keine Kompilierung notwendig
endef

define Package/wg-friendly/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/wg-peer-names $(1)/usr/bin/wg-peer-names

	$(INSTALL_DIR) $(1)/usr/share/doc/wg-friendly
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/README.md $(1)/usr/share/doc/wg-friendly/README.md
	@test -s $(1)/usr/bin/wg-peer-names || { echo "Error: wg-peer-names payload is missing or empty" >&2; exit 1; }
endef

$(eval $(call BuildPackage,wg-friendly))
