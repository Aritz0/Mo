<div align="center">

# 🚀 Mo

**Proyecto web desarrollado con Laravel · 2º DAW**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

[Instalación](#-instalación) • [Tecnologías](#️-tecnologías) • [Autor](#-autor)

</div>

---

## ⚙️ Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Aritz0/Mo.git
cd Mo
```

### 2. Instalar dependencias

```bash
composer install

# Opcional: compilar assets
npm install
npm run build
```

### 3. Configurar el entorno

```bash
cp .env.example .env
php artisan key:generate
```

> 💡 En el CMD de Windows usa `copy .env.example .env`.

### 4. Configurar la base de datos

Crea una base de datos llamada `mo` y edita el archivo `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mo
DB_USERNAME=root
DB_PASSWORD=root
```

> ⚠️ Ajusta el usuario y la contraseña a los de tu servidor local.

### 5. Ejecutar las migraciones

```bash
php artisan migrate
```

### 6. Arrancar el servidor

```bash
php artisan serve
```

La aplicación estará en **http://localhost:8000**.

> Con Apache de UniServerZ, accede a `http://localhost/Mo/public`.

## 🛠️ Tecnologías

- **Backend:** Laravel, PHP
- **Base de datos:** MySQL / MariaDB
- **Control de versiones:** Git y GitHub

## 👤 Autor

**Aritz0** · [Perfil de GitHub](https://github.com/Aritz0)

---

<div align="center">

Hecho con ❤️ como proyecto de 2º DAW

</div>
