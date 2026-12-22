include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-nfs-server
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/g6094199/luci-app-nfs-server
PKG_SOURCE_VERSION:=73db6acbec3bb68aa3aca8c6240dd91b2b36e201
PKG_HASH:=8c267ada40bf4d4973b7486bc656ab67a806b01e6a8de63397940d9c6c9de9e7
PKG_MIRROR_HASH:=8c267ada40bf4d4973b7486bc656ab67a806b01e6a8de63397940d9c6c9de9e7

PKG_MAINTAINER:=g6094199
PKG_LICENSE:=GPL-3.0

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-nfs-server
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=LuCI NFS Server Configuration
  DEPENDS:=+luci-base +nfs-kernel-server +rpcd
  PKGARCH:=all
endef

define Package/luci-app-nfs-server/description
  LuCI JavaScript application for managing NFS shares and exports on OpenWrt.
endef

define Build/Compile
	# Frontend and Lua files need no compilation.
endef

define Package/luci-app-nfs-server/install
	$(INSTALL_DIR) $(1)/usr/lib/lua/luci/controller
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-nfs-server/luasrc/controller/nfs-server.lua $(1)/usr/lib/lua/luci/controller/nfs-server.lua

	$(INSTALL_DIR) $(1)/usr/lib/lua/luci/view/nfs-server
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-nfs-server/luasrc/view/main.htm $(1)/usr/lib/lua/luci/view/nfs-server/main.htm

	$(INSTALL_DIR) $(1)/www/luci-static/resources/nfs-server
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-nfs-server/htdocs/luci-static/resources/nfs-server/main.js $(1)/www/luci-static/resources/nfs-server/main.js

	$(INSTALL_DIR) $(1)/usr/lib/lua/luci/model/acl
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-nfs-server/luasrc/model/acl/nfs-server.json $(1)/usr/lib/lua/luci/model/acl/nfs-server.json

	$(INSTALL_DIR) $(1)/usr/share/rpcd/acl.d
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/luci-app-nfs-server/root/usr/share/rpcd/acl.d/luci-app-nfs-server.json $(1)/usr/share/rpcd/acl.d/luci-app-nfs-server.json

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/luci-app-nfs-server/root/etc/config/nfs-server $(1)/etc/config/nfs-server

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/luci-app-nfs-server/root/etc/init.d/nfs-server $(1)/etc/init.d/nfs-server

	@test -s $(1)/usr/lib/lua/luci/controller/nfs-server.lua
	@test -s $(1)/usr/lib/lua/luci/view/nfs-server/main.htm
	@test -s $(1)/www/luci-static/resources/nfs-server/main.js
endef

$(eval $(call BuildPackage,luci-app-nfs-server))
