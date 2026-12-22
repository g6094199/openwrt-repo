include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-vsftpd
PKG_VERSION:=2.0.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/g6094199/luci-app-vsftpd
PKG_SOURCE_VERSION:=7489e867d2e9a2264660b14d1f71fc3d07c698f8
PKG_HASH:=e427944c360a3e995017ba640e8160f08b7fa68a5f3f8be088d7c5f2a9e97f87
PKG_MIRROR_HASH:=e427944c360a3e995017ba640e8160f08b7fa68a5f3f8be088d7c5f2a9e97f87

PKG_MAINTAINER:=Wi-Tech
PKG_LICENSE:=Apache-2.0

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-vsftpd
	SECTION:=luci
	CATEGORY:=LuCI
	SUBMENU:=3. Applications
	TITLE:=LuCI support for VSFTPD
	DEPENDS:=+luci-base +vsftpd
	PKGARCH:=all
endef

define Package/luci-app-vsftpd/description
	LuCI web interface for configuring the VSFTPD FTP server.
endef

define Package/luci-app-vsftpd/conffiles
/etc/config/vsftpd.luci-app-vsftpd
endef

define Build/Compile
	# All package content consists of scripts and LuCI JavaScript files.
endef

define Package/luci-app-vsftpd/install
	$(INSTALL_DIR) $(1)/www/luci-static/resources/view/vsftpd
	$(INSTALL_DIR) $(1)/usr/share/luci/menu.d
	$(INSTALL_DIR) $(1)/usr/share/rpcd/acl.d
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_DIR) $(1)/usr/libexec/luci-app-vsftpd

	$(INSTALL_CONF) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/etc/config/vsftpd $(1)/etc/config/vsftpd.luci-app-vsftpd
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/etc/uci-defaults/99-luci-app-vsftpd $(1)/etc/uci-defaults/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/usr/libexec/luci-app-vsftpd/migrate-config $(1)/usr/libexec/luci-app-vsftpd/

	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/usr/share/luci/menu.d/luci-app-vsftpd.json $(1)/usr/share/luci/menu.d/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/usr/share/rpcd/acl.d/luci-app-vsftpd.json $(1)/usr/share/rpcd/acl.d/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-vsftpd/root/www/luci-static/resources/view/vsftpd/*.js $(1)/www/luci-static/resources/view/vsftpd/

	@test -s $(1)/www/luci-static/resources/view/vsftpd/vsftpd.js
	@test -s $(1)/usr/libexec/luci-app-vsftpd/migrate-config
endef

define Package/luci-app-vsftpd/postinst
#!/bin/sh
if [ -z "$${IPKG_INSTROOT}" ]; then
	/usr/libexec/luci-app-vsftpd/migrate-config || exit 1
	rm -rf /tmp/luci-indexcache /tmp/luci-modulecache
	/etc/init.d/rpcd restart
	/etc/init.d/uhttpd restart
	/etc/init.d/vsftpd enable
	/etc/init.d/vsftpd restart
fi
exit 0
endef

define Package/luci-app-vsftpd/prerm
#!/bin/sh
if [ -z "$${IPKG_INSTROOT}" ]; then
	if [ -f "/etc/config/vsftpd.bak" ]; then
		mv /etc/config/vsftpd.bak /etc/config/vsftpd
	else
		rm -f /etc/config/vsftpd
	fi
	rm -f /tmp/luci-indexcache /tmp/luci-modulecache
	/etc/init.d/rpcd restart
	/etc/init.d/uhttpd restart
	/etc/init.d/vsftpd restart
fi
exit 0
endef

$(eval $(call BuildPackage,luci-app-vsftpd))
