# E01 — Sistematización de la colección

Esta épica agrupa las historias de usuario relacionadas con el registro y organización de los elementos que conforman la colección documental.

El objetivo es permitir que investigadores y expertos incorporen información de la colección de manera estructurada, conservando la información disponible sobre cada elemento, su procedencia, sus archivos digitales y su clasificación mediante tags.

---

## HU-01 — Registrar una filmina

**Como** investigador o experto,

**quiero** registrar una filmina con la información disponible sobre ella,

**para** incorporarla a la colección y poder consultarla posteriormente.

### Criterios de aceptación

* [ ] El sistema permite crear una nueva filmina.
* [ ] La filmina recibe un identificador único.
* [ ] El sistema permite registrar la descripción de la fotografía.
* [ ] El sistema permite registrar la fecha cuando esta se encuentre disponible.
* [ ] El sistema permite registrar la procedencia de la filmina.
* [ ] El sistema permite asociar un archivo digital cuando este se encuentre disponible.
* [ ] El sistema permite asociar hasta tres tags.
* [ ] La filmina puede registrarse aunque no exista un archivo digital.
* [ ] La filmina queda disponible para su posterior consulta.

### Requisitos relacionados

* RF-01 — Registrar filminas.
* RF-02 — Registrar y consultar la procedencia.
* RF-05 — Gestionar archivos digitales.
* RF-06 — Gestionar tags.

### Reglas de negocio relacionadas

* RN-01 — Máximo de tags por filmina.
* RN-04 — Independencia por procedencia.
* RN-05 — Filminas sin archivo digital.

---

## HU-02 — Registrar un boceto

**Como** investigador o experto,

**quiero** registrar un boceto con la información disponible sobre él,

**para** incorporarlo a la colección y relacionarlo con las filminas correspondientes cuando sea posible.

### Criterios de aceptación

* [ ] El sistema permite crear un nuevo boceto.
* [ ] El boceto recibe un identificador único.
* [ ] El sistema permite registrar la descripción del boceto.
* [ ] El sistema permite registrar la fecha cuando esta se encuentre disponible.
* [ ] El sistema permite asociar un archivo digital cuando este se encuentre disponible.
* [ ] El sistema permite asociar hasta tres tags.
* [ ] El boceto puede registrarse aunque no exista un archivo digital.
* [ ] El sistema permite relacionar el boceto con una filmina cuando corresponda.
* [ ] El boceto queda disponible para su posterior consulta.

### Requisitos relacionados

* RF-03 — Registrar bocetos.
* RF-05 — Gestionar archivos digitales.
* RF-06 — Gestionar tags.

### Reglas de negocio relacionadas

* RN-02 — Máximo de tags por boceto.
* RN-06 — Bocetos sin archivo digital.

---

## HU-03 — Registrar un recurso

**Como** investigador o experto,

**quiero** registrar recursos asociados a una filmina o un boceto,

**para** conservar información sobre otros materiales relacionados con los elementos de la colección.

### Criterios de aceptación

* [ ] El sistema permite crear un nuevo recurso.
* [ ] El recurso recibe un identificador único.
* [ ] El sistema permite seleccionar el tipo de recurso.
* [ ] El sistema permite asociar un archivo digital cuando este se encuentre disponible.
* [ ] El sistema permite relacionar el recurso con el elemento correspondiente de la colección.
* [ ] El recurso queda disponible para su posterior consulta.

### Tipos de recurso iniciales

* Obra física.
* Material físico consultable en la BLAA.

### Requisitos relacionados

* RF-04 — Registrar recursos.
* RF-05 — Gestionar archivos digitales.

### Reglas de negocio relacionadas

* RN-07 — Recursos asociados.

---

## HU-04 — Clasificar elementos mediante tags

**Como** investigador o experto,

**quiero** asociar tags a filminas y bocetos,

**para** clasificarlos y facilitar posteriormente su búsqueda, filtrado y exploración.

### Criterios de aceptación

* [ ] El sistema permite crear un tag.
* [ ] El sistema permite consultar los tags existentes.
* [ ] El sistema permite asociar un tag a una filmina.
* [ ] El sistema permite asociar un tag a un boceto.
* [ ] Un mismo tag puede asociarse a múltiples filminas.
* [ ] Un mismo tag puede asociarse a múltiples bocetos.
* [ ] Una filmina no puede tener más de tres tags.
* [ ] Un boceto no puede tener más de tres tags.
* [ ] El sistema impide asociar un cuarto tag a una filmina o boceto.
* [ ] Los tags pueden ser consultados independientemente de los elementos a los que estén asociados.

### Requisitos relacionados

* RF-06 — Gestionar tags.

### Reglas de negocio relacionadas

* RN-01 — Máximo de tags por filmina.
* RN-02 — Máximo de tags por boceto.
* RN-03 — Tags como entidades reutilizables.

---

# Resumen de la épica

| ID    | Historia                           | Prioridad |
| ----- | ---------------------------------- | --------- |
| HU-01 | Registrar una filmina              | **Must**  |
| HU-02 | Registrar un boceto                | **Must**  |
| HU-03 | Registrar un recurso               | **Must**  |
| HU-04 | Clasificar elementos mediante tags | **Must**  |

## Dependencias

La épica presenta las siguientes dependencias principales:

```text
HU-01 Registrar filmina
        │
        ├── HU-04 Clasificar mediante tags
        │
        └── HU-02 Registrar boceto
                    │
                    └── HU-03 Registrar recurso
```

Las historias de esta épica constituyen la base de las funcionalidades posteriores de consulta, búsqueda, exploración de relaciones y preparación de selecciones.

En particular, las funcionalidades de búsqueda y exploración dependen de que existan elementos correctamente registrados y clasificados.
