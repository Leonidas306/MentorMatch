# Entrega — Revisión 3 (3 de diciembre de 2026)

* **Proyecto:** 06 — MentorMatch (Red de asesorías e intercambio de habilidades), enfocado en regularización escolar
* **Equipo e integrantes (Equipo 5):**
  1. Juan Leonardo Rivera Morales (Configuración base y documentación)
  2. Jose Angel Martinez Ramirez (SQLite y repositorio PDO)
  3. David Aram Patlan Castro (Registro, layout y panel del mentor)
  4. Cesar Cutberto Hortelano Jimenez (Catálogo y filtros)
  5. Lincy Yuliana Ramirez Ramirez (Perfil, solicitudes y agenda)
* **Revisión / fecha:** Revisión 3 · Jueves 3 de diciembre de 2026 (40 puntos)
* **Repositorio GitHub:** https://github.com/Leonidas306/MentorMatch
* **Rama de integración:** `develop` / `master` (solo release final)
* **Versión final:** `v1.0.0` **[Pendiente: crear la etiqueta]**
* **URL de demostración:** no hay despliegue; se ejecuta localmente

---

## 1. Objetivo de esta entrega

Cerrar el MVP de MentorMatch: perfil de mentor, búsqueda por materia, publicación de horarios, solicitud, aceptación y cancelación de sesiones, y agenda personal con próximas sesiones e historial, con datos guardados en SQLite. Incluye pruebas de doble reserva y de acceso por usuario, el registro de incidencias, la instalación reproducible y el release `v1.0.0`.

---

## 2. Funcionalidades implementadas

