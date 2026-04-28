<h1 align="center"> Laravel CRUD Lab</h1>

<p align="center">
  <a href="https://laravel.com/docs/13.x"> <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" /> </a>
  <a href="https://www.php.net/">  <img src="https://img.shields.io/badge/PHP-8.0+-777BB4?style=for-the-badge&logo=php&logoColor=white" /> </a>
  <a href="https://www.mysql.com/">  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" /> </a>
  <a href="https://getcomposer.org/">  <img src="https://img.shields.io/badge/Composer-Dependency_Manager-885630?style=for-the-badge&logo=composer&logoColor=white" /> </a>
  <a href="https://getbootstrap.com/">  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" /> </a>
  <a href="https://nodejs.org/en">  <img src="https://img.shields.io/badge/Node.js-NPM-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" /> </a>
  <a href="https://code.visualstudio.com/">  <img src="https://img.shields.io/badge/VS_Code-Editor-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" /> </a>
  <a>  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" /> </a>
</p>

<p align="center">
  Implementación de un sistema <strong>CRUD (Create, Read, Update, Delete en siguiendo el patrón MVC y utilizando herramientas modernas del ecosistema PHP.
</p>

---

## Objetivo del Laboratorio

Desarrollar un CRUD completo en Laravel que permita gestionar productos, aplicando el patrón **Modelo–Vista–Controlador (MVC)**, utilizando migraciones, modelos, controladores, rutas y vistas.

---

## ¿Qué es un CRUD?

CRUD representa las cuatro operaciones básicas sobre datos:

| Operación  | Acción     | Ejemplo               |
| ---------- | ---------- | --------------------- |
| **Create** | Crear      | Registrar un producto |
| **Read**   | Leer       | Listar productos      |
| **Update** | Actualizar | Editar un producto    |
| **Delete** | Eliminar   | Borrar un producto    |

---

## Arquitectura MVC en Laravel

| Capa            | Carpeta                 | Función                 |
| --------------- | ----------------------- | ----------------------- |
| **Modelo**      | `app/Models/`           | Maneja la base de datos |
| **Vista**       | `resources/views/`      | Interfaz del usuario    |
| **Controlador** | `app/Http/Controllers/` | Lógica de la aplicación |

---

## Flujo del CRUD en Laravel

El flujo completo implementado fue:

1. Crear proyecto Laravel
2. Configurar `.env`
3. Crear modelo + migración
4. Ejecutar migraciones
5. Generar CRUD automáticamente
6. Configurar rutas
7. Probar operaciones

---

## Creación del Proyecto

```bash
composer global require laravel/installer
laravel new crud_ejemplo
cd crud_ejemplo
```

---

## Configuración del Entorno

```bash
php artisan key:generate
```

Editar `.env`:

```env
DB_DATABASE=crud_laravel
DB_USERNAME=root
DB_PASSWORD=
```

---

## Limpieza de Configuración

```bash
php artisan config:clear
php artisan cache:clear
php artisan config:cache
```

---

## Creación del Modelo + Migración

```bash
php artisan make:model Product -m
```

### Estructura de la tabla

```php
$table->id();
$table->string('description');
$table->double('price',8,2);
$table->integer('stock');
$table->timestamps();
```

---

## Migraciones

```bash
php artisan migrate
```

### Comandos importantes

```bash
php artisan migrate
php artisan migrate:rollback
php artisan migrate:fresh
php artisan migrate:status
```

---

## Generación Automática del CRUD

Se utilizó el paquete:

```bash
composer require ibex/crud-generator --dev
```

### Publicar configuración

```bash
php artisan vendor:publish --tag=crud
```

### Generar CRUD

```bash
php artisan make:crud products
```

### ¿Qué genera?

* Modelo
* Controlador
* Vistas
* Rutas
* Formularios

---

## Rutas CRUD

```php
use App\Http\Controllers\ProductController;

Route::resource('products', ProductController::class);
```

### Endpoints generados

| Método | Ruta                | Acción  |
| ------ | ------------------- | ------- |
| GET    | /products           | index   |
| GET    | /products/create    | create  |
| POST   | /products           | store   |
| GET    | /products/{id}      | show    |
| GET    | /products/{id}/edit | edit    |
| PUT    | /products/{id}      | update  |
| DELETE | /products/{id}      | destroy |

---

## Ejecución del Proyecto

```bash
composer install
npm install
npm run dev
php artisan serve
```

---

## Seguridad: $fillable

```php
protected $fillable = [
    'description',
    'price',
    'stock'
];
```

### ¿Por qué es importante?

Evita vulnerabilidades de **asignación masiva**, permitiendo solo campos seguros.

---

## Problemas Comunes

| Problema                     | Solución                            |
| ---------------------------- | ----------------------------------- |
| Error de longitud de cadenas | `Schema::defaultStringLength(191);` |
| Cambios no reflejados        | `composer dump-autoload`            |
| Error con Vite               | Verificar `resources/sass/app.scss` |
| Problema conexión BD         | Revisar `.env`                      |

---

## Resultado

El sistema permite:

* Crear productos
* Listarlos
* Editarlos
* Eliminarlos

Todo bajo una estructura organizada y escalable.
<img width="1345" height="257" alt="Captura de pantalla 2026-04-28 180357" src="https://github.com/user-attachments/assets/e8c5cd79-a37e-4966-875b-3c33cfffce94" />
<img width="1339" height="428" alt="image" src="https://github.com/user-attachments/assets/d9035a9d-9c2f-4e0b-8032-bf0fade24642" />

---

## Referencias

* Documentación oficial de Laravel
* Composer
* Bootstrap

---

<div align="center">

### Información

| Campo      | Detalle                    |
| ---------- | -------------------------- |
| Nombre     | Aaron Ortiz                |
| Curso      | Desarrollo de Software VII |
| Instructor | Ing. Irina Fong            |

---

**Laboratorio — CRUD en Laravel | Patrón MVC**

</div>
