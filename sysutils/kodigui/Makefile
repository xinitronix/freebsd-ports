
PORTNAME=	KodiGui
DISTVERSION=	1.0-2
DISTVERSIONSUFFIX=	-gf422eca

CATEGORIES=	sysutils

WWW=		https://github.com/definitly486/KodiGui

USES=		desktop-file-utils \
		qmake:outsource \
		qt:6 \
		shared-mime-info \
		python:3.12

USE_GITHUB=	yes
GH_ACCOUNT=	definitly486

# Build dependencies only. They are NOT installed as runtime dependencies.
BUILD_DEPENDS=	qt6-tools>0:devel/qt6-tools \
		qt5-buildtools>0:devel/qt5-buildtools \
		py312-beautifulsoup4>0:www/py-beautifulsoup4@${PY_FLAVOR} \
		qt6-webengine>0:www/qt6-webengine \
		${LOCALBASE}/bin/streamlink:multimedia/streamlink \
		${PYTHON_PKGNAMEPREFIX}pyinstaller>0:devel/py-pyinstaller@${PY_FLAVOR}

# Build a standalone Streamlink before qmake processes resource.qrc.
pre-configure:
	@${ECHO_MSG} "===> Building standalone Streamlink for FreeBSD amd64"
	@${MKDIR} ${WRKSRC}/.build-streamlink
	@${ECHO_CMD} "from streamlink_cli.main import main; main()" \
		> ${WRKSRC}/.build-streamlink/streamlink_entry.py
	@cd ${WRKSRC} && ${PYTHON_CMD} -m PyInstaller \
		--clean \
		--noconfirm \
		--onefile \
		--name streamlink \
		--workpath ${WRKSRC}/.build-streamlink/work \
		--distpath ${WRKSRC}/.build-streamlink/dist \
		--specpath ${WRKSRC}/.build-streamlink \
		--collect-all streamlink \
		--collect-all streamlink_cli \
		--collect-data certifi \
		--copy-metadata streamlink \
		${WRKSRC}/.build-streamlink/streamlink_entry.py
	@${MKDIR} ${WRKSRC}/bundled/freebsd-amd64
	@${INSTALL_PROGRAM} \
		${WRKSRC}/.build-streamlink/dist/streamlink \
		${WRKSRC}/bundled/freebsd-amd64/streamlink
	@${ECHO_MSG} "===> Generating Qt resource for bundled Streamlink"
	@${ECHO_CMD} '<RCC>' > ${WRKSRC}/bundled/streamlink_freebsd_amd64.qrc
	@${ECHO_CMD} '  <qresource prefix="/streamlink/freebsd-amd64">' \
		>> ${WRKSRC}/bundled/streamlink_freebsd_amd64.qrc
	@${ECHO_CMD} '    <file alias="streamlink">freebsd-amd64/streamlink</file>' \
		>> ${WRKSRC}/bundled/streamlink_freebsd_amd64.qrc
	@${ECHO_CMD} '  </qresource>' >> ${WRKSRC}/bundled/streamlink_freebsd_amd64.qrc
	@${ECHO_CMD} '</RCC>' >> ${WRKSRC}/bundled/streamlink_freebsd_amd64.qrc

do-install:
		${INSTALL_PROGRAM} ${WRKDIR}/.build/kodigui \
			${STAGEDIR}${PREFIX}/bin/
		${MKDIR} ${STAGEDIR}${PREFIX}/share/applications
		${MKDIR} ${STAGEDIR}${PREFIX}/share/pixmaps
		${INSTALL_DATA} files/kodigui.desktop \
			${STAGEDIR}${PREFIX}/share/applications/
		${INSTALL_DATA} files/kodigui.png \
			${STAGEDIR}${PREFIX}/share/pixmaps/

.include <bsd.port.mk>
