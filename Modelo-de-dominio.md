# Modelo de dominio

## 1. Objetivo

El modelo de dominio representa los conceptos fundamentales de la colección documental relacionada con las obras de Olga de Chica y las relaciones existentes entre ellos.

Su objetivo es proporcionar una representación estructurada de la información que permita:

* Registrar los elementos de la colección.
* Conservar la procedencia de los materiales.
* Asociar elementos relacionados.
* Clasificar materiales mediante tags.
* Consultar y explorar las relaciones entre los elementos.
* Mantener la integridad de la información de la colección.

El modelo de dominio es independiente de la interfaz de usuario y de los mecanismos específicos utilizados para almacenar la información.

---

## 2. Entidades del dominio

El dominio está compuesto principalmente por las siguientes entidades:

| Entidad     | Descripción                                                                                                     |
| ----------- | --------------------------------------------------------------------------------------------------------------- |
| **Filmina** | Representa un registro documental asociado a una filmina de la colección.                                       |
| **Boceto**  | Representa un boceto relacionado con una obra o con una filmina.                                                |
| **Recurso** | Representa material adicional relacionado con una filmina o un boceto.                                          |
| **Tag**     | Representa una categoría reutilizable para clasificar filminas y bocetos.                                       |
| **Archivo** | Representa la información necesaria para identificar un archivo digital asociado a un elemento de la colección. |

---

## 3. Diagrama del modelo de dominio

![Modelo de dominio](images/DiagramaConceptualOdC-V2.png)`

El diagrama representa las entidades principales del dominio, sus atributos, las relaciones entre ellas y las principales restricciones de cardinalidad.

---

## 4. Filmina

La **Filmina** representa uno de los principales elementos documentales de la colección.

Una filmina puede contener información como:

* Identificador único.
* Descripción de la fotografía.
* Fecha, cuando esté disponible.
* Procedencia.
* Archivo fotográfico digital, cuando exista.
* Tags asociados.
* Bocetos relacionados.
* Recursos relacionados.

### Procedencia

La procedencia permite conservar información sobre el origen documental de una filmina.

Inicialmente se contemplan las siguientes procedencias:

* **Archivo de Pedro Felipe Hoyos Korvel**.
* **Biblioteca Luis Ángel Arango (BLAA)**.

Los registros provenientes de diferentes fuentes deben mantenerse como registros independientes.

La plataforma no debe fusionarlos o eliminarlos automáticamente por considerar que representan el mismo material.

---

## 5. Boceto

El **Boceto** representa un material relacionado con el proceso de creación de una obra.

Puede contener:

* Identificador único.
* Fecha, cuando esté disponible.
* Descripción.
* Archivo fotográfico digital, cuando exista.
* Tags asociados.
* Relación con filminas.
* Recursos relacionados.

Un boceto puede existir en el sistema aunque no exista actualmente una digitalización disponible.

La relación entre un boceto y una filmina permite representar la correspondencia identificada entre el boceto y el material documental asociado.

---

## 6. Recurso

El **Recurso** representa material adicional relacionado con una filmina o un boceto.

Cada recurso posee:

* Identificador único.
* Tipo de recurso.
* Archivo digital, cuando corresponda.
* Relación con el elemento de la colección que documenta.

Inicialmente se contemplan los siguientes tipos de recurso:

* **Obra física**.
* **Material físico consultable en la BLAA**.

La entidad `Recurso` permite representar materiales que aportan información adicional sobre otros elementos de la colección sin incorporarlos directamente como filminas o bocetos.

---

## 7. Tag

Un **Tag** es una entidad independiente utilizada para clasificar elementos de la colección.

Los tags:

* Pueden asociarse a múltiples filminas.
* Pueden asociarse a múltiples bocetos.
* Pueden consultarse independientemente.
* Pueden utilizarse como criterio de búsqueda y filtrado.
* Permiten identificar elementos relacionados conceptualmente.

### Regla de cantidad

Cada filmina puede tener como máximo **tres tags**.

Cada boceto puede tener como máximo **tres tags**.

Esta restricción pertenece al dominio y debe ser validada independientemente de la interfaz de usuario.

---

## 8. Archivo

La entidad **Archivo** representa la información asociada a un archivo digital.

Permite conservar metadatos como:

* Nombre.
* Ruta o ubicación.
* Tipo MIME.

El archivo digital se mantiene separado de los metadatos de la colección.

Esto permite que un elemento pueda existir en el sistema aunque todavía no tenga un archivo digital asociado.

Por ejemplo:

```text
Filmina
 ├── Descripción
 ├── Fecha
 ├── Procedencia
 ├── Tags
 └── Archivo digital (opcional)
