# MentorMatch: registro de cambios

Orientación del proyecto hacia la regularización escolar

Fecha: 24 de noviembre de 2026. Incluye la incorporación de reseñas y calificaciones, así como una tercera ronda de ajustes.

## Objetivo

MentorMatch se concibió inicialmente como una red abierta para el intercambio de habilidades. Con estos cambios se convierte en una plataforma de clases de regularización dirigida a estudiantes, en la que pueden registrarse tanto mentores como alumnos. Además, las solicitudes de asesoría, que antes solo se simulaban, ahora se guardan y siguen su curso, y cada mentor dispone de un panel propio.

## Consideraciones previas

1. Es necesario sustituir la versión anterior del proyecto por la actual.
2. La estructura de la base de datos se modificó. Si se conserva la de la primera versión, el sistema genera automáticamente una copia de respaldo en la carpeta `storage` y crea una base nueva con los datos de ejemplo. En caso de que el respaldo falle (por ejemplo, en Windows con el servidor en funcionamiento), se debe detener el servidor, borrar el archivo `storage/mentormatch.sqlite` e iniciarlo nuevamente.
3. El sistema se inicia con el siguiente comando y se consulta en la dirección `http://127.0.0.1:8000`:

```bash
php -S 127.0.0.1:8000 -t public
```

4. Para las pruebas se dispone de las siguientes cuentas de ejemplo, todas con la contraseña `demo1234`:

| Correo | Tipo de cuenta | Uso sugerido |
| :--- | :--- | :--- |
| alejandro.morales@mentormatch.demo | Mentor y estudiante | Usar el panel, responder solicitudes y concluir la sesión aceptada del 23 de noviembre |
| valeria.rios@mentormatch.demo | Mentor y estudiante | Revisar una solicitud pendiente enviada por Luis |
| diego.vazquez@mentormatch.demo | Solo mentor | Comprobar que esta cuenta no puede solicitar clases |
| luis.gomez@mentormatch.demo | Solo estudiante | Solicitar y cancelar asesorías, y consultar su agenda |

## Relación de cambios

Se recomienda integrar primero los puntos 1 y 2, debido a que los puntos 3 a 8 dependen de ellos. Estos últimos pueden trabajarse de manera simultánea y, posteriormente, se integra la documentación del punto 9.

1. **Base de datos y datos de ejemplo** (responsables: Pepe y Leonardo)
   - En los datos de cada usuario se añadieron el nivel educativo, el teléfono y la tarifa por hora. Una tarifa de cero indica que la asesoría es gratuita.
   - El campo que antes registraba la ocupación se utiliza ahora como título del perfil, por ejemplo, "Ing. en Sistemas & Tutor de Matemáticas". Ya no se solicita durante el registro.
   - El nivel de cada materia dejó de indicar el dominio del mentor y ahora señala el nivel escolar al que se imparte: Primaria, Secundaria, Preparatoria, Universidad o Todos los niveles.
   - Los seis mentores y las nueve materias de ejemplo se redactaron nuevamente con contenidos escolares.
   - Las categorías anteriores se sustituyeron por seis nuevas: Matemáticas, Física y Química, Biología, Español y Humanidades, Inglés e Idiomas, y Programación y Tecnología.
   - Se incorporaron avisos de confirmación o error y la obligación de iniciar sesión en las secciones privadas.
   - Comprobación: con una base de datos nueva, la portada muestra seis mentores y las seis categorías.

2. **Funcionamiento interno y manejo de la información** (responsable: Pepe)

   Por la extensión de este apartado, conviene que lo desarrolle una sola persona para evitar conflictos al unir el trabajo del equipo.
   - La búsqueda permite filtrar por nivel educativo.
   - El directorio muestra únicamente a los mentores que han publicado al menos una materia y un horario. Con ello se corrige la diferencia entre el número de mentores anunciado y el de mentores disponibles.
   - Los mentores sin calificación aparecen después de los calificados, y sus horarios se ordenan por día y hora.
   - Una solicitud pasa de pendiente a aceptada y después a completada. También puede ser rechazada o cancelada.
   - Antes de guardar una solicitud se comprueba que el usuario no se solicite a sí mismo ni tenga una cuenta exclusiva de mentor; que la materia y el horario correspondan al mentor elegido; que la fecha sea válida, no haya pasado y coincida con el día del horario; y que no exista otra solicitud igual ni un cruce con sesiones aceptadas.
   - El mentor puede aceptar o rechazar solicitudes. Al aceptar una, las demás solicitudes pendientes que coincidan en horario se rechazan automáticamente.
   - El estudiante puede cancelar sus solicitudes pendientes. Las sesiones aceptadas pueden cancelarlas ambas partes, siempre que la fecha no haya pasado.
   - El mentor puede marcar como completada una sesión que ya comenzó y añadir notas de cierre.
   - Cada usuario consulta únicamente sus propias solicitudes.
   - Los cruces de horario se detectan aunque las sesiones no comiencen a la misma hora.
   - Se añadieron las funciones necesarias para que el mentor administre su perfil, materias y horarios.
   - El correo del mentor dejó de mostrarse en su perfil, y las estadísticas incluyen las sesiones completadas.
   - Comprobación: se verifica por medio de los puntos 5, 6 y 7.

