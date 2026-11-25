# CrudsCorte2

Aplicación Laravel para administrar insumos, proveedores, compras y movimientos de kardex.

## Requisitos

- PHP 8.3 o superior con las extensiones `pdo_mysql`, `pdo_sqlite`, `mbstring`, `openssl`, `fileinfo` y `dom`.
- Composer 2.
- Node.js y npm.

## Base de datos MySQL con XAMPP en Windows

1. Instala XAMPP e inicia **MySQL** desde el XAMPP Control Panel. No es necesario iniciar Apache: Laravel servirá la aplicación con Artisan.
2. Abre `http://localhost/phpmyadmin`, selecciona **SQL** y crea una base de datos:

```sql
CREATE DATABASE crudscorte2 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

3. En PowerShell, desde la carpeta del repositorio, instala las dependencias y crea el archivo local de configuración:

```powershell
composer install
Copy-Item .env.example .env
notepad .env
```

En `.env`, configura la conexión local de XAMPP (si asignaste una contraseña a `root`, úsala en `DB_PASSWORD`):

```dotenv
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=crudscorte2
DB_USERNAME=root
DB_PASSWORD=
```

4. Comprueba que la versión de PHP que usa PowerShell sea 8.3 o superior y que tenga habilitada la extensión `pdo_mysql` (`php -v` y `php -m`). Si `php` apunta a otra instalación, agrega la carpeta `php` de XAMPP al `PATH` o usa una instalación compatible de PHP.
5. Genera la clave de la aplicación, crea las tablas y datos iniciales, compila los recursos y arranca el servidor:

```powershell
php artisan key:generate
php artisan config:clear
php artisan migrate --seed
npm install
npm run build
php artisan serve
```

Abre `http://127.0.0.1:8000/register` para crear una cuenta. Las cuentas nuevas tienen permisos de consulta. Para dar permisos de administrador a una cuenta:

```powershell
php artisan tinker
```

```php
App\Models\User::where('email', 'tu-correo@example.com')->firstOrFail()->assignRole('admin');
```

No agregues `.env` al control de versiones; contiene la clave local de la aplicación.

Si ya tenías una base de datos y no aparecen los módulos en el panel, ejecuta:

```powershell
php artisan db:seed
```

### Usar SQLite en lugar de XAMPP

Si prefieres no usar MySQL, cambia `DB_CONNECTION=mysql` por `DB_CONNECTION=sqlite` en `.env` y ejecuta estos comandos antes de las migraciones:

```powershell
New-Item -ItemType File -Path database\database.sqlite -Force
php artisan config:clear
php artisan migrate --seed
```

## Pruebas

```powershell
php artisan test
```
