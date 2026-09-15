# Instalación y distribución

> Definición de la estrategia para distribuir la Plataforma Olga de Chica como una aplicación instalable para Windows.

## 1. Objetivo

La plataforma será distribuida para **Windows** como una aplicación instalable.

El objetivo de la distribución es permitir que un usuario final pueda instalar y utilizar la plataforma sin necesidad de configurar manualmente:

* Python.
* El entorno virtual.
* Flask.
* SQLAlchemy.
* Las demás dependencias del proyecto.
* La estructura de directorios de la aplicación.

La distribución deberá proporcionar una experiencia de instalación sencilla, de manera que el usuario pueda instalar la aplicación y posteriormente ejecutarla desde Windows.

---

## 2. Formato de distribución

La aplicación se distribuirá para Windows mediante un **instalador**, que incluirá el ejecutable de la aplicación.

El producto final tendrá conceptualmente la siguiente estructura:

```text
Instalador de Windows
        │
        ├── Ejecutable de la aplicación (.exe)
        ├── Archivos necesarios de la aplicación
        ├── Dependencias empaquetadas
        └── Configuración inicial
```

El usuario no deberá tener que ejecutar directamente archivos `.py` para iniciar la plataforma.

El objetivo es que el usuario pueda realizar una instalación convencional de Windows y posteriormente iniciar la aplicación mediante un acceso directo o desde el menú de inicio.

---

## 3. Arquitectura de ejecución local

Aunque la aplicación será distribuida como un `.exe`, internamentxe continuará utilizando la arquitectura definida para el proyecto.

El flujo de ejecución será:

```text
Usuario
   │
   ↓
Ejecutable de Windows (.exe)
   │
   ↓
Aplicación Flask local
   │
   ↓
Navegador web
   │
   ↓
http://localhost:<puerto>
```

El navegador se utilizará como interfaz de usuario, mientras que Flask ejecutará la lógica de la aplicación localmente.

Por tanto, el `.exe` no representa únicamente una interfaz gráfica. Su función principal será **iniciar y administrar la ejecución local de la aplicación**.

---

## 4. Funcionamiento sin Internet

La plataforma deberá poder utilizarse **localmente y sin conexión a Internet para sus funcionalidades normales**.

El funcionamiento básico será:

```text
Windows
   │
   ├── Aplicación .exe
   │
   ├── Base de datos local
   │
   ├── Archivos digitales de la colección
   │
   └── Navegador
```

La conexión a Internet no será necesaria para:

* Registrar filminas.
* Registrar bocetos.
* Registrar recursos.
* Gestionar tags.
* Consultar la colección.
* Buscar y filtrar.
* Consultar relaciones.
* Visualizar el grafo.
* Crear y consultar agrupaciones de material.

Las funcionalidades que dependan de servicios externos, como el **poblamiento inicial asistido por IA**, podrán requerir conectividad cuando sean utilizadas.

---

## 5. Responsabilidades del instalador

El instalador deberá encargarse de preparar el entorno necesario para ejecutar la aplicación.

Entre sus responsabilidades estarán:

* Instalar los archivos de la aplicación.
* Instalar o preparar el ejecutable.
* Crear los directorios necesarios.
* Preparar la configuración inicial.
* Crear los accesos directos correspondientes.
* Configurar la ubicación de los datos de usuario cuando sea necesario.
* Permitir la desinstalación de la aplicación.

El instalador no deberá requerir que el usuario configure manualmente el entorno Python.

---

## 6. Separación entre programa y datos

Una consideración importante de la distribución será separar los archivos de la aplicación de los datos generados por el usuario.

Conceptualmente:

```text
Aplicación
│
├── Archivos del programa
│
└── Datos del usuario
    ├── Base de datos
    ├── Archivos digitales
    └── Configuración
```

Los datos de la colección no deberán almacenarse dentro de los archivos que serán reemplazados durante una actualización de la aplicación.

Esta separación permitirá:

* Actualizar la aplicación sin eliminar la colección.
* Desinstalar el programa sin perder necesariamente los datos.
* Realizar copias de seguridad de la colección independientemente del programa.
* Mantener los datos del usuario separados del código.

