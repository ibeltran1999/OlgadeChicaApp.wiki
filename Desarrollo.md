# Entorno de desarrollo

## 1. Objetivo

Esta página describe el entorno necesario para desarrollar la Plataforma Olga de Chica y los pasos generales para preparar una máquina de desarrollo.

El entorno está orientado al desarrollo de una aplicación web implementada en **Python**, utilizando **Flask** y **SQLAlchemy**.

El desarrollo de la plataforma utiliza **Test-Driven Development (TDD)** como práctica para orientar la implementación de las funcionalidades a partir de comportamientos verificables.

Esta página documenta:

* Herramientas necesarias.
* Lenguaje y versión de Python.
* Entorno virtual.
* Dependencias principales.
* Configuración básica del proyecto para desarrollo.
* Ejecución de la aplicación durante el desarrollo.
* Uso de TDD como práctica de desarrollo.

La estructura interna del código se documenta en **[Estructura del proyecto](Estructura-del-proyecto)**.

El flujo de trabajo y las convenciones de Git se documentan en **[Flujo de trabajo Git](Flujo-de-trabajo-Git)**.

La estrategia de pruebas y la aplicación detallada de TDD se documentan en **[Pruebas](Pruebas)**.

---

## 2. Herramientas de desarrollo

El desarrollo de la plataforma requiere las siguientes herramientas principales:

| Herramienta                | Propósito                                                  |
| -------------------------- | ---------------------------------------------------------- |
| **Python**                 | Lenguaje principal de desarrollo.                          |
| **pip**                    | Gestión de paquetes y dependencias de Python.              |
| **venv**                   | Creación de entornos virtuales independientes.             |
| **Flask**                  | Framework para el desarrollo de la aplicación web.         |
| **SQLAlchemy**             | Mapeo objeto-relacional y acceso a la persistencia.        |
| **Git**                    | Control de versiones.                                      |
| **GitHub**                 | Repositorio remoto y colaboración.                         |
| **IDE / Editor de código** | Edición y navegación del código fuente.                    |
| **Navegador web**          | Ejecución y visualización de la interfaz de la aplicación. |

---

## 3. Python

Python es el lenguaje principal utilizado para el desarrollo de la plataforma.

La aplicación utiliza Python para implementar:

* Lógica de aplicación.
* Modelo de dominio.
* Controladores.
* Persistencia.
* Integración entre los diferentes módulos.

Se recomienda utilizar una versión de Python compatible con las dependencias definidas por el proyecto.

La versión utilizada por el equipo debe mantenerse documentada y consistente entre los diferentes entornos de desarrollo.

Para verificar la versión instalada:

```bash
python --version
```

En sistemas donde Python se ejecuta mediante `python3`:

```bash
python3 --version
```
### 3.1 Formateo y estilo de codigo
Para mantener un código consistente y legible, el proyecto utilizará **Black** como herramienta obligatoria de formato en Python.

**Black** automatiza el formateo del código y aplica una convención compatible con **PEP 8**, reduciendo las diferencias entre desarrolladores y evitando discusiones sobre estilo de escritura.
Con el entorno virtual activado:

```bash
pip install black
```
### 3.2 Uso 
Para formatear todo el codigo del proyecto:
```bash
black .
```
### 3.3 Regla del proyecto
Todo cambio realizado en archivos Python debe pasar la validación de Black antes de integrarse al repositorio.

Esto garantiza que el código se mantenga uniforme, legible y alineado con las buenas prácticas de estilo de Python según PEP 8.

---

## 4. Entorno virtual

El proyecto utiliza un entorno virtual de Python para aislar sus dependencias de otros proyectos instalados en la máquina.

Esto evita que las versiones de las bibliotecas utilizadas por la plataforma interfieran con otros proyectos.

### Crear el entorno virtual

Desde el directorio raíz del proyecto:

```bash
python -m venv .venv
```

En sistemas donde se utiliza `python3`:

```bash
python3 -m venv .venv
```

### Activar el entorno virtual

#### Linux / macOS

```bash
source .venv/bin/activate
```

#### Windows

```powershell
.venv\Scripts\activate
```

Una vez activado, la terminal debe indicar que se está utilizando el entorno virtual.

## 5. Instalación de dependencias

Las dependencias del proyecto se gestionan mediante un archivo de requisitos.

Con el entorno virtual activado:

```bash
pip install -r requirements.txt
```

Entre las principales dependencias del proyecto se encuentran las utilizadas para:

* Flask.
* SQLAlchemy.
* Manejo de la base de datos.
* Generación de vistas.
* Pruebas automatizadas.
* Otras funcionalidades requeridas por la aplicación.

Las versiones concretas deben estar definidas en el archivo `requirements.txt` para facilitar la reproducción del entorno.

---

## 6. Configuración básica del entorno

Antes de ejecutar la aplicación, el entorno debe contar con las condiciones necesarias para que Flask pueda iniciar correctamente.

La configuración específica utilizada por el proyecto debe mantenerse separada del código fuente cuando corresponda.

Los valores dependientes del entorno de desarrollo no deben incorporarse directamente en los módulos de negocio.

> **Nota:** La configuración detallada de la aplicación no se desarrolla en esta página. Esta sección únicamente establece que el proyecto debe contar con los parámetros necesarios para su ejecución.

