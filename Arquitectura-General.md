# 🏥 Arquitectura General

## Estilo

Basado en Clean Architecture con separación clara de responsabilidades.

### Capas del sistema
* Domain: Entidades y reglas de negocio.
* Application: Casos de uso y coordinación.
* Infrastructure: Acceso a datos.
* Api: Punto de entrada HTTP.
* Otros: Validators, Contracts, Abstractions.

### Frontend

El frontend está implementado en Microblogging.Web y utiliza:

* Vite como bundler.
* JavaScript/TypeScript (configurado para ambos).
* nginx + Docker para el despliegue.

👉 [Ver detalle de la arquitectura en ARCHITECTURE.md](https://github.com/jvega-laf/microblogging/blob/main/ARCHITECTURE.md)