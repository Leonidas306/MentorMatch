# Plantilla de Entrega — Revisión 2 (26 de noviembre de 2026)

* **Proyecto:** 06 — MentorMatch (Red de asesorías e intercambio de habilidades), enfocado en regularización escolar
* **Equipo e integrantes (Equipo 5):**
  1. Juan Leonardo Rivera Morales (Configuración base y documentación)
  2. Jose Angel Martinez Ramirez (SQLite y repositorio PDO)
  3. David Aram Patlan Castro (Registro, layout y panel del mentor)
  4. Cesar Cutberto Hortelano Jimenez(Catálogo y filtros)
  5. Lincy Yuliana Ramirez Ramirez (Perfil, solicitudes y agenda)
* **Revisión / fecha:** Revisión 2 · Jueves 26 de noviembre de 2026 (35 puntos)
* **Repositorio GitHub:** "https://github.com/Leonidas306/MentorMatch.git"
* **Rama de integración:** `develop`

---

## 1. Objetivo de esta entrega

Guardar de forma persistente mentores, materias, horarios, solicitudes, sesiones y reseñas en SQLite, y terminar el flujo principal de punta a punta: solicitar, aceptar o rechazar, cancelar y completar una asesoría, con validaciones de fechas, conflictos de horario y permisos.

---

## 2. Funcionalidades implementadas

| Historia| Qué hace | Responsable | Rama feature | |  |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HU-00| Avisos, protección de rutas, migración de la base y documentación | Leonardo | `feature/e2-config-y-documentacion` 
| HU-04, HU-07| Esquema, semilla, escrituras PDO, estados, conflictos y reseñas | Pepe | `feature/e2-persistencia-y-reglas`
| HU-02, HU-06| Registro, navegación y panel del mentor | David Aram | `feature/e2-registro-y-panel-mentor`
| HU-01| Catálogo con filtros combinados y formularios dinámicos | Cutberto | `feature/e2-filtros-y-catalogo` 
| HU-03, HU-04, HU-05| Solicitud real, agenda y cambios de estado | Yuliana | `feature/e2-solicitudes-y-agenda` 

---

## 3. Instrucciones para ejecutar

1. **Requisitos:** PHP 8.x con `pdo_sqlite` y navegador con internet.
2. **Clonar:** `git clone <URL>`, `cd mentormatch`, `git checkout develop`.
3. **Variables o secretos:** no se requieren.
4. **SQLite:** se crea sola en `storage/` a partir de `database/schema.sql` y `database/seed.sql`.
5. **Servidor:** `php -S 127.0.0.1:8000 -t public`.

---

## 4. Modelo de datos y cambios en esta revisión

* Columnas nuevas en `usuarios`: `nivel_educativo`, `nivel_otro`, `telefono`, `tarifa_hora`.
* Tabla nueva `reseñas`; el promedio del mentor se calcula en lugar de guardarse.
* **Escrituras:** registro, perfil, materias, horarios, solicitudes, sesiones y reseñas.
* **Lecturas:** catálogo filtrado, perfil, agenda y estadísticas.
* Detalle en `docs/HISTORIAS_Y_MODELO.md`.

### Enriquecimiento funcional propio (en lugar de API externa)

No se usa API externa: la ficha marca las invitaciones por correo como opcionales y acepta confirmaciones dentro de la aplicación. La lógica propia es: detección de traslapes de horario para ambos participantes, rechazo automático de pendientes que chocan, regla de ciudad para clases presenciales y promedio y distribución de reseñas.

---

## 5. Evidencia de pruebas manuales

Antes de empezar: borrar `storage/mentormatch.sqlite` y levantar el servidor.

