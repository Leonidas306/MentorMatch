# Revisión 1 (19 de noviembre de 2026)

* **Proyecto:** 06 — MentorMatch (Red de asesorías e intercambio de habilidades)
* **Equipo e integrantes (Equipo 5):**
  1. Juan Leonardo Rivera Morales (Configuración base, arquitectura y documentación)
  2. Jose Angel Martinez Ramirez (Modelo de datos SQLite, semilla y repositorio PDO)
  3. David Aram Patlan Castro (Autenticación con rol dual y layout responsivo)
  4. Cesar Cutberto Hortelano Jimenez (Landing, categorías, tarjetas y buscador)
  5. Lincy Yuliana Ramirez Ramirez (Perfil de mentor, solicitud simulada y agenda)
* **Revisión / fecha:** Revisión 1 · Jueves 19 de noviembre de 2026 (25 puntos)
* **Repositorio GitHub:** "https://github.com/Leonidas306/MentorMatch.git"
* **Rama de integración:** `develop`

---

## 1. Objetivo de esta entrega

Entregar la base navegable y responsiva de MentorMatch, abierta a cualquier tipo de usuario, con el modelo de datos relacional en SQLite, las historias de usuario y el ciclo de estados de sesión documentados, inicio de sesión y registro con rol dual, directorio de mentores con filtro por 6 categorías y búsqueda por materia, y perfil de mentor con solicitud simulada validada.

---

## 2. Funcionalidades implementadas

| Historia | Qué hace | Responsable | Rama feature |
| :--- | :--- | :--- | :--- |
| HU-00 | Repositorio, conexión PDO con carga automática de la base, CSRF y documentación | Leonardo | `feature/e1-config-y-documentacion` |
| HU-01 (datos) | Esquema SQLite de 5 tablas, datos semilla y consultas PDO | Pepe | `feature/e1-modelo-datos-y-semilla` |
| HU-02 | Inicio de sesión, registro con rol dual y layout responsivo | David Aram | `feature/e1-auth-y-layout` |
| HU-01 (interfaz) | Landing, barra de 6 categorías, tarjetas y búsqueda por materia | Cutberto | `feature/catalogo-busqueda` |
| HU-03, HU-04 | Perfil de mentor, horarios, solicitud simulada y agenda de estados | Yuliana | `feature/e1-perfil-y-solicitud` |

---

## 3. Instrucciones para ejecutar

1. **Requisitos:** PHP 8.x con `pdo_sqlite` y navegador con internet.
2. **Clonar:** `git clone https://github.com/Leonidas306/MentorMatch.git`, `cd MentorMatch`, `git checkout develop`.
3. **Variables o secretos:** no se requieren.
4. **SQLite:** se crea sola en `storage/` a partir de `database/schema.sql` y `database/seed.sql`.
5. **Servidor:** `php -S 127.0.0.1:8000 -t public`.
6. **Cuentas demo** (contraseña `demo1234`): `alejandro.morales@mentormatch.demo` (mentor y estudiante) y `luis.gomez@mentormatch.demo` (estudiante).

---

## 4. Modelo de datos y cambios en esta revisión

* Tablas creadas: `usuarios`, `habilidades` (con `area` para las 6 categorías), `disponibilidades`, `solicitudes` y `sesiones`.
* Integridad referencial (`PRAGMA foreign_keys = ON`) e índices para búsqueda por materia y validación de horarios.
* **Escrituras:** registro de usuarios.
* **Lecturas:** catálogo y filtros, perfil de mentor y agenda.
* **Datos semilla:** 6 mentores y 1 estudiante, 6 categorías, 9 materias y 12 horarios.
* Detalle en `docs/HISTORIAS_Y_MODELO.md`.

### Enriquecimiento funcional propio (en lugar de API externa)

No se usa API externa. La lógica propia de esta revisión es: filtro por categoría sincronizado con el selector de materias, búsqueda en vivo, insignia de perfil completo y validación de fechas pasadas y de choques con sesiones aceptadas.

---

## 5. Evidencia de pruebas manuales

Antes de empezar: borrar `storage/mentormatch.sqlite` y levantar el servidor.

