PORTNAME=		boulder
PORTVERSION=		1.24.1.1742927391
CATEGORIES=		security

MAINTAINER=		pierre.gnaedig@mailoo.org
COMMENT=		An ACME-based certificate authority, written in Go.

LICENSE=		MPL20

DISTFILE=		${PORTNAME}-release-2025-03-25
GH_ACCOUNT=		letsencrypt
GH_TAGNAME=		f71d2ea0
USE_GITHUB=		yes
USES=			go:1.24,no_targets gmake

do-install:
	$(INSTALL) ${WRKSRC}/bin/* ${STAGEDIR}/${PREFIX}/bin

.include <bsd.port.mk>