| Historia / Issue | Qué hace | Responsable | Rama feature | PR | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HU-00 | Base del proyecto, avisos, protección de rutas, migración de la base y documentación | Leonardo | `feature/e1-config-y-documentacion`, `feature/e2-config-y-documentacion` | [#1](https://github.com/Leonidas306/MentorMatch/pull/1), [#9](https://github.com/Leonidas306/MentorMatch/pull/9) | Integrado en `develop` |
| HU-01 | Catálogo, búsqueda por materia y filtros combinados | Cutberto | `feature/catalogo-busqueda`, `feature/filtro-catalogo` | [#4](https://github.com/Leonidas306/MentorMatch/pull/4), [#12](https://github.com/Leonidas306/MentorMatch/pull/12) | Integrado; corrección I-04 sin subir |
| HU-02 | Registro por rol e inicio de sesión | David Aram | `feature/e1-auth-y-layout`, `feature/e2-registro-y-panel-mentor` | [#6](https://github.com/Leonidas306/MentorMatch/pull/6), [#11](https://github.com/Leonidas306/MentorMatch/pull/11) | Integrado; corrección I-03 sin subir |
| HU-03 | Perfil de mentor con materias, horarios y reseñas | Yuliana | `feature/e1-perfil-y-solicitud`, `feature/e2-solicitudes-y-agenda` | [#7](https://github.com/Leonidas306/MentorMatch/pull/7), [#10](https://github.com/Leonidas306/MentorMatch/pull/10) | Integrado |
| HU-04 | Solicitud de asesoría con validación de fechas y choques | Yuliana, Pepe | `feature/e2-solicitudes-y-agenda`, `feature/e2-persistencia-y-reglas` | [#10](https://github.com/Leonidas306/MentorMatch/pull/10), [#13](https://github.com/Leonidas306/MentorMatch/pull/13) | Integrado; corrección I-05 sin subir |
| HU-05 | Agenda personal: aceptar, rechazar, cancelar, completar e historial | Yuliana, Pepe | `feature/e2-solicitudes-y-agenda`, `feature/e2-persistencia-y-reglas` | [#10](https://github.com/Leonidas306/MentorMatch/pull/10), [#13](https://github.com/Leonidas306/MentorMatch/pull/13) | Integrado; corrección I-06 sin subir |
| HU-06 | Panel del mentor: perfil, materias y horarios | David Aram | `feature/e2-registro-y-panel-mentor` | [#11](https://github.com/Leonidas306/MentorMatch/pull/11) | Integrado |
| HU-07 | Reseñas verificadas de sesiones completadas | Pepe, David Aram, Yuliana | `feature/e2-persistencia-y-reglas`, `feature/e2-registro-y-panel-mentor`, `feature/e2-solicitudes-y-agenda` | [#10](https://github.com/Leonidas306/MentorMatch/pull/10), [#11](https://github.com/Leonidas306/MentorMatch/pull/11), [#13](https://github.com/Leonidas306/MentorMatch/pull/13) | Integrado |
| Revisión 3 | Retiro de la tarifa por hora y correcciones I-03 a I-08; el detalle por integrante está en la tabla siguiente | Todo el equipo | 12 ramas, ver tabla siguiente | **[Pendiente: PR #]** | Pendiente de subir |

**Reparto de los cambios de la Revisión 3** (cada rama sale de `develop` y se integra con su propio PR; el PR lo revisa y fusiona otro integrante):

| Integrante | Rama | Tipo | Qué cambia | Archivos | Commit | PR | Revisa |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Leonardo | `hotfix/token-csrf-arreglo` | Hotfix (I-08) | El token CSRF enviado como arreglo se rechaza sin error 500 | `src/bootstrap.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Pepe |
| Leonardo | `feature/e3-documentacion-final` | Feature | Documentación sin tarifa y registro de los ajustes | `README.md`, `README-CAMBIOS.md`, `docs/HISTORIAS_Y_MODELO.md` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Pepe |
| Leonardo | `docs/e3-entregable-3` | Documentación | Entregable 3 con evidencias | `docs/ENTREGABLE-3.md`, `docs/evidencias/` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Pepe |
| Pepe | `feature/quitar-tarifa-bd` | Feature | Se retira `tarifa_hora` del esquema, la semilla, las consultas y las pruebas | `database/schema.sql`, `database/seed.sql`, `src/repository.php`, `tests/smoke_test.py` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Cutberto |
| David Aram | `hotfix/boton-mostrar-contrasena` | Hotfix (I-03) | Corrige el botón de mostrar contraseña y los campos dinámicos del registro | `public/assets/app.js` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Leonardo |
| David Aram | `hotfix/encabezado-celular` | Hotfix (I-07) | El encabezado se acomoda en celular y "Salir" siempre se ve | `src/layout.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Leonardo |
| David Aram | `feature/quitar-tarifa-panel` | Feature | Se quita el campo de tarifa del panel del mentor | `public/panel.php`, `src/auth.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Leonardo |
| Cutberto | `feature/quitar-tarifa-catalogo` | Feature | Se quita la tarifa de las tarjetas del catálogo | `public/index.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Yuliana |
| Cutberto | `hotfix/busqueda-sin-acentos` | Hotfix (I-04) | La búsqueda ignora acentos y mayúsculas | `src/repository.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | Yuliana |
| Yuliana | `feature/quitar-tarifa-perfil` | Feature | Se quita la tarifa del perfil público | `public/perfil.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | David Aram |
| Yuliana | `hotfix/aceptar-horario-vencido` | Hotfix (I-05) | No se aceptan solicitudes cuyo horario ya inició | `src/repository.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | David Aram |
| Yuliana | `hotfix/cancelar-sesion-completada` | Hotfix (I-06) | No se cancelan sesiones ya completadas | `src/repository.php` | **[Pendiente: hash]** | **[Pendiente: PR #]** | David Aram |

---

## 3. Instrucciones para ejecutar

1. **Requisitos:** PHP 8.x con la extensión `pdo_sqlite` (`php -v`, `php -m`), Git y un navegador con internet (Tailwind y la fuente se cargan por CDN).
2. **Clonar:**

   ```bash
   git clone https://github.com/Leonidas306/MentorMatch.git
   cd MentorMatch
   git checkout v1.0.0
   ```

   La etiqueta `v1.0.0` estará disponible al cerrar el release.
3. **Variables o secretos:** no se requieren.
4. **SQLite:** se crea sola en `storage/mentormatch.sqlite` a partir de `database/schema.sql` y `database/seed.sql`. Para reiniciar los datos, detener el servidor y borrar ese archivo.
5. **Servidor:** `php -S 127.0.0.1:8000 -t public`
6. **Abrir:** `http://127.0.0.1:8000`

**Cuentas de demostración** (contraseña `demo1234`):

| Correo | Rol |
| :--- | :--- |
| `alejandro.morales@mentormatch.demo` | Mentor y estudiante |
| `valeria.rios@mentormatch.demo` | Mentora y estudiante |
| `diego.vazquez@mentormatch.demo` | Solo mentor |
| `luis.gomez@mentormatch.demo` | Solo estudiante |

---

## 4. Modelo de datos y cambios en esta revisión

| Tabla | Contenido |
| :--- | :--- |
| `usuarios` | Cuentas, rol, perfil, ciudad, modalidad y contraseña cifrada |
| `habilidades` | Materias que imparte cada mentor |
| `disponibilidades` | Horarios semanales publicados |
| `solicitudes` | Solicitudes de asesoría y su estado |
| `sesiones` | Sesiones confirmadas, cierre e historial |
| `resenas` | Una reseña opcional por sesión completada |

**Cambios posteriores a la Revisión 2:**

* `database/schema.sql` se actualizó con `nivel_educativo`, `nivel_otro`, `telefono`, la tabla `resenas` y el nivel escolar de cada materia ([`e59257f`](https://github.com/Leonidas306/MentorMatch/commit/e59257f), PR #14).
* Se retira la columna `tarifa_hora` y todo lo relacionado con tarifas. **[Pendiente: subir mediante PR]**

Las correcciones I-04 a I-08 no cambian el modelo de datos. Detalle en `docs/HISTORIAS_Y_MODELO.md`.

### Seguridad y reglas

Contraseñas con `password_hash()` y `password_verify()`, consultas preparadas PDO, escape de salida HTML, token CSRF en los formularios `POST`, panel restringido a mentores y cambios de sesión permitidos solo a los implicados. El servidor impide aceptar horarios que ya iniciaron y cancelar sesiones completadas. No se usa API externa: la ficha marca las invitaciones por correo como opcionales y acepta confirmaciones dentro de la aplicación.

---

## 5. Evidencia de pruebas

**Cómo se obtuvieron estos resultados:** ejecución automatizada del 1 de diciembre de 2026 en un navegador Chromium con PHP 8.3, sobre una copia del código local ya corregido (incluye los cambios de la Revisión 3 aún sin subir) y una base recién creada. Los estilos se compilaron localmente con Tailwind 3.4.19 en lugar del CDN, por lo que la apariencia puede variar ligeramente. **[Pendiente: que el equipo repita las pruebas sobre `v1.0.0` y actualice resultados y capturas]**

Para repetirlas: borrar `storage/mentormatch.sqlite`, levantar el servidor y ejecutar en orden de T-01 a T-18. Las fechas sugeridas cambian según el día. T-14 y T-15 requieren preparar un registro de hoy de 00:00 a 00:30 directamente en la base y probar después de las 00:30.

| ID | Acción | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Buscar "Álgebra" en el catálogo | Aparecen los mentores que la imparten | Aparecen Alejandro Morales y Diego Vázquez | ![T-01](evidencias/e3-T01.png) | Aprobada |
| T-02 | Como Alejandro, publicar el horario Domingo 10:00–11:00 virtual | El horario se guarda | "Horario publicado." | ![T-02](evidencias/e3-T02.png) | Aprobada |
| T-03 | Como Luis, pedir a Alejandro el bloque del Lunes con la fecha sugerida | La solicitud queda pendiente | "Solicitud enviada a Alejandro Morales…", pendiente para el 2026-12-07 | ![T-03](evidencias/e3-T03.png) | Aprobada |
| T-04 | Reiniciar el servidor, entrar como Luis y abrir Mi Agenda | La solicitud de T-03 sigue guardada | La solicitud sigue en Pendientes | ![T-04](evidencias/e3-T04.png) | Aprobada |
| T-05 | Como Alejandro, aceptar la solicitud de T-03 | Pasa a Próximas sesiones | "Solicitud aceptada. La sesión quedó programada." | ![T-05](evidencias/e3-T05.png) | Aprobada |
| T-06 **(negativa, doble reserva)** | Como Valeria, pedir a Alejandro el mismo bloque y fecha | No se guarda | "El mentor ya tiene una sesión aceptada el 2026-12-07 que choca con ese horario…" | ![T-06](evidencias/e3-T06.png) | Aprobada |
| T-07 **(negativa, fecha pasada)** | Como Valeria, enviar una fecha de ayer desactivando la validación del navegador | El servidor la rechaza | "No se aceptan fechas anteriores a hoy (2026-12-01)." | ![T-07](evidencias/e3-T07.png) | Aprobada |
| T-08 **(negativa, traslape)** | Como Alejandro, publicar Domingo 10:30–11:30 | Se rechaza por traslape | "Ese bloque se traslapa con otro horario que ya publicaste ese día." | ![T-08](evidencias/e3-T08.png) | Aprobada |
| T-09 **(negativa, permisos)** | Como Luis (estudiante), abrir `panel.php` | Redirige al inicio con un aviso | "El panel es solo para mentores. Tu cuenta es de estudiante." | ![T-09](evidencias/e3-T09.png) | Aprobada |
| T-10 **(negativa, acceso por usuario)** | Con la sesión de Diego, enviar manualmente a `accion_sesion.php` aceptar, rechazar, cancelar y completar sobre la solicitud de T-03 | Las cuatro acciones se rechazan | "Solicitud no encontrada" o "Sesión no encontrada"; el estado no cambió | ![T-10](evidencias/e3-T10.png) | Aprobada |
| T-11 | Como Luis, cancelar la sesión de T-05; después Valeria pide ese bloque | Queda cancelada y el horario se libera | "Solicitud cancelada. El horario quedó libre."; Valeria pudo solicitarlo | ![T-11](evidencias/e3-T11.png) | Aprobada |
| T-12 | Alejandro completa la sesión del 23-nov y Luis deja una reseña de 5 estrellas | Pasa al historial y la reseña aparece en el perfil | Sesión completada y reseña visible en el perfil | ![T-12](evidencias/e3-T12.png) | Aprobada |
| T-13 | En el inicio de sesión, pulsar "Mostrar" y luego "Ocultar" | La contraseña se muestra y se oculta | El campo cambia de oculto a visible y regresa a oculto | ![T-13](evidencias/e3-T13.png) | Aprobada |
| T-14 **(borde, hora pasada)** | Preparar en la base una solicitud pendiente de hoy de 00:00 a 00:30 y aceptarla después de esa hora (se probó a las 11:53) | No debe aceptarse | "El horario de esta solicitud ya pasó; no se puede aceptar. Puedes rechazarla." No se creó la sesión | ![T-14](evidencias/e3-T14.png) | Aprobada |
| T-15 **(borde, sesión completada)** | Preparar en la base una sesión aceptada de hoy que ya inició; Luis deja abierta su agenda, Alejandro la completa y Luis pulsa "Cancelar" en la pestaña anterior | No debe cancelarse | "Esta sesión ya se completó; no se puede cancelar." Sigue como Completada | ![T-15](evidencias/e3-T15.png) ![T-15, historial](evidencias/e3-T15b.png) | Aprobada |
| T-16 **(borde, celular)** | Abrir Mi Agenda con 375 px de ancho | Menú completo y sin desbordamiento | Se ven todas las opciones, incluido "Salir", sin desbordamiento. Tampoco lo hubo de 320 a 1366 px en las páginas revisadas (inicio, perfil, agenda, panel y acceso) | ![T-16](evidencias/e3-T16.png) | Aprobada |
| T-17 **(borde, búsqueda sin acento)** | Buscar "algebra" | Mismos resultados que "Álgebra" | Aparecen Alejandro Morales y Diego Vázquez; "programacion", "fisica" e "ingles" también encuentran resultados | ![T-17](evidencias/e3-T17.png) | Aprobada |
| T-18 **(negativa, token inválido)** | Enviar manualmente `csrf_token[]` (un arreglo) a `login.php`, `accion_sesion.php`, `panel.php` y `perfil.php` | Se rechaza sin error 500 | Las cuatro páginas respondieron sin error 500 y rechazaron el envío con un aviso | ![T-18](evidencias/e3-T18.png) | Aprobada |

**Resumen:** 18 casos, 18 aprobados. Diez son de error o de borde (T-06 a T-10 y T-14 a T-18). En la ejecución previa a las correcciones, T-14 a T-17 fallaron; el registro de incidencias describe cada arreglo.

**Prueba automática:** `tests/smoke_test.py` completó sus 120 comprobaciones sin fallas sobre la copia local. Requiere `pip install requests`, el servidor en el puerto 8123 y una base recién creada. No cubre los casos T-14 a T-18.

### Registro de incidencias

| ID | Incidencia | Corrección | Estado |
| :--- | :--- | :--- | :--- |
| I-01 | Tras el PR #13, una instalación nueva respondía con error 500: `schema.sql` no tenía la columna `nivel_educativo` | Esquema actualizado en [`e59257f`](https://github.com/Leonidas306/MentorMatch/commit/e59257f) (PR #14) | Corregida e integrada |
| I-02 | El registro de usuarios fallaba por una comilla sobrante en la consulta de `src/auth.php` | Comilla eliminada en [`e59257f`](https://github.com/Leonidas306/MentorMatch/commit/e59257f) (PR #14) | Corregida e integrada |
| I-03 | No funcionaban el botón de mostrar contraseña ni los campos dinámicos del registro: un comentario en `public/assets/app.js` anulaba una línea | Se separó el comentario de la declaración; verificado en T-13 | Corregida en la rama `hotfix/boton-mostrar-contrasena`; **[Pendiente: PR #]** |
| I-04 | La búsqueda no encontraba materias si se omitía el acento | `src/repository.php` compara el texto sin acentos ni mayúsculas; verificado en T-17 | Corregida en la rama `hotfix/busqueda-sin-acentos`; **[Pendiente: PR #]** |
| I-05 | Se podía aceptar una solicitud de hoy cuya hora ya había pasado (reportada en la Revisión 2) | Al aceptar, el servidor valida fecha y hora de inicio; verificado en T-14 | Corregida en la rama `hotfix/aceptar-horario-vencido`; **[Pendiente: PR #]** |
| I-06 | Se podía cancelar una sesión del mismo día que ya estaba completada | La cancelación revisa el estado de la sesión; verificado en T-15 | Corregida en la rama `hotfix/cancelar-sesion-completada`; **[Pendiente: PR #]** |
| I-07 | En celular, el encabezado se desbordaba y no aparecía "Salir" | El encabezado de `src/layout.php` se acomoda en varias líneas y "Salir" siempre se muestra; verificado en T-16 | Corregida en la rama `hotfix/encabezado-celular`; **[Pendiente: PR #]** |
| I-08 | Un token CSRF enviado como arreglo producía un error 500 | `verify_csrf()` en `src/bootstrap.php` solo acepta texto; verificado en T-18 | Corregida en la rama `hotfix/token-csrf-arreglo`; **[Pendiente: PR #]** |

---

## 6. GitHub: enlaces

| Elemento | Enlace |
| :--- | :--- |
| Rama `develop` | https://github.com/Leonidas306/MentorMatch/tree/develop |
| Rama `master` | https://github.com/Leonidas306/MentorMatch/tree/master |
| PR | https://github.com/Leonidas306/MentorMatch/pulls?q=is%3Apr+state%3Aclosed |
| Issues | https://github.com/Leonidas306/MentorMatch/issues |
| Commits principales | https://github.com/Leonidas306/MentorMatch/commits/develop/ |
| Rama `release/1.0.0` | **[Pendiente]** |
| PR `release/1.0.0` → `master` | **[Pendiente]** |
| PR de sincronización con `develop` | **[Pendiente]** |
| Etiqueta / release `v1.0.0` | **[Pendiente]** |

---

## 7. Problemas conocidos, pendientes y riesgos

* Los cambios de la Revisión 3, incluidas las correcciones I-03 a I-08, están solo en una copia local.
* El botón "Aceptar" sigue visible en solicitudes con horario vencido; el servidor las rechaza.
* Una sesión de hoy que ya inició y aún no se marca como completada todavía puede cancelarse.
* Los datos semilla tienen fechas fijas de noviembre: una instalación nueva no trae sesiones futuras y las solicitudes de ejemplo vencidas ya no pueden aceptarse. En la demostración se crean solicitudes nuevas.
* Tailwind se carga con el Play CDN (solo desarrollo) y requiere internet.
* No hay notificaciones por correo ni recuperación de contraseña.
* Fuera de alcance: videollamadas, pagos y mensajería privada.

---

## 8. Participación por integrante

| Integrante | Tarea | Commit(s) | PR propios | PR que fusionó | PR que revisará | Aportación en la Revisión 3 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Leonardo | Base y documentación | [`db73880`](https://github.com/Leonidas306/MentorMatch/commit/db73880), [`fcf060a`](https://github.com/Leonidas306/MentorMatch/commit/fcf060a), [`f58ef11`](https://github.com/Leonidas306/MentorMatch/commit/f58ef11), [`9fab934`](https://github.com/Leonidas306/MentorMatch/commit/9fab934) | #1, #9 | #12 | Los de David Aram **[Pendiente: PR #]** | `hotfix/token-csrf-arreglo`, `feature/e3-documentacion-final`, `docs/e3-entregable-3` y el release `v1.0.0` |
| Pepe | Datos y reglas | [`03a28d9`](https://github.com/Leonidas306/MentorMatch/commit/03a28d9), [`a206063`](https://github.com/Leonidas306/MentorMatch/commit/a206063), [`14473b9`](https://github.com/Leonidas306/MentorMatch/commit/14473b9), [`e47341d`](https://github.com/Leonidas306/MentorMatch/commit/e47341d), [`e59257f`](https://github.com/Leonidas306/MentorMatch/commit/e59257f) | #2, #13, #14 | #4, #5, #7 | Los de Leonardo **[Pendiente: PR #]** | `feature/quitar-tarifa-bd` |
| David Aram | Registro, layout y panel | [`5217853`](https://github.com/Leonidas306/MentorMatch/commit/5217853), [`3d0ef57`](https://github.com/Leonidas306/MentorMatch/commit/3d0ef57), [`d013378`](https://github.com/Leonidas306/MentorMatch/commit/d013378), [`4c3d38c`](https://github.com/Leonidas306/MentorMatch/commit/4c3d38c) | #6, #11 | #13, #14 | Los de Yuliana **[Pendiente: PR #]** | `hotfix/boton-mostrar-contrasena`, `hotfix/encabezado-celular`, `feature/quitar-tarifa-panel` |
| Cutberto | Catálogo y filtros | [`33b4c41`](https://github.com/Leonidas306/MentorMatch/commit/33b4c41), [`02aae6b`](https://github.com/Leonidas306/MentorMatch/commit/02aae6b), [`647736e`](https://github.com/Leonidas306/MentorMatch/commit/647736e), [`add5149`](https://github.com/Leonidas306/MentorMatch/commit/add5149), [`34933ef`](https://github.com/Leonidas306/MentorMatch/commit/34933ef) | #4, #5, #8, #12 | #1, #2, #6, #8, #9, #10, #11 | Los de Pepe **[Pendiente: PR #]** | `feature/quitar-tarifa-catalogo`, `hotfix/busqueda-sin-acentos` |
| Yuliana | Perfil, solicitudes y agenda | [`15926eb`](https://github.com/Leonidas306/MentorMatch/commit/15926eb), [`ac9e5a2`](https://github.com/Leonidas306/MentorMatch/commit/ac9e5a2), [`bf5aa1f`](https://github.com/Leonidas306/MentorMatch/commit/bf5aa1f), [`5ce04bf`](https://github.com/Leonidas306/MentorMatch/commit/5ce04bf), [`e8ea8b9`](https://github.com/Leonidas306/MentorMatch/commit/e8ea8b9) | #7, #10 | — | Los de Cutberto **[Pendiente: PR #]** | `feature/quitar-tarifa-perfil`, `hotfix/aceptar-horario-vencido`, `hotfix/cancelar-sesion-completada` |

---

## 9. Guion de demostración (9 minutos)

**Preparación:** subir antes las correcciones I-03 a I-08, borrar `storage/mentormatch.sqlite`, levantar el servidor y abrir dos ventanas (una normal y una privada) para tener dos cuentas a la vez. Usar el navegador en tamaño de escritorio.

| Tiempo | Presenta | Qué muestra | Qué explica |
| :--- | :--- | :--- | :--- |
| 0:00 – 1:30 | Leonardo | Problema y objetivo, instalación según el README, ramas y PR en GitHub | Creación automática de la base, avisos y protección de rutas |
| 1:30 – 3:00 | Cutberto | Buscar "algebra" (sin acento) y combinar filtros de categoría, nivel y modalidad | Consulta del catálogo y fecha sugerida según el bloque |
| 3:00 – 5:00 | David Aram | Entrar como Alejandro usando "Mostrar", publicar Domingo 10:00–11:00 e intentar 10:30–11:30 (error) | Sesiones PHP, `password_verify()`, roles y panel |
| 5:00 – 7:00 | Yuliana | En la otra ventana, como Luis, pedir el bloque del Lunes, actualizar la página y revisar Mi Agenda. Abrir `panel.php` (bloqueado) | Solicitud real, validaciones y estados de la agenda |
| 7:00 – 9:00 | Pepe | Alejandro acepta; en la ventana de Luis, salir, entrar como Valeria y pedir el mismo bloque (doble reserva rechazada). Alejandro completa la sesión del 23-nov; volver a entrar como Luis y dejar la reseña | Esquema SQLite, transacciones, control de choques y permisos |
