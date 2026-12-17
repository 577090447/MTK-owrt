include $(TOPDIR)/rules.mk

PKG_NAME:=tailscale
PKG_VERSION:=1.106.7
PKG_RELEASE:=1
PKG_LICENSE:=BSD-3-Clause
PKG_MAINTAINER:=you

include $(INCLUDE_DIR)/package.mk

define Package/tailscale
	SECTION:=net
	CATEGORY:=Network
	SUBMENU:=VPN
	TITLE:=Tailscale (prebuilt binary)
	URL:=https://tailscale.com
	DEPENDS:=+kmod-tun +ca-bundle
endef

define Package/tailscale/description
	Tailscale mesh VPN core (prebuilt static binary, aarch64).
	Provides /usr/sbin/tailscaled and /usr/sbin/tailscale.
endef

# ── 无源码、不编译：三段全部留空 ──
define Build/Prepare
endef
define Build/Configure
endef
define Build/Compile
endef

define Package/tailscale/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) ./files/tailscaled $(1)/usr/sbin/tailscaled
	$(LN) tailscaled $(1)/usr/sbin/tailscale
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/tailscale.config $(1)/etc/config/tailscale 2>/dev/null || true
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/tailscale.init $(1)/etc/init.d/tailscale 2>/dev/null || true
endef

define Package/tailscale/postinst
#!/bin/sh
[ -n "$$IPKG_INSTROOT" ] && exit 0
/etc/init.d/tailscale enable >/dev/null 2>&1 || true
echo "tailscale installed: run 'tailscale up' or use LuCI"
endef

$(eval $(call BuildPackage,tailscale))