| ID | Acción | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Como Rosalinda, en `perfil.php?id=1` elegir el bloque del **Lunes**, dejar la fecha sugerida, escribir un tema y enviar | Aviso "Solicitud enviada…"; aparece como *Pendiente* en Mi Agenda |  Aviso "Solicitud enviada…"; aparece como *Pendiente* en Mi Agenda | ![alt text](image-3.png) | Implementado |
| T-02 | Detener el servidor (Ctrl+C), levantarlo de nuevo, entrar como Rosalinda y abrir Mi Agenda | La solicitud de T-01 sigue ahí | La solicitud de T-01 sigue ahí | ![alt text](image-4.png) | Implementado |
| T-03 **(negativa, permisos)** | Entrar como Rosalinda y abrir `panel.php` | Redirige al inicio: "El panel es solo para mentores…" | Redirige al inicio: "El panel es solo para mentores…" | ![alt text](image-6.png) |  Implementado  |
| T-04 | Como Jose Angel, aceptar la solicitud de T-01 | "Solicitud aceptada. La sesión quedó programada." | "Solicitud aceptada. La sesión quedó programada." | ![alt text](image-7.png) | Implementada |
| T-05 **(negativa, doble reserva)** | Como Leonardo (`Leonardo1999@gmail.com`), pedir a Jose Angel el mismo Lunes y la misma fecha | "El mentor ya tiene una sesión aceptada el … que choca con ese horario…" | "El mentor ya tiene una sesion aceptada en este horario" | ![alt text](image-8.png) | Implementado |
| T-06 **(negativa, fecha pasada)** | Como Rosalinda, pedir el bloque del Viernes escribiendo la fecha de ayer (si el navegador bloquea la fecha, capturar ese bloqueo) | No se guarda; el servidor responde "No se aceptan fechas anteriores a hoy…" | "Directamente aparecen bloquedadas las fechas pasadas" | ![alt text](image-9.png) | Implementado |
| T-07 | Como Rosalinda, pedir el bloque del **Jueves**; como Jose Angel, rechazarlo | Estado *Rechazada*; "El horario quedó libre…" | "✓ Solicitud rechazada. El horario quedó libre para otras solicitudes." | ![alt text](image-10.png) | Implementado |
| T-08 **(negativa, horario)** | Como Jose Angel, en Mi Panel agregar Domingo 10:00–11:00 y después Domingo 10:30–11:30 | El primero se publica; el segundo muestra "Ese bloque se traslapa…" | "⚠️ Ese bloque se traslapa con otro horario que ya publicaste ese día." | ![alt text](image-11.png) | Implementado |
| T-09 | Como Jose Angel, marcar como completada la sesión del 23-nov; como Rosalinda, dejar una reseña | La sesión pasa a Historial y la reseña aparece en el perfil |La sesión pasa a Historial y la reseña aparece en el perfil  | ![alt text](image-12.png) | Implementado |

---

## 6. GitHub: enlaces

| Elemento | Enlace |
| :--- | :--- |
| Rama `develop` | https://github.com/Leonidas306/MentorMatch/tree/develop |
| PR 1 a 5 | https://github.com/Leonidas306/MentorMatch/pulls?q=is%3Apr+state%3Aclosed |
| Issues | https://github.com/Leonidas306/MentorMatch/issues |
| Commits principales | https://github.com/Leonidas306/MentorMatch/commits/develop/ |
| Release | Aplica hasta el entregable 3|

---

## 7. Problemas conocidos, pendientes y riesgos

* Una solicitud pendiente **de hoy cuya hora ya pasó** todavía puede aceptarse: `responder_solicitud()` compara la fecha, pero no la hora. Pendiente de corregir.
* Los datos semilla tienen fechas fijas: las solicitudes pendientes de ejemplo del 24-nov ya no pueden aceptarse.
* Tailwind se carga con el Play CDN (solo desarrollo) y requiere internet.
* No hay notificaciones por correo ni recuperación de contraseña.
* Pendiente para la Revisión 3: matriz final de ocho pruebas, `release/1.0.0` y etiqueta `v1.0.0`.

---

## 8. Participación por integrante

| Integrante | Tarea | Commit(s) | Evidencia (PR / captura) | PR que revisó |
| :--- | :--- | :--- | :--- | :--- |
| Leonardo | Base y documentación | ![alt text](image-23.png) | ![alt text](image-17.png) | Pepe |
| Pepe | Datos y reglas | ![alt text](image-20.png) | ![alt text](image-18.png)| David Aram |
| David Aram | Registro y panel | ![alt text](image-27.png) | ![alt text](image-14.png) | Cutberto |
| Cutberto | Catálogo y filtros | ![alt text](image-25.png) ![alt text](image-26.png) | ![alt text](image-19.png) | Yuliana |
| Yuliana | Solicitudes y agenda | ![alt text](image-24.png) | ![alt text](image-15.png) | Leonardo |

---