3. **Registro de usuarios** (responsable: David Aram)
   - El primer paso consiste en elegir una opción: "Quiero tomar clases", "Quiero dar clases" o "Ambas cosas".
   - Se eliminaron los campos de ocupación y de experiencia.
   - Se agregaron el nivel educativo (cuyo enunciado cambia según se trate de un estudiante o de un mentor), los años dando clases (solo para mentores), la modalidad, un teléfono opcional y un botón para mostrar u ocultar la contraseña, disponible también al iniciar sesión. La ciudad no se solicita cuando se elige la modalidad exclusivamente virtual.
   - La pestaña de registro ahora se llama "Crear Cuenta".
   - Si ocurre un error, el formulario conserva la información capturada. Todos los datos se revisan antes de guardarse.
   - Al registrarse, el mentor accede a su panel para completar el perfil y el estudiante accede a la portada. La biografía aparece vacía, sin textos predeterminados.
   - Comprobación: al abrir el registro, cambiar el tipo de cuenta para observar los campos e intentar registrar un correo repetido o un nivel no válido.

4. **Portada y catálogo de mentores** (responsable: Cutberto)
   - Los textos se orientaron a la regularización escolar y se retiró la etiqueta de presentación del inicio.
   - El apartado "Perfil Dual: Mentor / Aprendiz" se reemplazó por "Asesorías Impartidas".
   - Los botones principales cambian según se trate de un mentor, un estudiante o un visitante.
   - Se añadió un filtro por nivel educativo, que incluye también a quienes enseñan en todos los niveles, y se incorporaron íconos para las categorías de Biología y de Español y Humanidades.
   - En las tarjetas de los mentores se eliminó el rol y se agregó el precio. Quienes no tienen reseñas aparecen como "Nuevo", y se actualizaron los textos de horarios y botones.
   - Comprobación: al filtrar por Secundaria deben aparecer solamente Mariana Soto y Carlos Mendoza.

5. **Perfil del mentor y solicitud de asesoría** (responsable: Yuliana)
   - La solicitud se guarda realmente, y el usuario es dirigido a su agenda con un aviso de confirmación. Se eliminaron la simulación, su número de folio y las referencias a la primera revisión.
   - Ya no se pide el nombre del solicitante, pues se toma de la cuenta con la que se inició sesión.
   - Quien no ha iniciado sesión ve las opciones para entrar o registrarse. El mentor que consulta su propio perfil encuentra un acceso a su panel, y las cuentas exclusivas de mentor reciben un aviso.
   - Se muestran la ciudad, la modalidad, el precio y el nivel de cada materia, sin publicar el correo.
   - Al elegir un horario, la fecha cambia automáticamente al siguiente día que le corresponde.
   - Comprobación: con la cuenta de Luis, abrir el perfil de Alejandro e intentar una solicitud en un día que no corresponda al horario, la cual debe rechazarse. Con la fecha correcta debe aparecer como pendiente en la agenda.

