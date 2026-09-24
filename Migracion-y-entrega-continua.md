# Migración de datos y entrega continua

Este documento define cómo actualizar la aplicación sin perder la colección de los usuarios y cómo evolucionar desde el código fuente actual hasta una aplicación distribuible para Windows.

La aplicación será distribuida como una aplicación local para Windows, idealmente mediante un instalador que coloque el programa y sus dependencias en el equipo del usuario. Los metadatos de la colección viven en una base de datos SQLite y los archivos digitales se almacenan en el sistema de archivos.

La separación entre **programa** y **datos del usuario** es fundamental: una actualización debe poder reemplazar la aplicación sin reemplazar ni perder la colección existente.

## Objetivo de la actualización

Una actualización debe reemplazar el programa, pero conservar:

* la base de datos SQLite;
* los archivos digitales;
* la configuración y cualquier dato generado por el usuario.

Por eso, el directorio de datos de la aplicación (`instance/` durante el desarrollo) no debe formar parte del instalador ni de un artefacto de release.

En la aplicación distribuida para Windows, los datos deben ubicarse en una carpeta estable e independiente de la carpeta donde se instala el programa. Esto permite actualizar o incluso desinstalar/reinstalar la aplicación sin eliminar accidentalmente la colección del usuario.

La arquitectura de distribución deberá mantener conceptualmente esta separación:

```text
Aplicación instalada
│
├── ejecutable (.exe)
├── dependencias
├── código de la aplicación
└── recursos estáticos
       
Datos del usuario
│
├── olga.db
├── storage/
└── configuración
```

La ubicación concreta de los datos en Windows deberá definirse durante la implementación del instalador, pero nunca deberá depender de la ubicación temporal o versionada del ejecutable.

## Situación actual y decisión

Actualmente `app/__init__.py` ejecuta `Base.metadata.create_all(engine)`. Esto crea tablas que no existen, pero no aplica cambios a tablas existentes: no es una estrategia de migración para producción.

La primera tarea antes de modificar el esquema es incorporar migraciones versionadas con Alembic y una revisión inicial (*baseline*):

1. Respaldar `olga.db` y `storage/`.

2. Crear la revisión inicial a partir del modelo actual.

3. En instalaciones existentes, verificar que las tablas corresponden al modelo y marcar la revisión inicial como aplicada, sin recrear ni borrar datos.

4. En instalaciones nuevas, ejecutar todas las revisiones desde cero.

5. Retirar `create_all()` del arranque de la aplicación. El arranque debe utilizar el mecanismo de migración controlado por el instalador/actualizador.

No se debe editar una tabla directamente en una release. Cada cambio de esquema debe ser una revisión identificable, revisada y probada.

## Política de migraciones

Cada migración debe cumplir lo siguiente:

* Tener un identificador y una descripción clara.
* Ser compatible con los datos reales existentes.
* Separar, cuando sea necesario, cambios de estructura y transformación de datos.
* Preferir cambios aditivos y expandir/contraer en dos releases: primero añadir la nueva estructura y mantener compatibilidad; después migrar los datos y retirar lo antiguo.
* Ser reversible cuando sea técnicamente seguro. Si no lo es, documentar por qué y exigir respaldo antes de ejecutarla.
* Ser idempotente en el flujo de actualización: una revisión ya aplicada no debe ejecutarse de nuevo.

Ejemplos de cambios que requieren revisión: agregar una columna obligatoria, renombrar una columna, cambiar una relación, introducir una entidad nueva o cambiar el formato de un archivo.

## Procedimiento de actualización de una instalación Windows

El instalador o actualizador seguirá este orden:

1. Cerrar la aplicación y comprobar que no haya otra actualización en curso.

2. Crear un respaldo fechado de la base de datos y de `storage/`. El respaldo debe poder restaurarse en una carpeta temporal.

3. Verificar espacio disponible y determinar la versión actualmente instalada.

4. Instalar la nueva versión del programa en la ubicación destinada a la aplicación, reemplazando únicamente archivos pertenecientes al programa.

5. Mantener intacta la carpeta de datos del usuario.

6. Ejecutar las migraciones pendientes contra la base de datos de la instalación.

7. Comprobar que la versión de esquema esperada quedó registrada.

8. Ejecutar una comprobación de integridad de SQLite y verificar que las rutas de archivos referenciadas existen.

9. Iniciar la aplicación y ejecutar un smoke test de lectura.

10. Conservar el respaldo hasta que el usuario confirme que la actualización funciona correctamente.

Si falla una migración, no se debe iniciar la versión nueva ni borrar el respaldo. Se restaura el programa anterior y se investiga utilizando una copia de los datos. El rollback de la aplicación no sustituye el rollback de datos.

## Instalación nueva

Una instalación nueva debe poder realizarse sin disponer de una versión anterior de la aplicación.

El instalador debe:

