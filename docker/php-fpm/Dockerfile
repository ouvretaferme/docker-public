# Binaire composer récupéré depuis l'image officielle (pas de script curl+hash à maintenir,
# pas d'accès réseau à l'exécution du conteneur — composer ne sert qu'en dev, ponctuellement).
FROM composer:2 AS composer

# Node récupéré depuis l'image officielle, même principe que composer ci-dessus.
# Sert au rendu PDF (main/main/nodejs/pdf.js, piloté par History.l.php).
# Le paquet apt bookworm ne fournit que du 18, on préfère une LTS à jour.
FROM node:22-bookworm-slim AS node

# Base sur Debian bookworm (12) et non trixie (13).
# Trixie ne fournit qu'ImageMagick 7.1.1-43, dont identifyFormat('%[exif:...]') déclenche
# une assertion native (MagickCore exception.c:1117 -> SIGABRT) qui tue le worker php-fpm
# à chaque upload de photo contenant de l'EXIF (-> 502 Bad Gateway).
# Bookworm fournit ImageMagick 6.9.11, soit la même branche 6.9 que la prod (6.9.12), qui fonctionne.
FROM php:8.6-fpm-bookworm

COPY --from=composer /usr/bin/composer /usr/bin/composer
# Le conteneur tourne en root (cf. docker-compose.yml, user: 'root:users') : évite le warning composer.
ENV COMPOSER_ALLOW_SUPERUSER=1

# libxml2 2.15.2, la version de la production, au lieu de la 2.9.14 de bookworm.
# Les deux ne sérialisent pas pareil : DOMDocument::saveHTML() écrit en 2.15 brut un caractère que la
# 2.9 écrit en référence numérique, et un rendu juste en dev pouvait être faux en production.
# PHP lie libxml2 dans son binaire (ext/libxml, dom, xml, simplexml…) : il est recompilé contre elle,
# depuis la source que porte l'image et avec ses propres options, avant toute extension.
ARG LIBXML2_VERSION=2.15.2
ARG LIBXML2_SHA256=c8b9bc81f8b590c33af8cc6c336dbff2f53409973588a351c95f1c621b13d09d
RUN apt-get update && apt-get install -y \
        libargon2-dev libcurl4-openssl-dev libreadline-dev libsodium-dev libsqlite3-dev libssl-dev zlib1g-dev \
    && cd /usr/src \
    && curl -fsSL -o libxml2.tar.xz "https://download.gnome.org/sources/libxml2/${LIBXML2_VERSION%.*}/libxml2-${LIBXML2_VERSION}.tar.xz" \
    && echo "${LIBXML2_SHA256}  libxml2.tar.xz" | sha256sum -c - \
    && mkdir libxml2 && tar -xJf libxml2.tar.xz -C libxml2 --strip-components=1 \
    && cd libxml2 \
    && ./configure --prefix=/usr/local --without-python --disable-static \
    && make -j"$(nproc)" && make install && ldconfig \
    && cd /usr/src && rm -rf libxml2 libxml2.tar.xz \
    && options="$(php-config --configure-options | sed 's/ build_alias=.*//')" \
    && docker-php-source extract && cd /usr/src/php \
    && PKG_CONFIG_PATH=/usr/local/lib/pkgconfig ./configure ${options} \
        CFLAGS="$PHP_CFLAGS" CPPFLAGS="$PHP_CPPFLAGS" LDFLAGS="$PHP_LDFLAGS" \
        PHP_UNAME='Linux - Docker' PHP_BUILD_PROVIDER='https://github.com/docker-library/php' \
    && make -j"$(nproc)" && make install \
    && cd / && docker-php-source delete \
    && php -r 'exit(LIBXML_DOTTED_VERSION === getenv("LIBXML2_VERSION") ? 0 : 1);'