Las capturas se tomaron el 2 de diciembre de 2026 sobre el código de la Revisión 1 (commit `5cbbf08`).

| ID | Acción | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | En `index.php`, elegir la categoría **Matemáticas** | Muestra solo mentores de Matemáticas y filtra el selector de materias | Aparecen Alejandro Morales y Diego Vázquez; el selector deja solo las materias de Matemáticas | ![T-01](evidencias_e1/T-01.png) | Implementado |
| T-02 | Buscar "Astrofísica" y pulsar **Filtrar** | Mensaje de sin resultados y botón para restablecer | "Sin mentores para este criterio" con el botón "Restablecer catálogo" | ![T-02](evidencias_e1/T-02.png) | Implementado |
| T-03 | Iniciar sesión como `alejandro.morales@mentormatch.demo` | Muestra nombre y rol en la barra superior | Muestra "Alejandro Morales" y "Rol: Mentor Y Estudiante" | ![T-03](evidencias_e1/T-03.png) | Implementado |
| T-04 | Sin iniciar sesión, en `perfil.php?id=1` enviar nombre, tema, bloque del Lunes y fecha 14/12/2026 | Folio de simulación con estado pendiente | "Solicitud Simulada Generada", con folio y estado "Pendiente de confirmación" | ![T-04](evidencias_e1/T-04.png) | Implementado |
| T-05 **(negativa, fecha pasada)** | En `perfil.php?id=1` intentar enviar la fecha 01/11/2026 | La solicitud se rechaza | El navegador bloquea el envío; al omitir ese bloqueo en la prueba, el servidor responde "No se aceptan fechas anteriores al momento de solicitud" | ![T-05](evidencias_e1/T-05.png) | Implementado |

---

## 6. GitHub: enlaces

| Elemento | Enlace |
| :--- | :--- |
| Rama `develop` | https://github.com/Leonidas306/MentorMatch/tree/develop |
| PR de funcionalidades | [#1](https://github.com/Leonidas306/MentorMatch/pull/1), [#2](https://github.com/Leonidas306/MentorMatch/pull/2), [#4](https://github.com/Leonidas306/MentorMatch/pull/4), [#6](https://github.com/Leonidas306/MentorMatch/pull/6), [#7](https://github.com/Leonidas306/MentorMatch/pull/7) |
| PR de correcciones | [#5](https://github.com/Leonidas306/MentorMatch/pull/5), [#8](https://github.com/Leonidas306/MentorMatch/pull/8) |
| Issues | https://github.com/Leonidas306/MentorMatch/issues |
| Commits principales | https://github.com/Leonidas306/MentorMatch/commits/develop/ |
| Release | Aplica hasta el entregable 3 |

---

## 7. Problemas conocidos, pendientes y riesgos

* La solicitud es simulada: no se guarda en SQLite.
* Todavía no se puede aceptar, rechazar, cancelar ni completar una sesión desde la aplicación.
* No se valida que la fecha elegida coincida con el día del bloque de horario.
* La búsqueda en vivo oculta las tarjetas, pero el mensaje de sin resultados solo aparece al pulsar **Filtrar**.
* Tailwind se carga con el Play CDN (solo desarrollo) y requiere internet.
* Pendiente para la Revisión 2: persistencia completa, panel del mentor, reglas de conflicto de horario y reseñas.

---

## 8. Participación por integrante

| Integrante | Tarea | Commit(s) | Evidencia (PR) | Quién integró el PR |
| :--- | :--- | :--- | :--- | :--- |
| Leonardo | Base y documentación | `ff15548`, `db73880`, `fcf060a` | PR #1 | Cutberto |
| Pepe | Modelo de datos y semilla | `03a28d9` | PR #2 | Cutberto |
| David Aram | Autenticación y layout | `5217853`, `3d0ef57` | PR #6 | Cutberto |
| Cutberto | Catálogo y búsqueda | `33b4c41`, `fd589d1`, `02aae6b`, `647736e` | PR #4, #5, #8 | Pepe (#4, #5) |
| Yuliana | Perfil, solicitud y agenda | `15926eb`, `ac9e5a2` | PR #7 | Pepe |

---
