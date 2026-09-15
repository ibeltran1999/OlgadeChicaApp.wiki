# Arquitectura

## 1. Objetivo

La arquitectura de la Plataforma Olga de Chica busca proporcionar una estructura modular que permita **sistematizar, consultar, relacionar y explorar la colección documental**, manteniendo separadas las responsabilidades de presentación, lógica de aplicación, dominio y persistencia.

La arquitectura busca facilitar:

* El mantenimiento y evolución de la plataforma.
* La separación de responsabilidades.
* La integridad de la información de la colección.
* La conservación de la procedencia de los materiales.
* La incorporación de nuevas funcionalidades sin afectar innecesariamente las existentes.
* La operación local de la plataforma.
* La integración controlada de servicios externos, como el servicio de poblamiento asistido por IA.

---

## 2. Estilo arquitectónico

La plataforma utiliza un **monolito modular basado en capas** (*Layered Modular Monolith*).

Esto significa que la aplicación se distribuye como un único sistema, pero internamente se organiza en módulos con responsabilidades claramente delimitadas.

La estructura general está compuesta por cuatro capas:

```text
┌──────────────────────────────────────┐
│       Capa de Presentación           │
└──────────────────┬───────────────────┘
                   │
┌──────────────────▼───────────────────┐
│        Capa de Aplicación             │
└──────────────────┬───────────────────┘
                   │
┌──────────────────▼───────────────────┐
│          Capa de Dominio              │
└──────────────────┬───────────────────┘
                   │
┌──────────────────▼───────────────────┐
│        Capa de Persistencia           │
└──────────────────────────────────────┘
```

### Diagrama de arquitectura

> **[Insertar aquí imagen del diagrama de arquitectura por capas]**
>
> `![Diagrama de arquitectura](images/DiagramaComponentesOdC-V2.png)`

---

## 3. Capas de la arquitectura

### 3.1. Capa de Presentación

Es la capa encargada de la interacción entre el usuario y la plataforma.

Sus responsabilidades principales son:

* Presentar la información al usuario.
* Recibir las acciones realizadas por el usuario.
* Gestionar las solicitudes hacia la aplicación.
* Presentar los resultados de las operaciones.
* Permitir la visualización de las relaciones entre elementos.

La capa de presentación contiene la interfaz de usuario y los controladores correspondientes a las diferentes funcionalidades de la plataforma.

Esta capa **no debe contener las reglas principales del negocio**. Su función es gestionar la interacción y delegar las operaciones a la capa de aplicación.

---

### 3.2. Capa de Aplicación

La capa de aplicación contiene la lógica necesaria para **coordinar los casos de uso de la plataforma**.

Entre sus principales responsabilidades se encuentran:

* Gestionar filminas.
* Gestionar bocetos.
* Gestionar recursos.
* Gestionar tags.
* Realizar búsquedas y filtrados.
* Gestionar relaciones.
* Gestionar selecciones.
* Coordinar procesos de importación.

Esta capa recibe las solicitudes provenientes de la presentación y coordina las operaciones necesarias sobre el dominio.

Por ejemplo:

```text
Interfaz
   ↓
Controlador
   ↓
Caso de uso / Servicio de aplicación
   ↓
Dominio
```

La capa de aplicación no debe depender directamente de detalles específicos de la interfaz de usuario.

---

### 3.3. Capa de Dominio

La capa de dominio representa los conceptos fundamentales de la colección y las reglas que determinan cómo pueden relacionarse y comportarse.

Esta capa contiene el **modelo de dominio de la colección**, incluyendo sus entidades, relaciones y reglas de negocio.

Algunas de las reglas que pertenecen a esta capa son:

* Una filmina puede tener máximo tres tags.
* Un boceto puede tener máximo tres tags.
* Los tags pueden reutilizarse entre diferentes elementos.
* Los elementos pueden existir aunque no tengan un archivo digital asociado.
* Los materiales provenientes de diferentes fuentes deben conservar su independencia.
* La información no debe eliminarse automáticamente por considerarse duplicada.

El detalle del modelo de dominio se documenta en la página:

**[Modelo de dominio](Modelo-de-dominio)**

---

### 3.4. Capa de Persistencia

La capa de persistencia es responsable de almacenar y recuperar la información de la plataforma.

Se encarga de la persistencia de:

* Metadatos de los elementos.
* Relaciones entre elementos.
* Tags.
* Selecciones.
* Información asociada a archivos digitales.

También gestiona el almacenamiento de los archivos digitales asociados a los elementos de la colección.

