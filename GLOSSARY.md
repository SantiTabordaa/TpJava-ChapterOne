# Chapter One

Plataforma web orientada a lectores para descubrir libros, gestionar lecturas y reseñas, y participar en comunidades de lectura.

## Roles de usuario

**Invitado**:
Persona no autenticada que puede explorar el catálogo y consultar información pública sin realizar acciones de participación.
_Avoid_: Anónimo, visitante, guest

**Lector**:
Usuario autenticado estándar que puede gestionar su lista de lectura, publicar reseñas y participar en un **Club**.
_Avoid_: Usuario común, user, cliente

**Administrador**:
Usuario con permisos globales sobre toda la plataforma, independientemente de un **Club** particular.
_Avoid_: Admin a secas, superusuario

## Clubes y membresía

**Club**:
Comunidad temática de lectura encabezada por un **Administrador de club**. Puede ser público (ingreso directo) o privado (ingreso sujeto a aprobación de una **Solicitud de ingreso**).
_Avoid_: Grupo de lectura, comunidad

**Administrador de club**:
Usuario responsable de gestionar un **Club** específico y evaluar sus **Solicitudes de ingreso**, distinto del **Administrador** global de la plataforma.
_Avoid_: Dueño, creador, admin del club

**Solicitud de ingreso**:
Petición de un usuario autenticado para incorporarse a un **Club**, con estado `Pendiente`, `Aceptado` o `Rechazado`. En estado `Aceptado`, acredita su condición de **Miembro**.
_Avoid_: Pedido, inscripción, postulación

**Miembro**:
Usuario que pertenece a un **Club**, ya sea por ser su **Administrador de club** o por contar con una **Solicitud de ingreso** en estado `Aceptado`.
_Avoid_: Integrante, socio, participante
