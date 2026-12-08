# Membresía de club modelada sobre Solicitud

La pertenencia de un usuario a un **Club** se representa mediante una **Solicitud de ingreso** en estado `Aceptado` (sin una tabla `miembros_club` separada), mientras que el **Administrador de club** es miembro por referencia directa en `Club`. Al unirse a un club público (`privado = false`), el backend crea directamente una **Solicitud de ingreso** en estado `Aceptado` con rol `miembro` y fecha de unión inmediata; en clubes privados (`privado = true`), la crea en estado `Pendiente` para aprobación.

## Considered Options

- **Tabla `miembros_club` separada**: separaría el historial de solicitudes de las membresías activas, pero exige migrar el esquema, los seeds y las consultas existentes (`contarIntegrantesAceptadosPorClub`, `AuthorizationService`) sin necesidad inmediata para el alcance del TP.

## Consequences

- Cualquier verificación de membresía (por ejemplo en posteos o detalle de club) debe considerar **Miembro** tanto al **Administrador de club** como a quien tenga una **Solicitud de ingreso** con `estado = 'Aceptado'`.
- Unirse a un club público crea o actualiza una fila en `solicitudes` directamente en `Aceptado`, y re-solicitar tras un `Rechazado` reutiliza la misma fila para evitar duplicados por par `(usuario, club)`.
