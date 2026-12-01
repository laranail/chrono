# A PHP that agrees with this repository about what time it is.
#
# This is a *development* environment, not a shipped artifact. The package is a library; you consume
# it with Composer and run it on your own PHP. Nothing here is published to a registry, and building
# it is never a prerequisite for using `laranail/chrono`.
#
# It exists for one reason. Byte-for-byte parity of the generated data is a statement about a single
# tz release, so `composer sync-check` and the generated-data tests only mean anything on a host
# carrying the release those files were built against. Almost no host does: Ubuntu and the official
# PHP images read the OS database and report `0.system`, macOS bundles whatever Homebrew last
# shipped, and every one of them drifts on its own schedule. That is the problem this package exists
# to describe, so it would be strange to require contributors to solve it by hand.
#
#   make docker-test
#
# The tz release is read from resources/tzdata-version.txt at build time rather than passed as an
# argument. The version the generators wrote is therefore the version installed here, with no way to
# hold them wrong — the same single-sourcing the CI workflows use.
#
# Alpine rather than Debian: ~240MB against 906MB, for an image whose only job is to run a test
# suite. Its ICU is several major versions ahead of Debian's, which matters here because every
# localised zone name and every human date format comes from ICU.
#
# `icu-data-full` is not optional and is the trap Alpine is known for. Without it `icu-libs` carries
# the root locale only, so `intl` loads, every call succeeds, and `de_DE` quietly renders
# "June 15, 2026" — English, with no error anywhere. A missing translation that returns English is
# far worse than one that throws, and it is precisely the failure this package exists to notice.

FROM php:8.6-cli-alpine

# Build dependencies are virtual so they can be dropped again; only the shared libraries the
# extensions link against stay. That difference is most of the size.
#
# `calendar` gives Julian Day and Easter, `intl` every locale-aware rendering. Both are hard
# requirements of the package rather than conveniences — see composer.json.
#
# `mbstring` was compiled into the PHP 8.5 images and is not in the 8.6 ones. Without it Pint
# refuses to start, Termwind fatals, and the generators silently produce different data, so
# sync-check reports everything stale.
RUN apk add --no-cache --virtual .build-deps $PHPIZE_DEPS icu-dev libzip-dev oniguruma-dev sqlite-dev \
    && docker-php-ext-install -j"$(nproc)" calendar intl mbstring pdo_sqlite zip \
    && apk add --no-cache bash git icu-data-full icu-libs libzip oniguruma sqlite-libs \
    && apk del .build-deps

# The whole point of the image. Copied on its own so this layer rebuilds when the pin moves and not
# when a source file changes.
#
# Built from the PECL release tarball with phpize rather than `pecl install`: PHP 8.6 no longer
# bundles PEAR, so the official 8.6 images ship no `pecl` command at all.
COPY resources/tzdata-version.txt /tmp/tzdata-version.txt
RUN apk add --no-cache --virtual .pecl-deps $PHPIZE_DEPS \
    && mkdir -p /tmp/timezonedb \
    && curl -fsSL "https://pecl.php.net/get/timezonedb-$(cat /tmp/tzdata-version.txt).tgz" \
        | tar -xz --strip-components=1 -C /tmp/timezonedb \
    && cd /tmp/timezonedb \
    && phpize \
    && ./configure \
    && make -j"$(nproc)" \
    && make install \
    && docker-php-ext-enable timezonedb \
    && cd / \
    && apk del .pecl-deps \
    && rm -rf /tmp/timezonedb /tmp/tzdata-version.txt

# Fail the build rather than hand over an image that is quietly wrong. Without this the pin could
# silently fail to load, every check inside would skip, and a skip looks exactly like a pass.
COPY resources/tzdata-version.txt /tmp/expected-tzdata
RUN EXPECTED="$(cat /tmp/expected-tzdata)"; \
    ACTUAL="$(php -r 'echo timezone_version_get();')"; \
    if [ "$ACTUAL" != "$EXPECTED" ]; then \
        echo "timezonedb did not take: PHP reports '$ACTUAL', expected '$EXPECTED'." >&2; \
        exit 1; \
    fi; \
    echo "tzdata $ACTUAL"; \
    rm /tmp/expected-tzdata

# The stock image caps memory at 128M, which the suite exceeds while booting Testbench, and leaves
# date.timezone unset. CI sets both through setup-php; without them the container would disagree
# with CI about the two settings most likely to change a result.
RUN { \
        echo 'memory_limit = -1'; \
        echo 'date.timezone = UTC'; \
    } > "$PHP_INI_DIR/conf.d/zz-chrono.ini"

# The mounted tree belongs to whoever checked it out, which is never this container's user. Git
# refuses such a repository outright — "detected dubious ownership" — and Composer shells out to git,
# so the failure surfaces as a resolution error with no mention of ownership. The image exists to
# work on mounted trees; there is no tree here it should be suspicious of.
RUN git config --global --add safe.directory '*'

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_NO_INTERACTION=1 \
    COMPOSER_PROCESS_TIMEOUT=0

WORKDIR /app

CMD ["php", "-a"]
