🚀 ****Endpoints REST****

**Autenticación asumida:**

Header: X-User-Id: {Guid}

**Endpoints definidos:**

* POST /tweets – Publicar un tweet (máx 280 caracteres).
* POST /follow – Seguir a un usuario.
* POST /followable_users – Obtener usuarios no seguidos.
* GET /timeline – Obtener timeline del usuario autenticado.

**Posibles futuras extensiones:**

* POST /unfollow
* GET /user/{id}/tweets
* GET /followers/{id}