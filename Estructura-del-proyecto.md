# Estructura del proyecto

> **Nota:** esta página define la organización física del repositorio y está orientada a facilitar el desarrollo y mantenimiento del proyecto por un único desarrollador. La estructura debe evolucionar de acuerdo con las necesidades reales de implementación, evitando incorporar directorios o componentes antes de que sean necesarios.

## 1. Propósito

Esta página describe dónde se ubican los archivos del proyecto y qué tipo de contenido corresponde a cada directorio.

La estructura busca mantener una separación clara de responsabilidades sin introducir una cantidad innecesaria de módulos, configuraciones o niveles de organización que dificulten el desarrollo individual.

No define la arquitectura de la aplicación ni vuelve a describir las responsabilidades de sus capas. Para esas decisiones, consultar [Arquitectura](Arquitectura) y [Diseño técnico](Diseno-tecnico).

Tampoco sustituye las instrucciones para preparar el entorno, ejecutar la aplicación o aplicar TDD, que se encuentran en [Configuración del entorno](Desarrollo).

---

## 2. Principios de organización

La estructura del proyecto seguirá los siguientes principios:

1. **Simplicidad:** mantener la menor cantidad de archivos y directorios necesaria para implementar las funcionalidades.
2. **Separación de responsabilidades:** mantener diferenciadas las capas de presentación, aplicación, dominio y persistencia.
3. **Evolución incremental:** crear nuevos módulos o directorios cuando exista una necesidad concreta.
4. **Trazabilidad:** relacionar, cuando sea posible, las funcionalidades implementadas con sus historias de usuario y pruebas.
5. **Desarrollo individual:** evitar estructuras de ramas, módulos o procesos que aporten complejidad innecesaria para un único desarrollador.
6. **Código versionado, datos separados:** mantener el código fuente bajo control de versiones y los datos generados por la aplicación fuera del repositorio.
7. **Cambios pequeños:** procurar que cada cambio corresponda a una funcionalidad, corrección o refactorización identificable.

---

## 3. Estructura propuesta

```text
plataforma-olga/
│
├── app/
│   ├── __init__.py
│   │
│   ├── presentation/
│   │   ├── controllers/
│   │   ├── templates/
│   │   └── static/
│   │       ├── css/
│   │       ├── js/
│   │       └── images/
│   │
│   ├── application/
│   │   ├── filminas/
│   │   ├── bocetos/
│   │   ├── recursos/
│   │   ├── tags/
│   │   ├── busqueda/
│   │   ├── relaciones/
│   │   └── selecciones/
│   │
│   ├── domain/
│   │   ├── filmina.py
│   │   ├── boceto.py
│   │   ├── recurso.py
│   │   ├── tag.py
│   │   └── archivo.py
│   │
│   └── persistence/
│       ├── models/
│       ├── repositories/
│       └── files/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── functional/
│
├── migrations/
├── scripts/
├── instance/
│   └── .gitkeep
│
├── requirements.txt
├── .env.example
├── .gitignore
├── run.py
└── README.md
```

Esta estructura es una referencia inicial. Un directorio solo debe incorporarse cuando exista una responsabilidad o un conjunto de archivos que justifique su presencia.

Por ejemplo, no es necesario crear un módulo independiente únicamente porque esté contemplado en el diseño futuro si todavía no existe código que implementar allí.

---

# 4. Código de la aplicación

## `app/`

Contiene el código fuente principal de la aplicación.

La organización interna refleja las capas definidas en la arquitectura:

```text
app/
├── presentation/
├── application/
├── domain/
└── persistence/
```

La aplicación debe mantener estas responsabilidades separadas, pero sin crear subdivisiones innecesarias dentro de cada capa.

---

## `app/presentation/`

Contiene los elementos mediante los cuales el usuario interactúa con la aplicación.

```text
presentation/
├── controllers/
├── templates/
└── static/
```

### `controllers/`

Contiene los controladores y rutas de Flask.

Los controladores reciben las solicitudes del usuario y delegan las operaciones a la capa de aplicación.

No deben concentrar las reglas de negocio.

### `templates/`

Contiene las plantillas HTML utilizadas por Flask/Jinja.

Las vistas pueden organizarse por funcionalidad cuando el número de archivos lo justifique:

```text
templates/
├── filminas/
├── bocetos/
├── recursos/
├── tags/
├── busqueda/
├── relaciones/
├── selecciones/
└── importacion/
```

### `static/`

Contiene los recursos estáticos de la interfaz:

```text
static/
├── css/
├── js/
└── images/
```

---

# 5. Capa de aplicación

## `app/application/`

Contiene los casos de uso y servicios que coordinan las operaciones de la aplicación.

