# Getting Started Guide

Esta guía contiene los prerrequisitos, el stack tecnológico y las instrucciones para ejecutar la aplicación en sus diferentes entornos.

## 🛠️ Tech Stack (Tecnologías Utilizadas)

* **Lenguaje**: Go (v1.24+)
* **Framework Web**: Gin
* **Base de Datos**: PostgreSQL
* **Caché**: Redis
* **Contenerización**: Docker & Docker Compose
* **Documentación API**: Swaggo (Swagger/OpenAPI)

## ✅ Prerrequisitos

Asegúrate de tener instalado el siguiente software en tu máquina:

* **Go**: Versión 1.24 o superior.
* **Docker** y **Docker Compose**.
* **swag CLI**: `go install github.com/swaggo/swag/cmd/swag@latest`

---

## 🚀 Ejecución del Proyecto

### 1. Con Docker (Método Recomendado)

Este método levanta la aplicación completa con sus dependencias reales (PostgreSQL y Redis). Es la forma más fiel de simular un entorno de producción.

1.  **Clona el repositorio:**
    ```bash
    git clone [https://github.com/EstefiS/uala-challenge.git](https://github.com/EstefiS/uala-challenge.git)
    cd uala-challenge
    ```

2.  **Crea y levanta los contenedores:**
    Este comando construirá la imagen de la aplicación Go y levantará los tres servicios (`app`, `db`, `cache`). La primera vez, el servicio `db` ejecutará `schema.sql` para crear las tablas.
    ```bash
    docker-compose up --build
    ```

3.  ¡Listo! La API estará corriendo en `http://localhost:8080`.

### 2. Localmente (Modo `dev` con Mocks)

Este método ejecuta la aplicación directamente en tu máquina. No requiere Docker. Utiliza un **repositorio mock en memoria**, por lo que es extremadamente rápido para desarrollar y probar la lógica de negocio de forma aislada.

1.  Desde la raíz del proyecto, ejecuta:
    ```bash
    go run ./cmd/server/main.go
    ```
2.  La API estará corriendo en `http://localhost:8080` usando la base de datos simulada.