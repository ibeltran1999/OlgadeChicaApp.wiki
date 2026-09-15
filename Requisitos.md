# Requisitos de la plataforma

## 1. Introducción

Esta página especifica los requisitos que deberá cumplir la **Plataforma Olga de Chica** para soportar la sistematización, consulta y exploración de la colección documental relacionada con las obras de Olga de Chica.

Los requisitos se clasifican en:

* **Requisitos funcionales (RF):** capacidades y comportamientos que deberá proporcionar la plataforma.
* **Requisitos no funcionales (RNF):** condiciones de calidad, operación y restricciones que deberá cumplir el sistema.
* **Reglas de negocio (RN):** restricciones y condiciones propias de la gestión de la colección.

Los requisitos constituyen la base para la definición de las historias de usuario, casos de uso, diseño técnico y pruebas del sistema.

---

# 2. Requisitos funcionales

## RF-01 — Registrar filminas

El sistema deberá permitir registrar una nueva filmina en la colección.

La información asociada deberá incluir, como mínimo:

* Identificador único.
* Descripción de la fotografía.
* Fecha, cuando esté disponible.
* Procedencia.
* Archivo digital de la fotografía, cuando esté disponible.
* Tags asociados.
* Relaciones con bocetos y recursos correspondientes.

---

## RF-02 — Registrar y consultar la procedencia

El sistema deberá permitir registrar y consultar la procedencia de cada filmina.

Inicialmente se contemplan las siguientes procedencias:

* Archivo de Pedro Felipe Hoyos Korvel.
* Biblioteca Luis Ángel Arango (BLAA).

La procedencia deberá conservarse como parte de la información del registro.

---

## RF-03 — Registrar bocetos

El sistema deberá permitir registrar y consultar bocetos relacionados con la colección.

La información asociada deberá incluir:

* Identificador único.
* Fecha, cuando esté disponible.
* Descripción.
* Archivo digital de la fotografía, cuando esté disponible.
* Tags asociados.
* Relación con la filmina correspondiente, cuando exista.

---

## RF-04 — Registrar recursos

El sistema deberá permitir registrar recursos asociados a filminas o bocetos.

Cada recurso deberá contar con:

* Identificador único.
* Tipo de recurso.
* Archivo digital, cuando esté disponible.
* Relación con el elemento de la colección correspondiente.

Inicialmente se contemplan los siguientes tipos:

* Obra física.
* Material físico consultable en la BLAA.

---

## RF-05 — Gestionar archivos digitales

El sistema deberá permitir asociar archivos digitales a los elementos de la colección.

Para cada archivo asociado deberá conservarse información que permita identificarlo y localizarlo, incluyendo:

* Nombre.
* Tipo MIME.
* Ubicación.
* Relación con el elemento documental correspondiente.

El sistema deberá permitir registrar elementos de la colección aunque no exista un archivo digital disponible.

---

## RF-06 — Gestionar tags

El sistema deberá permitir crear, consultar y administrar tags como entidades independientes.

Los tags deberán poder reutilizarse para clasificar diferentes:

* Filminas.
* Bocetos.

El sistema deberá permitir consultar los elementos asociados a un tag.

---

## RF-07 — Consultar la colección

El sistema deberá permitir consultar los elementos registrados en la colección.

La consulta deberá permitir acceder a la información disponible de:

* Filminas.
* Bocetos.
* Recursos.
* Tags.

Cuando exista un archivo digital asociado, el sistema deberá permitir acceder a dicho archivo mediante la interfaz correspondiente.

---

## RF-08 — Buscar y filtrar por tags

El sistema deberá permitir buscar y filtrar elementos de la colección utilizando tags.

La funcionalidad deberá permitir consultar, como mínimo:

* Filminas asociadas a un tag.
* Bocetos asociados a un tag.
* Otros elementos relacionados con un tag.

---

## RF-09 — Consultar elementos relacionados

El sistema deberá permitir consultar los elementos relacionados con un elemento determinado de la colección.

Entre las relaciones que podrán consultarse se encuentran:

* Filmina ↔ boceto.
* Filmina ↔ recurso.
* Boceto ↔ recurso.
* Elementos que comparten tags.

---

## RF-10 — Visualizar relaciones mediante un grafo

