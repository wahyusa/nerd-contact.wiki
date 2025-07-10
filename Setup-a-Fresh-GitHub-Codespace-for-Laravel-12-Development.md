# Setup a Fresh GitHub Codespace for Laravel 12 Development

This guide assume you are using this tech stack

Laravel 12 Official Vue starter kit, which including:

- Vue JS 3 Composition API
- Inertia JS 2
- Tailwind CSS
- Shadcn Vue
- Database using SQLITE
- And developing in GitHub Codespace

If you are using different tech stack consider use this guide as general inspiration as I cannot guarantee it will work on other environment.

## Codespace Setup Guide (New Instance)

Remember this is intended for new Codespace Instance, if you alread completed this step you are ready to go as long as you are using the same Codespace instance though.

### 1. Install PHP 8.3 and Required Extensions

You may ask, "Is PHP already available in the command? why re-install?"

[See FAQ](#background)

```bash
# Update package list
sudo apt update

# Install PHP 8.3 and essential extensions for Laravel
sudo apt install -y php8.3 php8.3-cli php8.3-fpm php8.3-mysql php8.3-sqlite3 php8.3-xml php8.3-mbstring php8.3-curl php8.3-zip php8.3-gd php8.3-intl php8.3-bcmath php8.3-ctype php8.3-fileinfo php8.3-tokenizer
```

### 2. Configure PHP as Default

```bash
# Add PHP to PATH permanently
echo 'export PATH="/usr/bin:$PATH"' >> ~/.bashrc

# Reload bashrc
source ~/.bashrc

# Verify PHP installation
php --version
```

### 4. Install Composer

```bash
# Download and install Composer
curl -sS https://getcomposer.org/installer | php

# Move to global location
sudo mv composer.phar /usr/local/bin/composer
sudo chmod +x /usr/local/bin/composer

# Verify Composer installation
composer --version
```

### 5. Install Laravel Dependencies

Since you already have composer setup and ready you can just run composer command that available for Laravel initial setup like creating `env` file, generate application key `artisan:key` and database file.

TODO

## Background

### Why Re-install PHP ?

Default PHP installed on GitHub Codespace are problematic and I don't know why.

The default PHP binary when you firstly open in Codespace are this

`/home/codespace/.php/current/bin/php`

You can check it yourself by using this command

`which php`

Then try to do something like `php -v` then you will got something like this

```
php: /lib/x86_64-linux-gnu/libcrypto.so.1.1: version `OPENSSL_1_1_1' not found (required by php)
```

The best solution that come to my mind are just reinstalling new PHP version.