---

## 7. Preparación inicial del proyecto

Una vez instalado Python y creado el entorno virtual, el flujo general para preparar el proyecto es:

```text
Clonar repositorio
       ↓
Crear entorno virtual
       ↓
Activar entorno virtual
       ↓
Instalar dependencias
       ↓
Preparar entorno de ejecución
       ↓
Ejecutar aplicación
```

Por ejemplo:

```bash
git clone <URL_DEL_REPOSITORIO>
cd <DIRECTORIO_DEL_PROYECTO>

python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

El flujo específico para trabajar con ramas, commits, integración de cambios y sincronización con el repositorio remoto se encuentra en:

**[Flujo de trabajo Git](Flujo-de-trabajo-Git)**

---

## 8. Ejecución de la aplicación

Durante el desarrollo, Flask proporciona el servidor necesario para ejecutar la aplicación web.

Una vez preparado el entorno, la aplicación puede iniciarse mediante el mecanismo definido por el proyecto.

Por ejemplo:

```bash
flask run
```

o mediante el punto de entrada definido para la aplicación:

```bash
python <archivo_de_entrada>.py
```

Cuando la aplicación se encuentra en ejecución, Flask proporciona una dirección local para acceder a ella desde un navegador.

Por ejemplo:

```text
http://127.0.0.1:5000
```

El navegador permite interactuar con la interfaz mientras Flask procesa las solicitudes y ejecuta la lógica correspondiente.

---

## 9. Desarrollo guiado por pruebas (TDD)

El desarrollo de la plataforma utiliza **Test-Driven Development (TDD)** como práctica para orientar la implementación de funcionalidades.

El ciclo general utilizado es:

```text
        ┌──────────────┐
        │     RED      │
        │ Escribir una │
        │ prueba que   │
        │ debe fallar  │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │    GREEN     │
        │ Implementar  │
        │ lo necesario │
        │ para pasar   │
        │ la prueba    │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │  REFACTOR    │
        │ Mejorar el   │
        │ código sin   │
        │ cambiar su   │
        │ comportamiento│
        └──────┬───────┘
               │
               └──────────► Repetir
```

En términos generales, cada funcionalidad se desarrolla comenzando por la definición de un comportamiento esperado, expresado mediante una prueba. Posteriormente se implementa el código mínimo necesario para satisfacerla y finalmente se refactoriza manteniendo el comportamiento.

Por ejemplo, para una regla del dominio como el máximo de tres tags por filmina:

```text
Comportamiento esperado
        ↓
Escribir prueba
        ↓
RED
        ↓
Implementar regla
        ↓
GREEN
        ↓
Refactorizar
```

La estrategia completa de pruebas, incluyendo las herramientas utilizadas y la organización de las pruebas, se encuentra documentada en:

**[Pruebas](Pruebas)**

---

## 10. Flujo general de desarrollo

El entorno de desarrollo se utiliza siguiendo un ciclo general:

```text
1. Obtener el código actualizado
            ↓
2. Activar entorno virtual
            ↓
3. Definir comportamiento esperado
            ↓
4. Escribir prueba
            ↓
5. Implementar funcionalidad
            ↓
6. Ejecutar pruebas
            ↓
7. Refactorizar
            ↓
8. Ejecutar la aplicación
            ↓
9. Registrar los cambios en Git
```

Este flujo combina las prácticas de **TDD** con el flujo de trabajo de control de versiones utilizado por el equipo.

Las actividades relacionadas específicamente con Git se encuentran documentadas en:

**[Flujo de trabajo Git](Flujo-de-trabajo-Git)**

---

## 11. Editor de código

El proyecto puede desarrollarse utilizando cualquier editor o IDE compatible con Python.

Se recomienda contar con soporte para:

* Python.
* Autocompletado.
* Navegación entre archivos.
* Detección de errores.
* Integración con Git.
* Ejecución de comandos desde la terminal.
* Ejecución de las pruebas automatizadas.

El editor utilizado por cada integrante no constituye una dependencia de la aplicación y, por lo tanto, puede variar entre desarrolladores.

---

## 12. Consideraciones para el entorno de desarrollo

Para mantener un entorno reproducible entre los integrantes del equipo:

* Utilizar una versión compatible de Python.
* Utilizar un entorno virtual independiente.
* Instalar las dependencias definidas por el proyecto.
* No incluir el entorno virtual dentro del repositorio.
* Mantener las dependencias actualizadas de manera controlada.
* Evitar instalar dependencias directamente en el entorno global de Python.
* Mantener separado el código fuente de archivos generados durante la ejecución.

El directorio del entorno virtual, por ejemplo `.venv`, debe excluirse del control de versiones mediante `.gitignore`.

---

## 13. Relación con la documentación de desarrollo

Esta página forma parte de la documentación general de desarrollo y se complementa con:

* **[Estructura del proyecto](Estructura-del-proyecto)** — describe la organización de directorios, módulos y archivos del código fuente.
* **[Flujo de trabajo Git](Flujo-de-trabajo-Git)** — describe el proceso utilizado para desarrollar, integrar y versionar cambios.
* **[Pruebas](Pruebas)** — describe la estrategia de pruebas y la aplicación detallada de TDD.

