# Preguntas - Respuestas

## a. ¿Qué diferencia hay entre fork, clone y rama?

- RTA:
  - Fork: crea una copia independiente de un repositorio en tu propia cuenta de GitHub. Se usa para colaborar en proyectos externos donde no tienes permisos directos de escritura y luego proponer cambios mediante un Pull Request.
  - Clone: descarga una copia completa de un repositorio remoto a tu computador para poder trabajar en él de forma local.
  - Rama: es una línea de desarrollo independiente dentro del mismo repositorio que se crea para trabajar en nuevas funcionalidades o correcciones sin modificar directamente main (trabajar directo en main es una mala práctica).

## b. ¿Cuándo se usa git revert y cuándo git reset --soft ?

- RTA:
  - git revert: se usa cuando los commits ya fueron subidos a un repositorio remoto compartido. Crea un nuevo commit que deshace los cambios de un commit anterior sin borrar ni reescribir el historial.
  - git reset --soft: se usa únicamente con commits locales que aún no se han subido al remoto. Retrocede el puntero de la rama a un commit anterior, pero mantiene los cambios en el área de preparación listos para volver a hacer commit (por ejemplo, para corregir un mensaje o combinar commits).

## c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? 

- RTA: Según el (MAYOR/MENOR/PARCHE), sigue la versión 1.3.0 (se incrementa la versión menor porque se agrega una nueva funcionalidad compatible con versiones anteriores).

### ¿Y si se corrige un error?

- RTA: Sigue la versión 1.2.1 (se incrementa el número de parche porque corresponde a una corrección de errores).

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

- RTA: Un Pull Request (PR) sirve para proponer la integración de los cambios de una rama hacia otra (por ejemplo, hacia main), facilitando la revisión y discusión del código antes de fusionarlo. Debe revisarlo otra persona (code review) para detectar errores que el autor pudo pasar por alto, asegurar que se cumplan los estándares del equipo, mejorar la calidad del código y compartir conocimiento sobre el proyecto.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

- RTA: No se deben subir archivos con información sensible (archivos .env, contraseñas, claves API, tokens), carpetas de dependencias, archivos compilados o generados automáticamente, ni archivos temporales o de configuración local del sistema/editor. Esto se evita agregando sus nombres o patrones en el archivo .gitignore en la raíz del repositorio para que Git los ignore.