RUN apt-get update && apt-get install -y \
		libfreetype-dev \
		libjpeg62-turbo-dev \
		libpng-dev \
        libcurl3-dev \
        libcurl4-openssl-dev \
        #xml
        libxml2-dev \
        #mbstring
        libonig-dev \
        #imap
        libyaml-dev \
        bash \
        vim \
        #composer
        unzip \
        # git : les outils de développement le lancent dans ce conteneur
        git \
	&& docker-php-ext-configure gd --with-freetype --with-jpeg \
	&& docker-php-ext-install -j$(nproc) gd \
    && docker-php-ext-install exif \
    && docker-php-ext-install bcmath

# Chromium headless, épinglé à 156.0.8078.108 (la 156.0.8078.79 a quitté le miroir le 25/11/2026).
# La 150.0.7871.46 (bookworm-security, ancienne) crashait (SIGTRAP, exit 133) sur TOUT print-to-pdf
# en arm64, ce qui cassait tous les PDF comptables (grand-livre, bilan, résultat…) rendus via
# nodejs/pdf.js. L'ancien pin sur la 147 (bookworm main) contournait ce crash, mais le mirror Debian
# ne garde pas les anciennes versions : la 147 a fini par disparaître du mirror (build cassé le 24/07).
# Retesté avec la 150.0.7871.181 (bookworm-security) le 24/07 : le crash SIGTRAP est corrigé
# (--print-to-pdf fonctionne, exit 0). On repasse donc sur une version 150 à jour, toujours épinglée
# pour rester reproductible et pour ne pas se refaire surprendre par un futur apt upgrade silencieux.
ARG CHROMIUM_VERSION=156.0.8078.108-1~deb12u1
RUN apt-get update && apt-get install -y --allow-downgrades \
        chromium=${CHROMIUM_VERSION} \
        chromium-common=${CHROMIUM_VERSION} \
        chromium-sandbox=${CHROMIUM_VERSION} \
    && printf 'Package: chromium*\nPin: version %s\nPin-Priority: 1001\n' "${CHROMIUM_VERSION}" > /etc/apt/preferences.d/chromium-pin
RUN ln -sf /usr/lib/chromium/chromium /usr/bin/google-chrome

RUN ln -sf /bin/bash /bin/sh

# PHP 8.6 ne fournit plus pecl dans l'image officielle : les extensions passent par PIE, son
# remplaçant (https://github.com/php/pie). redis et imagick viennent de leur branche de développement,
# leurs dernières versions publiées (phpredis 6.3.0, imagick 3.8.1) ne compilant pas contre l'API de
# zend_object de PHP 8.6 ; épinglées sur le commit essayé le 22/11/2026,
# à reprendre en version publiée dès qu'elle le fait.
# oauth n'a plus de version installable pour 8.6, et le code n'en emploie aucune classe.
COPY --from=ghcr.io/php/pie:1.5.5-bin /pie /usr/bin/pie

RUN pie install phpredis/phpredis:dev-develop#a6ce1e60b3e81ce3b25174aa5aaefd5590dc64fd

RUN pie install pecl/yaml:2.3.0

# librsvg2-bin fournit rsvg-convert, que le delegates.xml d'ImageMagick appelle déjà pour décoder
# le SVG (<delegate decode="svg" command="rsvg-convert …">) : sans le binaire, la ligne reste sans
# effet et le rendu retombe silencieusement sur le moteur SVG interne (MSVG), bien plus approximatif
# sur les fichiers réels (polices, masques, filtres). Les autres paquets rsvg sont déjà là, tirés en
# dépendance — seul le binaire manquait.
RUN apt-get update -yqq \
    && apt-get install -y libmagickwand-dev imagemagick librsvg2-bin

RUN docker-php-ext-install mysqli pdo pdo_mysql && docker-php-ext-enable pdo_mysql
RUN docker-php-ext-install curl

RUN pie install imagick/imagick:dev-master#55ed2e9fda264395636a2e27e51f31673f5566ab

RUN docker-php-ext-install intl
RUN docker-php-ext-install mbstring

RUN docker-php-ext-install xml

RUN sed -i 's/listen = /;listen = /' /usr/local/etc/php-fpm.d/www.conf

# Node for chromium
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -sf /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -sf /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

WORKDIR /

CMD ["php-fpm"]
