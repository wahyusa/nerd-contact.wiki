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

Since you already have laravel installed using composer you can just run [composer scripts](https://github.com/wahyusa/nerd-contact/blob/fe92acceb5a66ad2e18f40d845a8274fbeef3739/composer.json#L40C4-L55C11) that available for Laravel initial setup like creating `env` file, generate application key `artisan:key` and database file below

### Creating initial `.env` file

```
composer run post-root-package-install
```

### Creating initial aplication key `artisan:key` and `database.sqlite`

```
composer run post-create-project-cmd
```

**Important for GitHub Codespace**: Update your `.env` file to use the correct Codespace URLs:

You can do this automatically with this command:

```bash
# Auto-configure Codespace URLs
sed -i "s|APP_URL=.*|APP_URL=https://${CODESPACE_NAME}-8000.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}|" .env
echo "VITE_DEV_SERVER_URL=https://${CODESPACE_NAME}-5173.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}" >> .env
```

Or manually edit `.env` file and update these values:

```bash
APP_URL=https://YOUR_CODESPACE_NAME-8000.app.github.dev
VITE_DEV_SERVER_URL=https://YOUR_CODESPACE_NAME-5173.app.github.dev
```

For example, if your codespace name is `example-blabla-random123`:

```bash
APP_URL=https://example-blabla-random123-8000.app.github.dev
VITE_DEV_SERVER_URL=https://example-blabla-random123-5173.app.github.dev
```

This ensures Laravel and Vite generate correct URLs for your Codespace environment.

### 7. Setup Initial Database

```bash
# Run database migrations
php artisan migrate

# Seed database with sample data
php artisan db:seed
```

### 8. Install Frontend Dependencies

```bash
# Install Node.js packages
npm install

# Build frontend assets
npm run build
```

### 9. Configure Laravel for Codespace

**Important**: Configure Laravel to work properly with Codespace's proxy system:

```bash
# Clear any existing configuration cache
php artisan config:clear
```

Add proxy trust configuration and URL forcing for Codespace environment. The project is already configured with:

- **Proxy Trust**: `bootstrap/app.php` trusts all proxies for Codespace
- **URL Forcing**: `AppServiceProvider.php` forces correct HTTPS URLs when in Codespace
- **Vite Configuration**: `vite.config.ts` auto-detects Codespace and configures CORS/HMR

### 10. Generate Route Configuration

```bash
# Generate Ziggy routes for frontend
php artisan ziggy:generate
```

### 11. Start Development Servers

Using composer script to run both Laravel backend and Vue frontend with one command

`composer run dev`

Or as normal one by one, for Laravel backend

```bash
# Start Laravel server (accessible in Codespace)
php artisan serve --host=0.0.0.0 --port=8000
```

Then for Vue via Vite frontend

`npm run dev`

Your Laravel 12 application should now be running and accessible at the Codespace URL on port 8000!
While the Vite frontend assets running on port 5173.

**NOTE** If there is still problem with cors/ssl/tls consider open the port visibility to **Public**

### Development Workflow in Codespace

0. **Composer script**: 
   ```bash
    composer run dev
   ```

Or

1. **Terminal 1**: Run the Laravel server
    ```bash
    php artisan serve --host=0.0.0.0 --port=8000
    ```
2. **Terminal 2**: Run Vite dev server for hot reloading
    ```bash
    npm run dev
    ```

Your application will be available at:

- **Laravel App**: `https://your-codespace-8000.app.github.dev/`
- **Vite Dev Server**: `https://your-codespace-5173.app.github.dev/` (for assets)

**Note**: The `vite.config.ts` is automatically configured to:

- Detect Codespace environment and use correct URLs
- Handle CORS between Laravel (port 8000) and Vite (port 5173) domains
- Configure HMR for live reloading in Codespace

### Verification

After setup, you should have:

- ✅ PHP 8.3.23 with all required extensions
- ✅ Composer 2.8.9+
- ✅ Laravel 12 framework installed
- ✅ SQLite database with sample data (100 contacts, zodiac signs)
- ✅ Vue.js + Inertia.js frontend built
- ✅ Development server running
- ✅ Correct Codespace URLs configured
- ✅ Proxy trust and URL forcing configured
- ✅ CORS and HMR working properly

### Key Configuration Files

The following files are automatically configured for Codespace:

- **`vite.config.ts`**: Auto-detects Codespace, configures CORS, HMR, and proper URLs
- **`bootstrap/app.php`**: Trusts proxies for correct URL detection
- **`app/Providers/AppServiceProvider.php`**: Forces HTTPS and correct URLs in Codespace

# FAQ

## Why Re-install PHP ?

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