1. Instalar la aplicación y sus dependencias.
2. Crear la estructura inicial de datos en la ubicación estable definida para Windows.
3. Crear o inicializar la base de datos.
4. Ejecutar las migraciones desde cero.
5. Crear las carpetas necesarias para los archivos digitales.
6. Iniciar la aplicación.
7. Ejecutar una comprobación básica de funcionamiento.

Una instalación nueva y una actualización deben terminar con una estructura de datos compatible con la misma versión de la aplicación.

## Pruebas de migración

Cada revisión debe probarse con:

* una base vacía;
* una base representativa de la versión anterior;
* datos con filminas sin archivo y con archivos;
* relaciones entre filminas y tags;
* nombres y rutas de archivos con caracteres válidos de Windows.

La prueba mínima de aceptación es:

```text
Respaldo
   ↓
Instalación de nueva versión
   ↓
Migración
   ↓
Lectura de la colección
   ↓
Comprobación de archivos
   ↓
Verificación de integridad
```

Debe verificarse que no exista pérdida de datos ni cambio inesperado de las rutas de los archivos digitales.

## Pipeline de integración y entrega continua

El flujo de GitHub Actions tendrá como objetivo validar el código continuamente y, posteriormente, producir el instalador de Windows que será distribuido a los usuarios.

Durante la etapa actual, el pipeline puede limitarse a integración y pruebas:

```text
Pull request / push
        ↓
Formato
        ↓
Pruebas
        ↓
Smoke test
        ↓
CI PASS
```

Cuando se implemente el empaquetado de la aplicación para Windows, el pipeline evolucionará hacia:

```text
Pull request / push
        ↓
Formato + pruebas + smoke test
        ↓
CI PASS
        │
        └───────────────┐
                        │
                 push a main
                        ↓
                Build Windows
                        ↓
                 Aplicación .exe
                        ↓
              Pruebas del artefacto
                        │
                        ▼
              Artefacto descargable


Tag vX.Y.Z en main
        ↓
Mismas validaciones
        ↓
Build Windows
        ↓
Instalador versionado
        ↓
GitHub Release
        ↓
Distribución al usuario
```

El build de Windows deberá ejecutarse en un runner de Windows cuando se implemente el empaquetado final. El resultado esperado será un instalador o ejecutable distribuible para Windows.

El artefacto de distribución nunca debe contener la base de datos ni los archivos digitales de una instalación existente.

## Separación entre aplicación y datos

El proceso de build debe producir únicamente los archivos necesarios para ejecutar la aplicación.

Conceptualmente:

```text
Build
│
├── aplicación
├── dependencias
├── recursos
└── ejecutable / instalador
```

y no:

```text
Build
│
├── aplicación
├── olga.db          ← NO
├── storage/         ← NO
└── datos del usuario ← NO
```

Esto permite que una misma versión del instalador pueda utilizarse tanto para una instalación nueva como para actualizar una instalación existente.

## Reglas de publicación

* Las ramas de trabajo ejecutan validaciones de CI.
* Los Pull Requests deben ejecutar las pruebas antes de ser integrados a `main`.
* `main` debe mantenerse en un estado que pueda ser construido y probado.
* Cuando exista el proceso de packaging para Windows, un push válido a `main` podrá producir un artefacto de prueba del instalador.
* Solo un tag semántico `vX.Y.Z` publicado desde `main` crea una release.
* La release debe incluir notas con cambios funcionales, migraciones requeridas, respaldo y procedimiento de rollback.
* No se publica una release si fallan Black, las pruebas, el smoke test o las pruebas del artefacto Windows.
* Una migración nueva requiere su prueba de actualización antes de crear el tag.
* El artefacto de distribución no debe contener `instance/` ni datos de usuario.

## Versionamiento

Las releases utilizarán versionamiento semántico:

```text
vMAJOR.MINOR.PATCH
```

Por ejemplo:

```text
v1.0.0
v1.1.0
v1.1.1
```

El tag identifica de manera inmutable la versión del código utilizada para generar el instalador.

La versión de la aplicación y la versión del esquema de la base de datos son conceptos relacionados pero independientes. Una versión de aplicación puede no requerir una migración de datos, mientras que una versión que modifique el esquema deberá incluir las migraciones correspondientes.

## Criterios de aceptación para la primera release actualizable

Antes de distribuir una versión que pueda actualizar instalaciones existentes deben existir:

1. Alembic configurado y una revisión inicial aplicada a instalaciones nuevas y existentes.

2. Un comando único de migración utilizado por el instalador/actualizador.

3. Backups y restauración probados.

4. Un smoke test automatizado de arranque y lectura.

5. Un proceso de build capaz de producir el ejecutable o instalador de Windows.

6. Un artefacto de distribución que excluya los datos de usuario.

7. Una prueba de actualización utilizando una copia real anonimizada de una instalación existente.

8. Una prueba de instalación desde cero en Windows.

9. Una prueba que confirme que una actualización conserva la base de datos y los archivos digitales.

10. Una GitHub Release versionada mediante un tag `vX.Y.Z` que contenga el instalador de Windows.
