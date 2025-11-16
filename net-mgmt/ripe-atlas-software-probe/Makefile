PORTNAME=	ripe-atlas-software-probe
DISTVERSION=	g20250912
CATEGORIES=	net-mgmt

MAINTAINER=	zarychtam@plan-b.pwste.edu.pl
COMMENT=	RIPE Atlas software probe
WWW=		https://atlas.ripe.net/

LICENSE=	GPLv3
LICENSE_FILE=	${WRKSRC}/LICENSE

PKGNAMESUFFIX=	-devel

USES=		autoreconf gmake libtool localbase:ldflags pkgconfig uidfix

USE_GITHUB=	yes
GH_ACCOUNT=	jaredmauch
GH_TAGNAME=	58279c9d4db90398d008e132c631a2d5f2148fba
USERS=		ripe-atlas
GROUPS=		ripe-atlas

PIE_UNSAFE=	yes

GNU_CONFIGURE=	yes
GNU_CONFIGURE_MANPREFIX=	${PREFIX}/share
USE_RC_SUBR=	ripe_atlas_probe
USE_LDCONFIG=	yes

CFLAGS+=		-I${LOCALBASE}/include -I${PKG_PREFIX}/include
LDFLAGS+=		-L${LOCALBASE}/lib
CONFIGURE_ARGS+=	--disable-systemd \
			--enable-chown \
			--enable-setcap-install \
			--libdir=${LOCALBASE}/lib \
			--localstatedir=/var \
			--prefix=${LOCALBASE} \
			--runstatedir=/var/run \
			--sysconfdir=${LOCALBASE}/etc \
			--with-group=nobody \
			--with-measurement-user=nobody \
			--with-user=nobody

post-install:
		${LN} -s ${LOCALBASE}/libexec/ripe-atlas/scripts/freebsd-ATLAS.sh ${STAGEDIR}${LOCALBASE}/libexec/ripe-atlas/scripts/generic-ATLAS.sh
		${LN} -s ${LOCALBASE}/libexec/ripe-atlas/scripts/freebsd-common.sh ${STAGEDIR}${LOCALBASE}/libexec/ripe-atlas/scripts/generic-common.sh
		${LN} -s ${LOCALBASE}/libexec/ripe-atlas/scripts/freebsd-reginit.sh ${STAGEDIR}${LOCALBASE}/libexec/ripe-atlas/scripts/generic-reginit.sh
		${LN} -s ${LOCALBASE}/libexec/ripe-atlas/scripts/linux-functions.sh ${STAGEDIR}${LOCALBASE}/libexec/ripe-atlas/scripts/freebsd-functions.sh

.include <bsd.port.mk>
