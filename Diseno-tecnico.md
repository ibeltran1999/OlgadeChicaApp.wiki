# Diseño técnico

## 1. Introducción

La Plataforma Olga de Chica se implementa como una **arquitectura monolítica modular**, organizada internamente mediante capas de responsabilidad.

La aplicación está desarrollada principalmente en **Python**, utilizando **Flask** como framework web y **SQLAlchemy** como herramienta de mapeo objeto-relacional (ORM).

La estructura técnica busca mantener correspondencia con la arquitectura definida para la plataforma:

```text
Presentación
     ↓
Aplicación
     ↓
Dominio
     ↓
Persistencia
```

Cada capa se implementa mediante módulos independientes, procurando mantener una separación clara entre la interacción con el usuario, la lógica de aplicación, las reglas del dominio y el acceso a los datos.

---

## 2. Tecnologías principales

| Tecnología                   | Responsabilidad                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Python**                   | Lenguaje principal de desarrollo.                                                                          |
| **Flask**                    | Framework utilizado para implementar la aplicación web y gestionar las solicitudes HTTP.                   |
| **SQLAlchemy**               | ORM utilizado para representar las entidades persistentes y gestionar su interacción con la base de datos. |
| **HTML / Jinja**             | Estructura y generación de las vistas de la interfaz.                                                      |
| **CSS**                      | Presentación y estilos de la interfaz.                                                                     |
| **JavaScript**               | Comportamiento dinámico de la interfaz y funcionalidades de interacción.                                   |
| **Base de datos relacional** | Persistencia de los metadatos y relaciones de la colección.                                                |

---

## 3. Organización modular

Aunque la plataforma se implementa como un único sistema, sus funcionalidades se organizan en módulos correspondientes a las diferentes responsabilidades del sistema.

Una estructura conceptual del proyecto es:

```text
plataforma-olga/
│
├── app/
│   │
│   ├── presentation/
│   │   ├── controllers/
│   │   └── templates/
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
└── ...
```

La estructura anterior representa la organización conceptual de los módulos. La estructura definitiva de archivos puede evolucionar durante el desarrollo siempre que se mantengan las responsabilidades establecidas.

---

## 4. Implementación de la capa de presentación

La capa de presentación se implementa utilizando **Flask**.

Flask recibe las solicitudes HTTP provenientes de la interfaz y las dirige hacia los controladores correspondientes.

Conceptualmente:

```text
Navegador
    │
    │ HTTP Request
    ▼
Flask
    │
    ▼
Controlador
    │
    ▼
Servicio de aplicación
```

Los controladores actúan como punto de entrada de las operaciones realizadas por el usuario.

Por ejemplo, una solicitud para consultar las filminas puede seguir el flujo:

```text
GET /filminas
      ↓
Controlador de Filminas
      ↓
Gestión de Filminas
      ↓
Resultado
      ↓
Vista de Filminas
```

Los controladores no deben contener la lógica principal de negocio. Su responsabilidad es recibir los datos de la solicitud, invocar la funcionalidad correspondiente y preparar la respuesta.

---

## 5. Vistas y generación de HTML

La interfaz se implementa mediante HTML, CSS y JavaScript.

Flask puede utilizar **Jinja** para generar dinámicamente las páginas HTML a partir de la información proporcionada por la capa de aplicación.

El flujo general es:

```text
Datos de la aplicación
        ↓
Controlador
        ↓
Plantilla Jinja
        ↓
HTML generado
        ↓
Navegador
```

Las vistas presentan información de la colección y permiten realizar operaciones como:

* Consultar filminas.
* Consultar bocetos.
* Consultar recursos.
* Consultar tags.
* Buscar y filtrar elementos.
* Consultar relaciones.
* Organizar material para consulta o socialización.
* Visualizar relaciones mediante grafos.

---

## 6. Implementación de la capa de aplicación

La capa de aplicación contiene los módulos que implementan los principales casos de uso de la plataforma.