```

La gestión física de los archivos y los mecanismos utilizados para almacenarlos corresponden al diseño técnico del sistema.

---

## 9. Relaciones entre las entidades

Las entidades del dominio se relacionan para representar las conexiones existentes en la colección.

### Filmina — Tag

Una filmina puede estar asociada a varios tags y un mismo tag puede clasificar múltiples filminas.

```text
Filmina  N ───────── N  Tag
```

Cada filmina puede tener como máximo tres tags.

---

### Boceto — Tag

Un boceto puede estar asociado a varios tags y un mismo tag puede clasificar múltiples bocetos.

```text
Boceto  N ───────── N  Tag
```

Cada boceto puede tener como máximo tres tags.

---

### Filmina — Boceto

Una filmina puede relacionarse con bocetos correspondientes al proceso de creación o a la obra representada.

Esta relación permite explorar la conexión entre el material documental y los bocetos asociados.

```text
Filmina  ───────── Boceto
```

La cardinalidad representa las correspondencias identificadas dentro de la colección y puede permitir que un elemento no tenga una correspondencia registrada.

---

### Filmina — Recurso

Una filmina puede estar asociada con uno o varios recursos que aporten información o material adicional sobre ella.

```text
Filmina  1 ───────── N  Recurso
```

---

### Boceto — Recurso

Un boceto puede estar asociado con uno o varios recursos relacionados.

```text
Boceto  1 ───────── N  Recurso
```

---

### Elementos — Archivo

Una filmina, boceto o recurso puede tener asociado un archivo digital cuando exista una digitalización disponible.

La ausencia del archivo no impide que el registro exista.

```text
Elemento ───────── Archivo
             opcional
```

---

## 10. Reglas de negocio

Las principales reglas que gobiernan el modelo de dominio son:

### RN-01 — Máximo de tags por filmina

Una filmina no puede tener más de tres tags.

### RN-02 — Máximo de tags por boceto

Un boceto no puede tener más de tres tags.

### RN-03 — Reutilización de tags

Un tag es una entidad independiente y puede asociarse a múltiples elementos.

### RN-04 — Independencia por procedencia

Los registros provenientes de diferentes fuentes deben conservarse como registros independientes, incluso cuando aparentemente representen el mismo material.

### RN-05 — Archivo digital opcional

La existencia de un archivo digital no es requisito para crear un registro de la colección.

### RN-06 — Integridad de relaciones

Las relaciones entre elementos deben conservar referencias válidas y no generar asociaciones con elementos inexistentes.

### RN-07 — Recursos asociados

Todo recurso debe estar relacionado con el elemento de la colección que documenta.

### RN-08 — No eliminación automática

El sistema no debe eliminar ni fusionar automáticamente registros por considerar que son duplicados.

Las decisiones sobre correspondencia, equivalencia o interpretación de los materiales corresponden al investigador o experto.

---

## 11. El dominio y la exploración de relaciones

El modelo de dominio permite construir diferentes formas de exploración de la colección.

Las relaciones explícitas entre entidades permiten identificar conexiones como:

```text
                    ┌───────────┐
                    │  Filmina  │
                    └─────┬─────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
              ▼           ▼           ▼
           Bocetos     Recursos      Tags
                                      │
                                      ▼
                              Otros elementos
```

A partir de estas relaciones, la aplicación puede proporcionar funcionalidades como:

* Consulta de elementos relacionados.
* Búsqueda mediante tags.
* Filtrado de elementos.
* Exploración de relaciones.
* Visualización mediante grafos.

La visualización del grafo **no constituye una entidad adicional del dominio**. Es una representación visual de las entidades y relaciones existentes.

---

## 12. Independencia entre dominio e implementación

El modelo de dominio describe **qué conceptos existen y qué reglas los gobiernan**, pero no determina cómo deben implementarse técnicamente.

Por ejemplo, el dominio define que existe una entidad `Filmina` con determinadas relaciones, pero no depende directamente de:

* Flask.
* SQLAlchemy.
* SQLite.
* HTML.
* CSS.
* JavaScript.
* El sistema operativo.

Los detalles relacionados con estas tecnologías se documentan en la página:

**[Diseño técnico](Diseno-tecnico)**

---

## 13. Relación con otras páginas

El modelo de dominio se complementa con las demás perspectivas de la documentación:

* **[Arquitectura](Arquitectura)** — describe la organización general del sistema y las responsabilidades de sus capas.
* **Modelo de dominio** — define los conceptos, relaciones y reglas que representan la colección.
* **[Diseño técnico](Diseno-tecnico)** — describe cómo se implementa técnicamente el modelo.
* **[Poblamiento asistido por IA](Poblamiento-IA)** — describe el proceso utilizado para incorporar inicialmente información a la colección mediante inteligencia artificial.
