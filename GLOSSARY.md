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
Usuario con permisos globales sobre toda la plataforma, incluida la moderación de contenido denunciado, independientemente de un **Club** particular.
_Avoid_: Admin a secas, superusuario, moderador

## Clubes y membresía

**Club**:
Comunidad temática de lectura encabezada por un **Administrador de club**. En un club público todo su contenido (incluidos posteos y lecturas) es visible y el ingreso como **Miembro** es directo; en un club privado el contenido interno es exclusivo de sus **Miembros** y **Administradores**, y el ingreso requiere aprobación de una **Solicitud de ingreso**. En ambos casos, crear posteos exige ser **Miembro**.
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

## Reseñas y moderación

**Reseña**:
Opinión y puntaje que un **Lector** publica sobre un libro a partir de su lectura; solo su autor puede editarla, mientras que un **Administrador** puede eliminarla ante moderación.
_Avoid_: Comentario, crítica, calificación

**Denuncia**:
Reporte interno de un **Lector** sobre contenido de otro usuario (como una **Reseña**) para evaluación por un **Administrador**; su estado y motivo solo son visibles para moderación.
_Avoid_: Reporte, queja, reclamo

## Catálogo bibliográfico

**Libro**:
Obra bibliográfica registrada en el catálogo, asociada a uno o más **Autores** y **Géneros**, y opcionalmente a una **Saga** mediante un número de tomo.
_Avoid_: Ejemplar, título (como entidad), obra

**Autor**:
Persona creadora de uno o más **Libros** del catálogo, con datos biográficos y fotografía.
_Avoid_: Escritor, creador

**Género**:
Categoría literaria que clasifica a los **Libros** (relación muchos a muchos) y define la temática principal de un **Club**.
_Avoid_: Categoría, etiqueta, tag, temática (como entidad)

**Saga**:
Serie o colección ordenada que agrupa **Libros** relacionados identificados por número de tomo (`nroTomo`).
_Avoid_: Serie, colección, trilogía

**Valoración**:
Promedio derivado de los puntajes de las **Reseñas** de un **Libro**; se calcula dinámicamente en aplicación y no se almacena como columna en la base de datos.
_Avoid_: Rating, puntuación promedio, estrellas

## Lecturas y reseñas

**Lectura**:
Registro del seguimiento personal que un usuario autenticado lleva sobre un **Libro**, con estado `quiero leer`, `leyendo` o `leido` y fechas de inicio y fin.
_Avoid_: Progreso, estado de lectura, lista (como entidad)

**Reseña**:
Opinión escrita y puntaje numérico asociados uno a uno a una **Lectura**; puede recibir una **Denuncia**.
_Avoid_: Review, crítica, comentario (sobre un libro)

## Actividad de club y moderación

**Libro del mes**:
**Libro** elegido para la lectura grupal de un **Club** durante un período `YYYY-MM`; debe pertenecer al **Género** del club.
_Avoid_: Lectura actual, libro activo

**Historial de club**:
Registro cronológico de los **Libros del mes** seleccionados por un **Club** en cada período `YYYY-MM`.
_Avoid_: Cronograma, agenda de lecturas

**Posteo de club**:
Publicación realizada por un **Miembro** en el muro de debate de un **Club**; admite edición y puede recibir una **Denuncia**.
_Avoid_: Post, mensaje, hilo, publicación del muro

**Denuncia**:
Reporte de contenido inapropiado registrado sobre una **Reseña** o un **Posteo de club** (marca booleana y motivo textual) para moderación.
_Avoid_: Reporte, flag, reclamo
