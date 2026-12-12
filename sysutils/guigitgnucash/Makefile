PORTNAME=	GuiGitGnucash
DISTVERSION=	1.0-1
DISTVERSIONSUFFIX=	-g6f6cc81ca6acbadf2fc
CATEGORIES=	sysutils

USES=            desktop-file-utils  \
                qmake:outsource qt:5 shared-mime-info

RUN_DEPENDS=   	git>0:devel/git \
		gnupg>0:security/gnupg


USES=		qmake qt:5 desktop-file-utils shared-mime-info
USE_QT=		core gui widgets buildtools:build qmake:build
USE_GITHUB=	yes
GH_ACCOUNT=	definitly486


do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/GuiGitGnucash ${STAGEDIR}${PREFIX}/bin/GuiGitGnucash

		${CP}        files/gnucash-gui.desktop                       ${STAGEDIR}${PREFIX}/share/applications
		${CP}        files/gnucash.png                               ${STAGEDIR}${PREFIX}/share/pixmaps

.include <bsd.port.mk>