El sistema deberá proporcionar una representación gráfica de las relaciones existentes en la colección.

El grafo deberá permitir representar como nodos, como mínimo:

* Filminas.
* Bocetos.
* Recursos.
* Tags.

Las conexiones entre los nodos deberán representar las relaciones registradas en la plataforma.

---

## RF-11 — Consultar filminas relacionadas

El sistema deberá permitir identificar filminas relacionadas entre sí mediante tags compartidos.

Esta funcionalidad deberá facilitar la exploración de material que presente características de clasificación comunes.

---

## RF-12 — Crear selecciones de material

El sistema deberá permitir crear una selección de elementos de la colección para apoyar actividades de investigación y socialización.

Una selección deberá permitir incorporar diferentes elementos de la colección.

---

## RF-13 — Consultar el material de una selección

El sistema deberá permitir consultar los elementos que hacen parte de una selección.

El usuario deberá poder identificar los materiales incluidos y acceder a la información disponible de cada uno.

---

## RF-14 — Organizar una selección mediante tags

El sistema deberá permitir organizar y explorar los elementos de una selección utilizando los tags asociados a dichos elementos.

---

## RF-15 — Verificar cobertura de tags

El sistema deberá permitir verificar la presencia de determinados tags dentro de una selección.

Como mínimo, deberá ser posible identificar si una selección contiene la cantidad requerida de elementos asociados a cada tag.

Esta funcionalidad busca apoyar la preparación de material para actividades de socialización.

---

## RF-16 — Poblamiento inicial asistido por IA

El sistema deberá permitir realizar un proceso de poblamiento inicial de filminas mediante un servicio de inteligencia artificial.

El proceso deberá permitir:

1. Seleccionar una carpeta que contenga las filminas iniciales.
2. Identificar los archivos de imagen disponibles.
3. Enviar las imágenes al servicio de poblamiento asistido por IA.
4. Recibir la información generada.
5. Validar la información recibida.
6. Crear los registros correspondientes en la plataforma.
7. Asociar los archivos digitales con los registros creados.

La inteligencia artificial deberá actuar como mecanismo de apoyo para el poblamiento inicial y no deberá realizar escrituras directas sobre la base de datos.

---

# 3. Requisitos no funcionales

## RNF-01 — Usabilidad

La interfaz deberá permitir que investigadores y expertos puedan consultar y explorar la colección sin requerir conocimientos técnicos sobre la implementación de la plataforma.

---

## RNF-02 — Trazabilidad

El sistema deberá conservar la información necesaria para identificar la procedencia de los materiales y mantener dicha información disponible durante su consulta.

---

## RNF-03 — Identificación única

Cada elemento registrado en la colección deberá contar con un identificador único que permita distinguirlo de los demás elementos.

---

## RNF-04 — Integridad de las relaciones

El sistema deberá garantizar que las relaciones registradas entre elementos hagan referencia únicamente a elementos existentes en la colección.

---

## RNF-05 — Integridad de la información

Las operaciones de modificación o eliminación deberán preservar la consistencia de la información y de las relaciones existentes.

---

## RNF-06 — Gestión independiente de archivos

La información de los archivos digitales deberá mantenerse separada de la información descriptiva de los elementos de la colección, permitiendo que un registro exista aun cuando su archivo digital no esté disponible.

---

## RNF-07 — Operación local

Las funcionalidades normales de la plataforma, incluyendo consulta, búsqueda, navegación y gestión de la colección, deberán poder ejecutarse localmente sin requerir una conexión permanente a Internet.

---

## RNF-08 — Mantenibilidad

La solución deberá estar estructurada de manera que sus componentes puedan modificarse o extenderse sin afectar innecesariamente el resto del sistema.

---

## RNF-09 — Extensibilidad

La arquitectura deberá permitir incorporar nuevos tipos de recursos, relaciones, mecanismos de consulta y servicios de apoyo sin requerir una reestructuración completa de la aplicación.

---

## RNF-10 — Preservación de información

El sistema no deberá eliminar o fusionar automáticamente registros de la colección basándose únicamente en una posible coincidencia entre sus características.

La información registrada deberá conservarse de acuerdo con las decisiones tomadas por los responsables de la colección.

---

# 4. Reglas de negocio

## RN-01 — Máximo de tags por filmina

Una fil