Entre ellos:

```text
Gestión de Filminas
Gestión de Bocetos
Gestión de Recursos
Gestión de Tags
Búsqueda y Filtrado
Gestión de Relaciones
Gestión de Selecciones
```

Estos módulos coordinan las operaciones necesarias para cumplir las solicitudes recibidas desde la capa de presentación.

Por ejemplo:

```text
Controlador de Filminas
        ↓
Gestión de Filminas
        ↓
Modelo de dominio
        ↓
Persistencia
```

La capa de aplicación es responsable de coordinar el flujo de una operación, pero las reglas fundamentales que definen qué estados son válidos pertenecen al dominio.

---

## 7. Implementación del dominio

Las entidades definidas en el modelo de dominio se representan mediante clases Python.

Entre las principales clases se encuentran:

```text
Filmina
Boceto
Recurso
Tag
Archivo
```

Estas clases representan los conceptos principales de la colección y permiten encapsular los datos y comportamientos relacionados con ellos.

Por ejemplo, conceptualmente:

```python
class Filmina:
    id
    descripcion_fotografia
    fecha
    procedencia
```

El dominio también debe garantizar las reglas que corresponden a sus entidades.

Por ejemplo, la restricción de que una filmina no pueda tener más de tres tags debe mantenerse como una regla del dominio y no depender únicamente de una validación realizada en la interfaz.

El detalle conceptual de estas entidades y sus relaciones se encuentra en:

**[Modelo de dominio](Modelo-de-dominio)**

---

## 8. Persistencia mediante SQLAlchemy

La persistencia de los datos se implementa utilizando **SQLAlchemy**.

SQLAlchemy permite establecer un mapeo entre las clases Python utilizadas por la aplicación y las estructuras de una base de datos relacional.

Conceptualmente:

```text
Clase Python
    │
    │ SQLAlchemy ORM
    ▼
Tabla de base de datos
```

Por ejemplo:

```text
Filmina
   ↕
SQLAlchemy
   ↕
filminas
```

De esta manera, la aplicación puede trabajar con objetos Python mientras SQLAlchemy se encarga de traducir las operaciones correspondientes a consultas y modificaciones sobre la base de datos.

---

## 9. Relaciones mediante SQLAlchemy

Las relaciones existentes en el modelo de dominio se representan mediante las capacidades de relación del ORM.

Entre las relaciones principales se encuentran:

```text
Filmina ↔ Tag
Boceto  ↔ Tag

Filmina ↔ Boceto

Filmina ↔ Recurso
Boceto  ↔ Recurso
```

Las relaciones muchos-a-muchos, como las existentes entre filminas y tags, requieren una estructura intermedia en la base de datos.

Conceptualmente:

```text
Filmina
   │
   │ N:M
   ▼
Filmina_Tag
   ▲
   │
   │ N:M
   │
 Tag
```

Esto permite que un tag pueda reutilizarse en múltiples elementos y que cada elemento pueda tener varios tags, respetando las restricciones definidas por el dominio.

---

## 10. Persistencia de archivos digitales

Los archivos digitales asociados a los elementos de la colección se gestionan de manera independiente de los metadatos almacenados en la base de datos.

La base de datos conserva la información necesaria para identificar el archivo, como:

* Nombre.
* Ruta o ubicación.
* Tipo MIME.

Conceptualmente:

```text
Elemento de colección
        │
        ▼
     Archivo
        │
        ├── Nombre
        ├── Ruta
        └── Tipo MIME
```

El contenido binario del archivo no forma parte de la información conceptual almacenada como atributos de la entidad.

Esto permite que los registros de la colección existan incluso cuando no se dispone de una digitalización.

---

## 11. Búsqueda y filtrado

Las funcionalidades de búsqueda y filtrado se implementan en la capa de aplicación utilizando las capacidades de consulta proporcionadas por la persistencia.

Un flujo de búsqueda puede representarse como:

```text
Usuario
   ↓
Controlador de Búsqueda
   ↓
Búsqueda y Filtrado
   ↓
Consulta de persistencia
   ↓
SQLAlchemy
   ↓
Base de datos
   ↓
Resultados
```

Los filtros pueden utilizar información almacenada en el dominio, como los tags asociados a las filminas y bocetos.

La lógica de consulta se mantiene separada de la interfaz para permitir que diferentes vistas puedan utilizar las mismas capacidades de búsqueda.

---

## 12. Gestión de relaciones

Las relaciones almacenadas en el modelo permiten consultar elementos relacionados.

Por ejemplo, a partir de una filmina se pueden consultar:

```text
Filmina
   ├── Bocetos relacionados
   ├── Recursos relacionados
   └── Tags asociados
```

A partir de los tags también es posible identificar otros elementos que comparten una clasificación.

Estas relaciones sirven como base para las funcionalidades de exploración de la colección y para la representación gráfica de sus conexiones.

---

## 13. Visualización de relaciones

La visualización mediante grafos pertenece a la capa de presentación.

El grafo no constituye una estructura de datos independiente del dominio, sino una representación visual construida a partir de las entidades y relaciones existentes.

Conceptualmente:

```text
Modelo de dominio
       ↓
Relaciones almacenadas
       ↓
Consulta de relaciones
       ↓
Datos para visualización
       ↓
Grafo
```

Los nodos pueden representar elementos como:

* Filminas.
* Bocetos.
* Recursos.
* Tags.

Las conexiones representan las relaciones existentes entre ellos.

---

## 14. Flujo técnico de una operación

Una operación completa sobre la plataforma sigue, en términos generales, el siguiente flujo:

```text
┌─────────────────────┐
│      Navegador      │
└──────────┬──────────┘
           │ HTTP
           ▼
┌─────────────────────┐
│       Flask         │
│   Controladores     │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  Capa de aplicación │
│  Servicios / casos  │
│      de uso         │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│       Dominio       │
│ Entidades y reglas  │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│     SQLAlchemy      │
│   Persistencia ORM  │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│ Base de datos y     │
│ archivos digitales  │
└─────────────────────┘
```

La respuesta sigue el flujo inverso hasta llegar nuevamente a la interfaz.

---

## 15. Principios de diseño técnico

### Separación de responsabilidades

Cada módulo debe concentrarse en una responsabilidad específica y evitar asumir responsabilidades pertenecientes a otras capas.

### Bajo acoplamiento

Los módulos deben depender de las responsabilidades que necesitan y no de detalles internos innecesarios de otros módulos.

### Alta cohesión

Los elementos relacionados funcionalmente deben mantenerse agrupados dentro del mismo módulo.

### Reutilización

Las operaciones comunes, como la consulta de elementos o la gestión de tags, deben implementarse de manera que puedan ser utilizadas por diferentes funcionalidades.

### Encapsulamiento

Las reglas y comportamientos propios de las entidades deben mantenerse dentro de los componentes que tienen responsabilidad sobre ellos.

### Separación entre dominio y persistencia

Las reglas conceptuales de la colección no deben depender directamente de las particularidades de la base de datos.

---

## 16. Relación con la arquitectura

El diseño técnico constituye la implementación de las decisiones definidas en la arquitectura.

La correspondencia principal es:

| Arquitectura         | Implementación                                              |
| -------------------- | ----------------------------------------------------------- |
| Capa de Presentación | Flask, controladores, Jinja, HTML, CSS y JavaScript         |
| Capa de Aplicación   | Módulos de gestión y servicios de aplicación                |
| Capa de Dominio      | Clases Python que representan las entidades y reglas        |
| Capa de Persistencia | SQLAlchemy y mecanismos de almacenamiento                   |
| Monolito modular     | Un único proyecto Python organizado internamente en módulos |

De esta manera, la estructura técnica mantiene la separación de responsabilidades establecida por la arquitectura, sin introducir una distribución física innecesaria de los componentes.