6. **Agenda personal** (responsable: Yuliana)
   - Se retiraron los textos propios de la primera entrega, la vista general de demostración y las cuatro tarjetas explicativas. En su lugar hay una guía breve de estados que puede desplegarse.
   - La agenda requiere iniciar sesión y se organiza en las pestañas Pendientes, Próximas sesiones, Historial y Todas, cada una con su contador.
   - Se muestra con quién es cada sesión. El teléfono de la otra persona solo es visible cuando la sesión ha sido aceptada.
   - El mentor puede aceptar, rechazar y completar sesiones; el estudiante puede cancelar sus solicitudes; y ambos pueden cancelar sesiones aceptadas. El sistema verifica por seguridad que cada acción esté permitida.
   - Cuando no hay registros, se ofrecen opciones para continuar.
   - Comprobación: con la cuenta de Valeria, revisar la solicitud pendiente de Luis; debido a que su fecha (24 de noviembre) ya pasó, no puede aceptarse, pero sí rechazarse. Con la cuenta de Alejandro, completar la sesión del 23 de noviembre y revisar las notas en el Historial. Si se realiza esta prueba, la reseña descrita en el punto 10 puede publicarse a continuación.

7. **Panel del mentor** (sección nueva, disponible para cuentas de mentor)
   - Incluye una lista para completar el perfil (biografía, materia y horario) y un conteo de sesiones pendientes, próximas y completadas.
   - Permite aceptar o rechazar solicitudes pendientes.
   - Permite agregar y eliminar horarios. No se admiten horarios que se crucen en un mismo día, y los presenciales deben indicar el lugar. Al eliminar un horario se conservan las solicitudes relacionadas.
   - Permite agregar y eliminar materias. Una materia con solicitudes registradas no puede eliminarse, para no perder el historial.
   - Permite editar el perfil público: título, años dando clases, tarifa, biografía, modalidad, ciudad y teléfono.
   - Comprobación: un mentor recién registrado no aparece en el directorio hasta que publica al menos una materia y un horario.

8. **Navegación y diseño general** (responsable: David Aram)
   - El acceso "Mi Panel" se muestra solo a los mentores, y "Mi Agenda" solo a quienes han iniciado sesión.
   - Los avisos de confirmación y de error aparecen en la parte superior de todas las pantallas.
   - Se actualizaron los textos del encabezado y del pie de página.
   - Se eliminaron de la interfaz las referencias a las cuentas de demostración, que se conservan únicamente para las pruebas del equipo.
   - Los botones de acción de la agenda y del panel funcionan de la misma manera.

9. **Documentación** (responsable: Leonardo)
   - Se actualizaron la presentación general del proyecto y el documento de historias de usuario y modelo de datos correspondientes a la segunda revisión.

10. **Reseñas y calificaciones**

    Cuando el mentor marca una sesión como completada, el estudiante puede publicar una reseña opcional que aparece en el perfil del mentor. Se rige por las siguientes reglas:
    - Se admite una reseña por sesión, escrita únicamente por el estudiante que la tomó.
    - Puede contener estrellas (de una a cinco), un comentario de hasta 500 caracteres o ambos, pero no puede enviarse vacía.
    - Una vez publicada no puede modificarse ni borrarse.
    - Cada reseña se identifica como "Sesión verificada" y muestra el nombre abreviado del estudiante, por ejemplo, "Luis G.".

    El trabajo se distribuye de la siguiente forma:
    - Información (Pepe): registro de reseñas, nueve sesiones completadas adicionales y diez reseñas de ejemplo. La calificación ya no se captura, sino que se calcula a partir de las reseñas.
    - Funcionamiento (Pepe): validación de las reseñas y cálculo del promedio, los totales y la distribución por estrellas.
    - Presentación (David Aram): estrellas, resumen de calificaciones y lista de comentarios.
    - Vista del estudiante (Yuliana): opción para reseñar desde el Historial, aviso de sesiones sin reseña y consulta de la reseña publicada, que también puede ver el mentor.
    - Vista del mentor y del catálogo (Cutberto): las 20 reseñas más recientes en el perfil público, la calificación y las reseñas recibidas en el panel, y el promedio con el número de calificaciones en el catálogo.

    Comprobación:
    - Con la cuenta de Alejandro, completar la sesión del 23 de noviembre solicitada por Luis.
    - Con la cuenta de Luis, abrir el Historial y publicar una reseña de cinco estrellas.
    - En el perfil de Alejandro, el promedio debe pasar de 4.7 (tres calificaciones) a 4.8 (cuatro calificaciones). La reseña también debe aparecer en su panel.
    - Como referencia, el perfil de Alejandro contiene una reseña solo con estrellas y el de Diego Vázquez una solo con comentario.

    Si se conserva la base de datos de la entrega anterior, el sistema añade el apartado de reseñas sin borrar información, pero no carga los ejemplos, por lo que los mentores aparecen como "Nuevo". Para verlos es necesario borrar el archivo `storage/mentormatch.sqlite`.