La ubicación concreta de estos directorios se definirá durante la implementación.

---

## 7. Ejecución de la aplicación

Al ejecutar la aplicación desde Windows, el ejecutable deberá iniciar los servicios locales necesarios para la plataforma.

El flujo esperado será:

```text
Usuario ejecuta Plataforma Olga de Chica
              │
              ↓
          Aplicación .exe
              │
              ↓
       Inicia servidor Flask
              │
              ↓
      Disponible en localhost
              │
              ↓
       Abre el navegador
              │
              ↓
        Interfaz de usuario
```

El usuario no debería necesitar iniciar manualmente Flask desde una terminal.

---

## 8. Empaquetado de la aplicación

Durante el proceso de construcción de la distribución se deberá convertir la aplicación Python en un ejecutable para Windows.

El proceso general será:

```text
Código fuente
     │
     ↓
Dependencias
     │
     ↓
Proceso de empaquetado
     │
     ↓
Ejecutable Windows (.exe)
     │
     ↓
Instalador
     │
     ↓
Distribución
```

La herramienta concreta utilizada para generar el ejecutable se definirá durante la implementación.

Como parte del desarrollo podrán evaluarse herramientas de empaquetado de aplicaciones Python para Windows, seleccionando aquella que proporcione una distribución estable y adecuada para las necesidades del proyecto.

---

## 9. Estructura conceptual de la instalación

La instalación deberá producir una estructura equivalente a:

```text
Equipo Windows
│
├── Archivos de aplicación
│   ├── ejecutable
│   ├── librerías
│   └── recursos
│
└── Datos de usuario
    ├── base de datos
    ├── archivos digitales
    └── configuración
```

La ubicación física exacta dependerá de la estrategia de instalación que se adopte.

No se deberá asumir que la aplicación será instalada en una ubicación donde el usuario tenga permisos de escritura para almacenar la colección.

---

## 10. Base de datos en la distribución

La aplicación utilizará una base de datos local para almacenar los metadatos y relaciones de la colección.

La instalación deberá permitir que la aplicación cree o inicialice la base de datos cuando sea necesario.

El comportamiento esperado será:

```text
Primera ejecución
      │
      ↓
¿Existe base de datos?
      │
   ┌──┴──┐
   │     │
  NO    SÍ
   │     │
   ↓     ↓
Crear   Utilizar
DB      DB existente
```

La base de datos deberá almacenarse en el espacio destinado a los datos del usuario y no dentro del ejecutable.

---

## 11. Archivos digitales

Los archivos digitales asociados a la colección deberán almacenarse fuera del ejecutable.

La aplicación conservará en la base de datos los metadatos necesarios para identificar cada archivo, mientras que el contenido digital permanecerá en el sistema de archivos.

Conceptualmente:

```text
Base de datos
│
└── Archivo
    ├── nombre
    ├── tipo MIME
    └── ubicación
             │
             ↓
       Sistema de archivos
             │
             └── archivo digital
```

Esto permitirá administrar colecciones que contengan archivos de gran tamaño sin incorporarlos dentro del ejecutable.

---

## 12. Actualizaciones

Las actualizaciones de la aplicación deberán diseñarse de manera que no sobrescriban los datos de la colección.

El principio será:

```text
Actualización de programa
        │
        ├── Actualizar código
        ├── Actualizar dependencias
        └── Mantener datos
              │
              ├── Base de datos
              └── Archivos digitales
```

Cuando una actualización requiera modificaciones de la estructura de la base de datos, deberán utilizarse mecanismos de migración para actualizarla de manera controlada.

Las migraciones deberán preservar los datos existentes siempre que sea técnicamente posible.

---

## 13. Desinstalación

El instalador deberá proporcionar un mecanismo convencional de desinstalación de Windows.

La desinstalación deberá distinguir entre:

* Archivos de la aplicación.
* Datos de usuario.
* Archivos digitales de la colección.

