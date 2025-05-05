🚀 ****Escalabilidad y mejoras futuras****

**En la implementación actual:**

* Fan-out-on-read.
* Timeline se construye leyendo los tweets de los usuarios seguidos.

**Recomendaciones para escalar:**

1. **Separar lectura de escritura**

> * Endpoints de escritura generan eventos.
> * Lectura optimizada con datos precalculados (fan-out-on-write).

2. **Arquitectura basada en eventos**

> * Escribir en POST /tweet o POST /follow emite un evento.
> * Servicios suscriptores lo procesan (Ej: inserta en timeline).

3. **Notificaciones en tiempo real**

> * Usar SignalR o WebSocket para notificar al usuario.
> * Ej: nuevo tweet aparece sin refrescar la página.

4. **Escalado independiente**

> * Escalar más los servicios de lectura que los de escritura.