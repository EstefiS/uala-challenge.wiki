# Component Breakdown

Esta página detalla la responsabilidad de cada paquete y directorio principal dentro del proyecto, en línea con la Arquitectura Hexagonal.

## `cmd/server/main.go`

Es el **punto de entrada** de la aplicación. Su única responsabilidad es la "inyección de dependencias":
1.  Cargar la configuración (a partir de variables de entorno).
2.  Decidir qué implementaciones de repositorios usar (el mock en memoria para `dev` o los reales de Postgres/Redis para `prod`).
3.  Crear las instancias de todos los componentes (repositorios, servicios, handlers).
4.  "Cablearlos" entre sí y arrancar el servidor web.

## `internal/core` (El Núcleo)

Contiene la lógica de negocio pura, sin dependencias de infraestructura.

* **`/domain`**: Las entidades y objetos de valor del negocio. Son las reglas más fundamentales.
    -   `tweet.go`: Define la struct `Tweet` y la regla de que no puede exceder los 280 caracteres.
    -   `user.go`: Define la struct `User`.
* **`/ports`**: Define todas las interfaces de Go que actúan como los "puertos" del hexágono. Estos son los contratos que el núcleo usa para comunicarse con el exterior.
* **`/services`**: Implementa los casos de uso de la aplicación. Orquesta las entidades del dominio para ejecutar la lógica de negocio. Por ejemplo, `TweetService` usa el `TweetRepository` (a través de su interfaz) para guardar un nuevo tweet.

## `internal/adapters` (Los Adaptadores)

Implementaciones concretas que conectan el núcleo con la tecnología.

### `/driving/http`

El adaptador que recibe órdenes del exterior y las pasa al núcleo.

* `gin_handler.go`: Define las rutas de la API usando Gin, maneja las peticiones HTTP, valida los datos de entrada (DTOs) y llama a los métodos de los servicios correspondientes.
* `models.go`: Contiene los DTOs (Data Transfer Objects) — structs usadas específicamente para validar y mapear los cuerpos de las peticiones y respuestas JSON.

### `/driven/repository`

Los adaptadores que implementan los puertos de datos que el núcleo necesita.

* `postgres_repository.go`: La implementación de los repositorios que se comunica con una base de datos **PostgreSQL**. Contiene todo el código SQL.
* `cache_repository.go`: Un adaptador especial que sigue el patrón **Decorator**. Envuelve al `PostgresRepository` para añadir una capa de caché con **Redis**. Intercepta las llamadas para leer de la caché primero o para invalidarla después de una escritura.
* `mock_repository.go`: Una implementación "falsa" de los repositorios que funciona **en memoria**. No usa base de datos ni caché real. Es crucial para el desarrollo local rápido y los tests unitarios.