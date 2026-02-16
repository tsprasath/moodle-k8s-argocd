FROM php:8.1-fpm

# Moodle required PHP extensions
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      libicu-dev libzip-dev libpng-dev libjpeg62-turbo-dev libfreetype6-dev \
      libxml2-dev libpq-dev \
      curl ca-certificates \
 && docker-php-ext-configure gd --with-freetype --with-jpeg \
 && docker-php-ext-install -j"$(nproc)" intl zip gd opcache pdo_pgsql pgsql soap \
 && rm -rf /var/lib/apt/lists/*

# Basic PHP tuning for Moodle
RUN { \
    echo 'memory_limit=512M'; \
    echo 'upload_max_filesize=50M'; \
    echo 'post_max_size=50M'; \
    echo 'max_input_vars=5000'; \
  } > /usr/local/etc/php/conf.d/moodle.ini
