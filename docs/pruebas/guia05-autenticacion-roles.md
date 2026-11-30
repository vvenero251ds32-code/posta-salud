# Pruebas de autenticación y roles (Guía 05)

Fecha: 30/11/2026 · Responsable: Equipo de Desarrollo · Posta de Salud

| Caso | Descripción | Resultado | Observación |
|------|-------------|-----------|-------------|
| CP01 | Ingresar como admin con los datos correctos | OK | Inicio con «Administrador» y botón Salir |
| CP02 | Contraseña equivocada | OK | Muestra «Correo o contraseña incorrectos.» y conserva el correo |
| CP03 | Correo que no existe | OK | Muestra el mismo mensaje genérico del CP02 |
| CP04 | Enviar el formulario vacío | OK | Muestra dos mensajes de campo obligatorio |
| CP05 | Seis intentos fallidos seguidos | OK | Responde 429 Too Many Requests |
| CP06 | Sin sesión, abrir /pacientes | OK | Redirige a /login y, al ingresar, vuelve a /pacientes |
| CP07 | Con sesión, abrir /login | OK | Redirige al inicio |
| CP08 | Pulsar Salir y luego abrir /pacientes | OK | Cierra sesión y pide ingresar otra vez |
| CP09 | Recepción: registrar un paciente | OK | Se registra con aviso verde |
| CP10 | Recepción: abrir /personal-medico y /usuarios | OK | Responde 403 · Acceso denegado en ambas |
| CP11 | Recepción: ficha de paciente | OK | Muestra Editar, oculta botón Eliminar |
| CP12 | Médico: abrir /pacientes y una ficha | OK | Solo lectura sin Registrar, Editar ni Eliminar |
| CP13 | Médico: escribir /pacientes/create | OK | Responde 403 · Acceso denegado |
| CP14 | Admin: eliminar un paciente sin citas | OK | Se elimina con aviso |
| CP15 | Admin: crear usuario con clave de 3 caracteres | OK | Valida «La contraseña debe tener al menos 8 caracteres.» |
| CP16 | Admin: crear usuario y entrar con él | OK | Ingresa y ve solo las opciones de su rol |
| CP17 | Admin: editar un usuario sin escribir clave | OK | Conserva la contraseña anterior |
| CP18 | Admin: cambiar su propio rol o eliminarse | OK | Error «No puedes cambiar tu propio rol.» y sin botón Eliminar |
| CP19 | route:list -v --path=pacientes | OK | Muestra RolMiddleware con los roles de la matriz |