La eliminación de los datos de usuario deberá realizarse de manera explícita y controlada, evitando que una desinstalación normal elimine accidentalmente la colección.

---

## 14. Seguridad de los datos

La distribución deberá considerar que la base de datos y los archivos digitales pueden representar información valiosa de la colección.

Por esta razón:

* Los datos de usuario estarán separados de los archivos de la aplicación.
* La aplicación no deberá eliminar automáticamente información de la colección.
* Las actualizaciones no deberán sobrescribir los datos.
* Los archivos digitales no deberán formar parte del ejecutable.
* Se deberá facilitar la realización de copias de seguridad.

La estrategia de copias de seguridad podrá definirse posteriormente como parte de la evolución del proyecto.

---

## 15. Configuración de desarrollo frente a distribución

La configuración utilizada durante el desarrollo será diferente de la configuración de distribución.

### Desarrollo

Durante el desarrollo se podrá utilizar:

```text
Python
    ↓
Entorno virtual
    ↓
Flask
    ↓
Código fuente
    ↓
Base de datos de desarrollo/pruebas
```

### Distribución

El usuario final utilizará:

```text
Windows
    ↓
Instalador
    ↓
Aplicación .exe
    ↓
Flask local empaquetado
    ↓
Base de datos de usuario
```

El usuario final no deberá necesitar conocer ni administrar la estructura interna utilizada durante el desarrollo.

---

## 16. Proceso de construcción de la distribución

La generación de una versión distribuible seguirá conceptualmente el siguiente proceso:

```text
Código fuente
      ↓
Ejecutar pruebas
      ↓
Verificar aplicación
      ↓
Construir ejecutable
      ↓
Probar ejecutable
      ↓
Construir instalador
      ↓
Realizar instalación limpia
      ↓
Validar funcionamiento
      ↓
Crear versión distribuible
```

Una versión no deberá considerarse lista para distribución únicamente porque el código fuente funcione durante el desarrollo.

La aplicación deberá validarse también desde el punto de vista de instalación y ejecución como producto independiente.

---

## 17. Pruebas de distribución

Además de las pruebas unitarias, de integración y funcionales, se realizarán pruebas específicas sobre la distribución.

Se deberá verificar:

* Instalación en un equipo Windows limpio.
* Creación correcta de directorios.
* Inicio de la aplicación.
* Apertura de la interfaz.
* Creación de la base de datos.
* Persistencia de información.
* Asociación de archivos digitales.
* Cierre y reinicio de la aplicación.
* Actualización sin pérdida de datos.
* Desinstalación.
* Conservación de los datos del usuario.
* Funcionamiento sin conexión a Internet para las funciones normales.

---

## 18. Criterio de aceptación de la distribución

Una versión podrá considerarse distribuible cuando un usuario pueda:

1. Recibir el instalador.
2. Instalar la aplicación en Windows.
3. Ejecutarla sin instalar Python manualmente.
4. Acceder a la interfaz desde el navegador.
5. Crear y consultar información.
6. Asociar archivos digitales.
7. Cerrar y volver a abrir la aplicación sin perder información.
8. Utilizar las funciones normales sin conexión a Internet.
9. Actualizar la aplicación sin perder los datos existentes.

---

## 19. Evolución de la distribución

La estrategia inicial estará orientada a una distribución para **Windows**.

Posteriormente podrían evaluarse:

* Firma digital del ejecutable.
* Actualizaciones automáticas.
* Instalador con diferentes opciones de configuración.
* Copias de seguridad automatizadas.
* Distribución para otros sistemas operativos.
* Integración con mecanismos de distribución empresarial.

Estas funcionalidades no forman parte del alcance inicial y se incorporarán únicamente si las necesidades del proyecto lo justifican.

---

## 20. Relación con otras páginas

* [Arquitectura](Arquitectura)
* [Diseño técnico](Diseno-tecnico)
* [Estructura del proyecto](Estructura-del-proyecto)
* [Desarrollo](Desarrollo)
* [Pruebas](Pruebas)
* [Flujo de trabajo Git](Flujo-de-trabajo-Git)
