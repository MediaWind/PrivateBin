FROM php:8.4-apache

LABEL org.opencontainers.image.source="https://github.com/MediaWind/PrivateBin"
LABEL org.opencontainers.image.description="A minimalist, open source online pastebin where the server has zero knowledge of pasted data. Data is encrypted/decrypted in the browser using 256 bits AES."

# Update system
RUN apt-get update && apt-get upgrade -y

# Global requirement
RUN apt-get install -y nano wget

# OPcache install
RUN docker-php-ext-install -j$(nproc) opcache

# intl install
RUN apt-get install -y libicu-dev
RUN docker-php-ext-install -j$(nproc) intl

# pcntl install
RUN docker-php-ext-install -j$(nproc) pcntl

# XDebug install
RUN pecl install xdebug && docker-php-ext-enable xdebug

# zip install
RUN apt-get install -y libzip-dev unzip
RUN pecl install zip && docker-php-ext-enable zip

# APCu install
RUN pecl install apcu && docker-php-ext-enable apcu

# Clean up
RUN apt autoremove

# Apache setup and PHP
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# Copy project file and install
WORKDIR /var/www/html

COPY ./ ./
