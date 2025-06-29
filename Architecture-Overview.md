# Architecture Overview

La arquitectura de este proyecto se basa en dos principios fundamentales diseñados para maximizar la mantenibilidad, testabilidad y flexibilidad a largo plazo.

## 1. Arquitectura Hexagonal (Puertos y Adaptadores)

El sistema está dividido en un **Núcleo** aislado y **Adaptadores** externos.

* **El Núcleo (`internal/core`)**: Contiene la lógica pura y las reglas de negocio. Es el corazón de la aplicación y no tiene conocimiento de tecnologías externas como bases de datos o APIs web. Para comunicarse, define **Puertos**, que son interfaces de Go que actúan como contratos. Por ejemplo, define una interfaz `TweetRepository` que dice "necesito una forma de guardar un tweet", sin saber cómo se guardará.

* **Los Adaptadores (`internal/adapters`)**: Son las implementaciones concretas de esos puertos.
    * **Adaptadores de Entrada (Driving)**: Invocan la lógica del núcleo. Nuestra API HTTP (construida con Gin) es un adaptador de entrada que traduce peticiones web en llamadas a los servicios del núcleo.
    * **Adaptadores de Salida (Driven)**: Son la tecnología real que implementa los puertos del núcleo. Nuestro `PostgresRepository` es un adaptador que cumple el contrato `TweetRepository` usando una base de datos PostgreSQL.

**Ventaja Principal**: Podemos cambiar de PostgreSQL a otra base de datos simplemente creando un nuevo adaptador, sin modificar el núcleo de la aplicación.

### Diagrama de Alto Nivel

```
+----------+      +------------------+      +------------------+
| Clientes |----->|  Adaptador HTTP  |----->|     Servicios    |
+----------+      |      (Gin)       |      |  (Casos de Uso)  |
                  +------------------+      +--------+---------+
                                                     | (define)
                                                     v
                                            +------------------+
                                            |      Puertos     |
                                            |   (Interfaces)   |
                                            +--------+---------+
                                                     | (implementan)
+------------------+      +------------------+       |       +-----------------+
|     Repositorio  |<----|  Repositorio     |<------+------>|   Repositorio   |
|   (PostgreSQL)   |     |      (Caché)     |               |      (Mock)     |
+------------------+      +------------------+               +-----------------+
```

## 2. Optimización para Lectura: Fan-out on Write

Dado que leer timelines es la operación más frecuente en una red social, la arquitectura está optimizada para ello.

* **Escritura (Publicar Tweet)**: Cuando un usuario publica un tweet, el sistema realiza el trabajo pesado: identifica a todos sus seguidores y copia una referencia a ese nuevo tweet en el timeline pre-calculado de cada uno.
* **Lectura (Ver Timeline)**: La operación se vuelve extremadamente rápida y barata. En lugar de calcular qué mostrar con complejos `JOINs`, simplemente se hace un `SELECT` directo de la tabla de timelines pre-calculada del usuario.

Esta estrategia asegura que la aplicación pueda escalar para servir a millones de usuarios con tiempos de respuesta muy bajos en la lectura de timelines.