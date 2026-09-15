# Estructura del proyecto

> **Borrador:** esta página propone una organización física para el repositorio. Debe ajustarse cuando exista la implementación inicial y validarse junto con el equipo.

## 1. Propósito

Esta página describe dónde se ubican los archivos del proyecto y qué tipo de contenido corresponde a cada directorio.

No define la arquitectura de la aplicación ni vuelve a describir las responsabilidades de sus capas. Para esas decisiones, consultar [Arquitectura](Arquitectura) y [Diseño técnico](Diseno-tecnico). Tampoco sustituye las instrucciones para preparar el entorno, ejecutar la aplicación o aplicar TDD, que se encuentran en [Configuración del entorno](Desarrollo).

## 2. Estructura propuesta

```text
plataforma-olga/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── presentation/
│   │   ├── controllers/
│   │   ├── templates/
│   │   └── static/
│   │       ├── css/
│   │       ├── js/
│   │       └── images/
│   ├── application/
│   │   ├── filminas/
│   │   ├── bocetos/
│   │   ├── recursos/
│   │   ├── tags/
│   │   ├── busqueda/
│   │   ├── relaciones/
│   │   └── selecciones/
│   ├── domain/
│   └── persistence/
│       ├── models/
│       ├── repositories/
│       └── files/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── functional/
├── migrations/
├── scripts/
├── instance/
│   └── .gitkeep
├── requirements.txt
├── .env.example
├── .gitignore
├── run.py
└── README.md
```

La lista es orientativa. Un directorio solo debe incorporarse cuando exista una responsabilidad o un conjunto de archivos que justifique su presencia.

## 3. Directorios versionados

### `app/`

Contiene el código fuente de la aplicación. Los módulos ejecutables, las plantillas y los recursos estáticos deben permanecer dentro de este directorio, organizados según la estructura aprobada para el proyecto.

### `tests/`

Contiene las pruebas automatizadas. La organización recomendada es:

| Directorio | Contenido |
| --- | --- |
| `unit/` | Pruebas aisladas de componentes pequeños, sin servicios externos. |
| `integration/` | Pruebas que verifican la colaboración entre módulos o con la persistencia. |
| `functional/` | Pruebas de flujos observables de la aplicación. |

Las reglas para diseñar y ejecutar las pruebas se documentan en [Pruebas](Pruebas).

### `migrations/`

Almacena las migraciones necesarias para evolucionar el esquema de la base de datos. No debe utilizarse para guardar datos de la colección ni archivos digitales.

### `scripts/`

Agrupa comandos auxiliares para tareas de desarrollo, mantenimiento o preparación de datos. Los scripts no deben contener reglas de negocio que pertenezcan a `app/`.

### Archivos de configuración del repositorio

* `requirements.txt` declara las dependencias instalables.
* `.env.example` documenta los nombres de las variables necesarias sin incluir valores sensibles.
* `.gitignore` excluye el entorno virtual, archivos temporales, credenciales, bases de datos locales y otros artefactos generados.
* `run.py` puede servir como punto de entrada local si esa convención se mantiene en la implementación.
* `README.md` contiene instrucciones breves para comenzar; la explicación completa del entorno se mantiene en la wiki.

## 4. Datos y archivos generados

### `instance/`

Contiene información propia de una instalación local, como la base de datos SQLite, configuraciones locales o índices generados. Su contenido no debe versionarse, salvo archivos vacíos de referencia como `.gitkeep`.

### Archivos digitales de la colección

Los archivos digitales de la colección deben almacenarse fuera del código fuente y de los directorios versionados. La aplicación debe conservar la referencia necesaria para localizarlos sin asumir que forman parte del repositorio.

La separación entre metadatos y archivos digitales es una decisión funcional y técnica ya documentada en [Requisitos](Requisitos) y [Diseño técnico](Diseno-tecnico).

## 5. Criterios para añadir archivos

1. Ubicar cada archivo en el directorio que corresponda a su responsabilidad principal.
2. Mantener las pruebas cerca de la funcionalidad que verifican dentro de `tests/`, sin copiar código de producción.
3. No colocar lógica de negocio en controladores, plantillas, scripts de mantenimiento ni archivos de configuración.
4. No guardar credenciales, bases de datos locales, archivos subidos ni resultados temporales en directorios versionados.
5. Crear un subdirectorio funcional solo cuando ayude a separar una responsabilidad real; evitar directorios vacíos o creados por anticipado.
6. Cuando un cambio introduzca una nueva convención de estructura, actualizar esta página y el mecanismo de arranque afectado.

## 6. Archivos excluidos del repositorio

Como mínimo, `.gitignore` debería excluir:

```text
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.coverage
.env
instance/*
```

Si `instance/` necesita conservarse en el repositorio como directorio, puede mantenerse únicamente su archivo `.gitkeep`.

## 7. Estado de la propuesta

La estructura anterior es un punto de partida y no representa todavía un inventario de archivos existentes. Debe considerarse confirmada cuando:

* la aplicación tenga su estructura inicial implementada;
* el punto de entrada y la configuración hayan sido probados;
* las pruebas puedan ejecutarse desde la raíz del proyecto; y
* el equipo haya acordado qué contenido local queda fuera del control de versiones.