11. **Ajustes adicionales de la tercera ronda** (varios responsables)
    - Registro: al elegir "Otro" como grado escolar, se debe especificar cuál, y ese texto es el que se muestra.
    - Filtros activos: la búsqueda aparece entre comillas, sin la palabra "Texto".
    - Agenda: el botón "Buscar un mentor" se oculta a las cuentas exclusivas de mentor.
    - Panel: el título y la tarifa aparecen vacíos cuando no se han definido, y se advierte que dejar la tarifa en blanco hace que las asesorías sean gratuitas.
    - Catálogo: la lista de materias se sustituyó por un filtro con las seis categorías.
    - Clases presenciales: solo pueden agendarse si el estudiante y el mentor residen en la misma ciudad. La comparación no distingue mayúsculas ni acentos. El estudiante puede registrar su ciudad desde el catálogo o desde el perfil del mentor, y al filtrar por modalidad presencial ve a los mentores de su localidad.
    - Tarjetas del directorio: se retiró la etiqueta "Perfil Completo".
    - Perfil público: se desactivó el autocompletado y el campo "Modalidad" pasó a llamarse "Preferencia".
    - Horarios: ninguna persona puede tener dos sesiones aceptadas al mismo tiempo, ya sea como mentor o como estudiante. Tampoco puede solicitar un horario que coincida con una de ellas.

    La información existente se conserva al aplicar estos ajustes. Los mentores que tenían el título predeterminado deberán escribir uno propio y, mientras tanto, se mostrarán como "Mentor".

## Decisiones sobre el funcionamiento

| Decisión | Justificación |
| :--- | :--- |
| Las cuentas exclusivas de mentor no pueden solicitar clases. | Corresponde a la opción elegida en el registro; para ambas funciones existe la cuenta combinada. |
| El correo del mentor no es público y el teléfono solo se muestra en sesiones aceptadas. | Proteger la privacidad, considerando que puede haber menores de edad. |
| Al aceptar una solicitud se rechazan las que coinciden en horario. | Evitar solicitudes que ya no podrían atenderse. |
| Solo el mentor puede completar una sesión, y únicamente después de su inicio. | Impedir que se cierren sesiones futuras. |
| Un mentor aparece en el directorio solo si tiene materias y horarios. | Debe estar en condiciones de recibir solicitudes. |
| Las reseñas son definitivas y proceden de sesiones completadas. | Dar credibilidad a las calificaciones. |
| El promedio considera únicamente las reseñas con estrellas. | La calificación es opcional. |
| El nombre del estudiante se muestra abreviado. | Proteger su privacidad. |
| El antiguo campo de ocupación se conserva como título del perfil. | Evitar modificaciones en todo el proyecto. |

## Pruebas automáticas

El proyecto incluye un conjunto opcional de 120 comprobaciones que recorre el registro, las solicitudes, los cruces de horario, los cambios de estado, el panel y las reseñas. Requiere el complemento `requests` de Python, una base de datos recién creada y el servidor activo en el puerto 8123:

```bash
pip install requests
php -S 127.0.0.1:8123 -t public
python3 tests/smoke_test.py
```

El servidor y las pruebas deben ejecutarse en terminales distintas. En la versión descrita, todas las comprobaciones resultaron satisfactorias. El diseño visual no se revisó en un navegador, por lo que se recomienda examinar el panel, la agenda y el registro.

## Trabajo pendiente

Las siguientes propuestas aún no se han desarrollado:

1. Permitir que el mentor responda reseñas, que se reporten comentarios inapropiados, que estos se puedan filtrar o consultar por páginas y que se editen durante un plazo limitado.
2. Solicitar la fecha de nacimiento y el correo del tutor en el caso de menores de edad.
3. Incorporar los términos de uso y el aviso de privacidad, con aceptación obligatoria al registrarse.
4. Notificar por correo o WhatsApp cuando una solicitud sea aceptada o rechazada.
5. Verificar la identidad profesional de los mentores y permitir una fotografía de perfil.
6. Ampliar el perfil del estudiante con las materias en las que requiere apoyo y permitir la edición de sus datos.
7. Añadir la recuperación de contraseña y el acceso mediante Google.
8. Permitir la reprogramación de sesiones sin necesidad de cancelarlas.