```text
application/
├── filminas/
├── bocetos/
├── recursos/
├── tags/
├── busqueda/
├── relaciones/
└── selecciones/
```

La organización por funcionalidad permite que el desarrollador pueda localizar rápidamente el código relacionado con una historia de usuario.

Por ejemplo:

```text
application/
└── filminas/
    ├── crear_filmina.py
    ├── consultar_filmina.py
    └── actualizar_filmina.py
```

No es obligatorio crear un archivo diferente para cada operación desde el inicio. Si una funcionalidad es pequeña, puede permanecer en un único módulo hasta que su tamaño justifique dividirla.

---

# 6. Capa de dominio

## `app/domain/`

Contiene las entidades y reglas fundamentales del dominio.

```text
domain/
├── filmina.py
├── boceto.py
├── recurso.py
├── tag.py
└── archivo.py
```

Las principales entidades son:

| Clase     | Representa                                        |
| --------- | ------------------------------------------------- |
| `Filmina` | Una filmina perteneciente a la colección          |
| `Boceto`  | Un boceto relacionado con una obra                |
| `Recurso` | Un recurso asociado a un elemento de la colección |
| `Tag`     | Una categoría reutilizable                        |
| `Archivo` | Información asociada a un archivo digital         |

Las reglas propias del dominio deben permanecer en esta capa.

Por ejemplo:

```text
Una filmina no puede tener más de 3 tags.
```

Esta regla no debe depender de Flask, HTML, SQLAlchemy ni de una determinada interfaz.

---

# 7. Capa de persistencia

## `app/persistence/`

Contiene los mecanismos para almacenar y recuperar información.

```text
persistence/
├── models/
├── repositories/
└── files/
```

### `models/`

Contiene los modelos de SQLAlchemy utilizados para representar la información almacenada en la base de datos.

### `repositories/`

Contiene las operaciones de acceso a los datos.

### `files/`

Contiene la lógica relacionada con el almacenamiento y recuperación de los archivos digitales de la colección.

La persistencia implementa el almacenamiento, pero no debe definir las reglas de negocio.

---

# 8. Pruebas

## `tests/`

Contiene las pruebas automatizadas del proyecto.

```text
tests/
├── unit/
├── integration/
└── functional/
```

| Directorio     | Propósito                                                        |
| -------------- | ---------------------------------------------------------------- |
| `unit/`        | Verificar componentes de forma aislada                           |
| `integration/` | Verificar colaboración entre componentes o acceso a persistencia |
| `functional/`  | Verificar flujos observables de la aplicación                    |

Las pruebas se desarrollarán siguiendo la práctica **TDD**:

```text
RED → GREEN → REFACTOR
```

La estrategia detallada de pruebas se documenta en [Pruebas](Pruebas).

La organización de las pruebas debe ser suficientemente clara para que un único desarrollador pueda localizar rápidamente la prueba asociada con una funcionalidad.

---

# 9. Migraciones

## `migrations/`

Contiene las migraciones necesarias para evolucionar el esquema de la base de datos.

Las migraciones permiten modificar la estructura de la base de datos sin tener que reconstruir manualmente el esquema cada vez que cambia el modelo.

Este directorio no debe utilizarse para almacenar:

* datos de la colección;
* archivos digitales;
* bases de datos locales;
* resultados de procesamiento.

---

# 10. Scripts auxiliares

## `scripts/`

Contiene scripts utilizados para tareas puntuales de desarrollo o mantenimiento.

Por ejemplo:

```text
scripts/
├── inicializar_datos.py
└── mantenimiento.py
```

Los scripts deben permanecer pequeños y tener una finalidad concreta.

No deben convertirse en una segunda capa de aplicación ni contener reglas de negocio que deberían pertenecer a `app/`.

Como desarrollador único, se prioriza evitar la creación de scripts auxiliares cuando una operación puede realizarse directamente mediante las herramientas normales del proyecto.

---

# 11. Datos locales

## `instance/`

Contiene información específica de la instalación local.

Por ejemplo:

```text
instance/
├── database.sqlite
└── ...
```

Su contenido no debe formar parte del control de versiones.

Este directorio permite mantener separados:

```text
Código del proyecto
        │
        └── Git
             │
             ▼
       Código versionado


Datos de la aplicación
        │
        └── instance/
             │
             ├── Base de datos
             └── Configuración local
```

Esta separación es especialmente importante para facilitar el desarrollo individual y evitar que cambios de código sobrescriban accidentalmente información local.

---

# 12. Archivos digitales de la colección

Los archivos digitales de la colección no deben almacenarse dentro del repositorio Git.

La aplicación debe conservar los metadatos y la referencia necesaria para localizar cada archivo, mientras que el contenido digital permanece en el almacenamiento destinado a los datos de la colección.

Esto permite que:

* Git controle el código fuente;
* la base de datos controle los metadatos;
* el almacenamiento de archivos conserve los documentos e imágenes.

La separación entre metadatos y archivos digitales está documentada en [Requisitos](Requisitos) y [Diseño técnico](Diseno-tecnico).

---

# 13. Archivos de configuración del repositorio

### `requirements.txt`

Declara las dependencias Python necesarias para ejecutar el proyecto.

### `.env.example`

Documenta las variables de entorno necesarias sin incluir valores sensibles.

### `.gitignore`

Excluye del repositorio los archivos generados localmente, credenciales, entornos virtuales y otros artefactos que no deben versionarse.

### `run.py`

Puede utilizarse como punto de entrada para ejecutar la aplicación durante el desarrollo.

### `README.md`

Contiene una descripción breve del proyecto y las instrucciones esenciales para comenzar.

La documentación detallada se mantiene en la Wiki.

---

# 14. Archivos excluidos del repositorio

Como mínimo, `.gitignore` debe excluir:

```text
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.coverage
.env
instance/*
```

Si es necesario conservar `instance/` como directorio, puede mantenerse únicamente mediante:

```text
instance/.gitkeep
```

Los archivos digitales de la colección tampoco deben incorporarse al repositorio.

---

# 15. Organización para un único desarrollador

El proyecto se desarrollará inicialmente con una estrategia de Git simplificada.

No se utilizará una estructura de ramas compleja con `develop`, `release` y múltiples ramas permanentes.

La estrategia será:

```text
main
 │
 ├── feature/HU-01-registrar-filmina
 ├── feature/HU-02-registrar-boceto
 ├── feature/HU-03-registrar-recurso
 └── fix/validacion-tags
```

### `main`

Representa el estado estable del proyecto.

### `feature/*`

Se utiliza para desarrollar una historia de usuario o funcionalidad concreta.

### `fix/*`

Se utiliza para corregir errores identificados durante el desarrollo.

### `hotfix/*`

Se reserva para correcciones urgentes de una versión ya distribuida. No será necesario durante las primeras etapas del proyecto salvo que aparezca una versión en uso que requiera corrección inmediata.

Las versiones estables se identificarán mediante tags:

```text
v0.1.0
v0.2.0
v1.0.0
```

El detalle del flujo Git se encuentra en [Flujo de trabajo Git](Flujo-de-trabajo-Git).

---

# 16. Relación entre historias de usuario y estructura

Siempre que sea posible, una funcionalidad debe poder rastrearse desde su historia de usuario hasta el código y las pruebas correspondientes.

Por ejemplo:

```text
HU-01 Registrar una filmina
        │
        ├───────────────┐
        ▼               ▼
application/filminas/   tests/
        │               │
        ▼               ▼
crear_filmina.py    test_filmina.py
        │
        ▼
domain/filmina.py
        │
        ▼
persistence/
```

Esta organización facilita que un único desarrollador pueda identificar:

* qué funcionalidad está implementando;
* dónde debe modificar el código;
* qué reglas de dominio están involucradas;
* qué pruebas deben crearse o actualizarse.

---

# 17. Criterios para añadir archivos o directorios

Antes de crear un nuevo archivo o directorio se debe considerar:

1. ¿Existe una responsabilidad concreta que justifique su creación?
2. ¿El archivo pertenece claramente a una de las capas existentes?
3. ¿La separación facilita realmente el mantenimiento?
4. ¿Existe suficiente código para justificar un nuevo módulo?
5. ¿La nueva estructura evita o introduce complejidad innecesaria?

Se debe evitar crear estructuras anticipadamente únicamente porque podrían ser necesarias en el futuro.

Por ejemplo, no es necesario crear:

```text
application/
└── filminas/
    ├── services/
    ├── use_cases/
    ├── interfaces/
    ├── factories/
    └── handlers/
```

si el proyecto todavía puede expresar correctamente la funcionalidad mediante una estructura más sencilla.

La estructura debe **crecer junto con el código**, no anticiparse al código.

---

# 18. Estado de la estructura

Esta estructura se considera la organización inicial propuesta para el proyecto.

Se considerará validada progresivamente cuando:

* la aplicación tenga implementada su estructura inicial;
* las capas principales puedan ejecutarse correctamente;
* las pruebas puedan ejecutarse desde la raíz del proyecto;
* la base de datos pueda inicializarse mediante el mecanismo definido;
* el flujo de desarrollo con ramas `feature/*` y `fix/*` funcione correctamente;
* los datos locales permanezcan fuera del control de versiones.

La estructura debe actualizarse cuando una decisión de implementación estable modifique la organización del proyecto.

El objetivo no es mantener una estructura rígida, sino proporcionar una organización **simple, trazable y sostenible para el desarrollo individual**.