Los detalles sobre las tecnologías utilizadas, la estructura de la base de datos y la implementación de la persistencia se documentan en:

**[Diseño técnico](Diseno-tecnico)**

---

## 4. Flujo general entre capas

Las solicitudes realizadas por el usuario siguen un flujo descendente a través de las capas de la arquitectura.

Por ejemplo, una operación de consulta puede seguir el siguiente flujo:

```text
Usuario
   ↓
Interfaz de usuario
   ↓
Controlador
   ↓
Capa de aplicación
   ↓
Capa de dominio
   ↓
Capa de persistencia
   ↓
Base de datos / archivos
```

La respuesta realiza el recorrido inverso hasta llegar nuevamente a la interfaz.

Esta separación permite que cada capa se concentre en su responsabilidad y evita que componentes de una capa superior tengan que conocer detalles internos de las capas inferiores.

---

## 5. Principios arquitectónicos

### Separación de responsabilidades

Cada componente debe tener una responsabilidad claramente definida. La interfaz, la lógica de aplicación, las reglas del dominio y la persistencia no deben mezclarse.

### Modularidad

Las funcionalidades se organizan en módulos independientes dentro del monolito. Esto facilita el mantenimiento y permite evolucionar funcionalidades de manera controlada.

### Bajo acoplamiento

Los componentes deben depender lo menos posible de detalles internos de otros componentes. Esto facilita sustituir o modificar partes del sistema.

### Alta cohesión

Cada módulo debe agrupar funcionalidades relacionadas con una misma responsabilidad.

### Integridad y trazabilidad

La arquitectura debe permitir conservar la información y la procedencia de los materiales, evitando operaciones automáticas que puedan eliminar o fusionar información sin validación.

### Operación local

La plataforma está diseñada para que sus funcionalidades normales puedan ejecutarse localmente sin depender de una conexión permanente a Internet.

### Extensibilidad

La separación en capas permite incorporar nuevas funcionalidades sin modificar innecesariamente las responsabilidades de las demás capas.

---

## 6. Decisión de utilizar un monolito modular

Se optó por un **monolito modular** debido al contexto de la plataforma y a sus necesidades actuales.

La aplicación está orientada principalmente a:

* Uso local.
* Un número limitado de usuarios.
* Gestión de una colección documental específica.
* Persistencia local.
* Distribución mediante un instalador.
* Mantenimiento sencillo.

Una arquitectura basada desde el inicio en múltiples microservicios introduciría complejidad adicional en aspectos como comunicación entre servicios, despliegue, configuración, monitoreo y manejo de errores distribuidos.

El monolito modular permite mantener una arquitectura sencilla, pero sin sacrificar la separación de responsabilidades.

Además, la existencia de límites claros entre módulos permite que, si en el futuro alguna funcionalidad requiere independencia operacional, pueda extraerse sin necesidad de rediseñar completamente el sistema.

---

## 7. Arquitectura y servicios externos

La aplicación principal mantiene su funcionamiento normal de manera local.

Los servicios externos no forman parte de las operaciones fundamentales de consulta, búsqueda, organización y exploración de la colección.

La integración con servicios externos se contempla principalmente para procesos específicos, como el **poblamiento inicial asistido por inteligencia artificial**.

El diseño y funcionamiento de este mecanismo se documenta de manera independiente en:

**[Poblamiento asistido por IA](Poblamiento-IA)**

---

## 8. Diagramas arquitectónicos

Los siguientes diagramas complementan la descripción de la arquitectura:

### Diagrama de componentes

> **[Insertar aquí imagen del diagrama de componentes]**
>
> `![Diagrama de componentes](ruta/diagrama-componentes.png)`

### Diagrama de desarrollo

> **[Insertar aquí imagen del diagrama de desarrollo]**
>
> `![Diagrama de desarrollo](ruta/diagrama-desarrollo.png)`

### Diagrama de despliegue

>`![Diagrama de despliegue](ruta/diagrama-despliegue.png)`

---

## 9. Relación con otras páginas

La arquitectura se complementa con las siguientes páginas de documentación:

* **[Modelo de dominio](Modelo-de-dominio)** — describe las entidades, relaciones y reglas del dominio.
* **[Diseño técnico](Diseno-tecnico)** — describe las tecnologías, estructura del código, persistencia e implementación.
* **[Poblamiento asistido por IA](Poblamiento-IA)** — describe el proceso de incorporación inicial de información mediante inteligencia artificial.

Estas páginas mantienen separadas las diferentes perspectivas del sistema para evitar duplicación de información y facilitar su mantenimiento.
