FROM php:8.3-fpm-bookworm

# Install extension
RUN apt-get update \
    && apt-get install -y zlib1g-dev vim libzip-dev libpng-dev unzip procps libpq-dev \
    && docker-php-ext-install zip pdo_pgsql gd

# Install composer
ENV COMPOSER_HOME /composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer