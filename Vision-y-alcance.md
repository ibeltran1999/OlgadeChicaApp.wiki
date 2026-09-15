# Visión y alcance

## Visión del proyecto

La **Plataforma Olga de Chica** tiene como propósito apoyar la **sistematización, consulta y exploración de la colección documental relacionada con las obras de Olga de Chica**.

La plataforma busca facilitar el trabajo de investigadores y expertos mediante la organización de diferentes tipos de materiales documentales, incluyendo **filminas, bocetos y recursos asociados**, así como la información que permite establecer relaciones entre ellos.

Más que funcionar únicamente como un repositorio de archivos, la plataforma busca proporcionar mecanismos para **navegar, relacionar y explorar la colección**, permitiendo identificar material relevante y construir selecciones para actividades de investigación y socialización.

---

## Objetivo general

Desarrollar una plataforma que permita **sistematizar, consultar y explorar una colección documental** mediante la gestión de filminas, bocetos, recursos, tags y relaciones entre los diferentes elementos que la componen.

La plataforma deberá facilitar la consulta de la colección y apoyar la preparación de material para actividades de investigación y socialización, preservando la información asociada a la procedencia y a los archivos digitales disponibles.

---

## Usuarios objetivo

La plataforma está dirigida principalmente a:

### Investigadores y expertos

Personas que requieren consultar y explorar la colección para:

* Investigar las obras y materiales relacionados con Olga de Chica.
* Identificar material documental relevante para una investigación.
* Explorar relaciones entre filminas, bocetos y otros recursos.
* Consultar información de procedencia.
* Construir selecciones de material para actividades de socialización.
* Analizar la composición y cobertura temática de una selección mediante tags.

La plataforma busca apoyar el criterio del investigador, sin sustituir la interpretación o valoración realizada por este.

---

## Problema que busca resolver

La colección documental está compuesta por diferentes tipos de materiales que pueden encontrarse relacionados entre sí. La consulta de estos materiales requiere no solamente acceder a los archivos disponibles, sino también conservar y explorar información sobre su procedencia, clasificación y relaciones.

Sin una herramienta especializada, puede resultar difícil:

* localizar rápidamente material relevante;
* identificar elementos relacionados;
* navegar entre diferentes tipos de documentos;
* consultar información de procedencia;
* construir selecciones de material;
* verificar que una selección cubra determinados tags o categorías.

La plataforma busca resolver estas dificultades mediante una estructura que permita **organizar la información documental y facilitar la exploración de las relaciones existentes dentro de la colección**.

---

# Alcance

El alcance de la primera versión comprende las funcionalidades necesarias para sistematizar y consultar la colección, establecer relaciones entre sus elementos y preparar selecciones de material para actividades de investigación y socialización.

## Funcionalidades incluidas

### Gestión de filminas

La plataforma permitirá:

* Registrar filminas.
* Consultar información de las filminas.
* Registrar su descripción.
* Asociar archivos digitales cuando estén disponibles.
* Registrar su procedencia.
* Asociar hasta tres tags.
* Relacionarlas con bocetos y recursos correspondientes.

### Gestión de bocetos

La plataforma permitirá:

* Registrar bocetos.
* Consultar su información.
* Registrar su descripción.
* Asociar archivos digitales.
* Asociar hasta tres tags.
* Relacionarlos con las filminas correspondientes.

### Gestión de recursos

La plataforma permitirá registrar recursos relacionados con los elementos de la colección, incluyendo información sobre:

* Tipo de recurso.
* Archivo digital, cuando esté disponible.
* Elemento de la colección con el que se encuentra relacionado.

Inicialmente se contemplan recursos como **obra física** y **material físico consultable en la BLAA**.

### Gestión de tags

Los tags serán elementos independientes que podrán reutilizarse para clasificar diferentes filminas y bocetos.

La plataforma permitirá:

* Crear y consultar tags.
* Asociar tags a filminas.
* Asociar tags a bocetos.
* Mantener un máximo de tres tags por filmina o boceto.

### Gestión de archivos digitales

La plataforma permitirá asociar archivos digitales con los elementos de la colección y conservar información sobre ellos, incluyendo:

* Nombre del archivo.
* Tipo MIME.
* Ubicación.
* Relación con el elemento documental correspondiente.

La existencia de un registro en la colección no dependerá necesariamente de que exista un archivo digital disponible.

### Consulta, búsqueda y filtrado

La plataforma permitirá consultar la colección y realizar búsquedas y filtros utilizando los tags y las relaciones existentes entre los elementos.

### Exploración de relaciones

Los usuarios podrán consultar elementos relacionados, incluyendo relaciones entre:

* Filminas y bocetos.
* Filminas y recursos.
* Bocetos y recursos.
* Filminas que comparten tags.
* Bocetos y otros elementos relacionados.

### Visualización mediante grafo

La plataforma incluirá una visualización gráfica de las relaciones existentes en la colección.

El grafo permitirá representar elementos como:

* Filminas.
* Bocetos.
* Recursos.
* Tags.

Las conexiones representarán las relaciones registradas entre estos elementos.

### Selecciones para actividades de socialización

La plataforma permitirá crear y gestionar selecciones de material con el propósito de apoyar actividades de investigación y socialización.

Estas selecciones podrán:

* Crear un conjunto de elementos.
* Agregar o retirar elementos.
* Consultar el material seleccionado.
* Organizar el material mediante tags.
* Verificar la cobertura de determinados tags.

---

# Poblamiento inicial asistido por IA

Como parte del alcance de la primera versión se contempla un mecanismo de **poblamiento inicial asistido por inteligencia artificial**.

Este mecanismo permitirá analizar un conjunto inicial de filminas y obtener información generada automáticamente a partir de sus imágenes. La información generada será posteriormente validada por la aplicación antes de incorporarse a la colección.

El servicio de inteligencia artificial funcionará como un **mecanismo de apoyo para el proceso inicial de sistematización**, y no como una dependencia de las funcionalidades normales de consulta y exploración.

La inteligencia artificial no tendrá acceso directo a la base de datos. La información generada deberá pasar por los mecanismos de validación y gestión de la aplicación antes de ser almacenada.

---

# Fuera del alcance

Las siguientes funcionalidades no hacen parte de la primera versión:

* Generación automática de tags durante el uso normal de la plataforma.
* Reconocimiento automático de imágenes como funcionalidad permanente de consulta.
* Detección automática de documentos duplicados.
* Generación automática de relaciones entre elementos.
* Inferencia automática de relaciones entre filminas y bocetos.
* Agrupación automática o *clustering* de documentos.
* Interpretación curatorial o investigativa automática.
* Toma de decisiones por parte de la inteligencia artificial sobre la organización definitiva de la colección.
* Uso de inteligencia artificial como requisito para las funcionalidades normales de la plataforma.

Estas funcionalidades podrán ser consideradas como posibles extensiones en versiones posteriores.

---

# Criterios de delimitación

La plataforma se concibe como una herramienta para **organizar, consultar y explorar información documental**, y no como un sistema que sustituya el criterio de los investigadores o expertos.

Las relaciones, clasificaciones y selecciones registradas en la plataforma deberán conservar su trazabilidad y distinguir entre la información existente en la colección y aquella que haya sido generada como apoyo durante el proceso de sistematización.

De igual manera, la plataforma deberá preservar la información de procedencia de los materiales. Cuando existan registros provenientes de diferentes fuentes, estos deberán mantenerse como registros independientes, incluso cuando exista la posibilidad de que correspondan a un mismo material.

---

# Alcance de la primera versión

En términos generales, la primera versión busca proporcionar una plataforma funcional que permita:

> **Registrar → Organizar → Relacionar → Consultar → Explorar → Seleccionar**

los diferentes elementos que conforman la colección documental relacionada con las obras de Olga de Chica.

El desarrollo de funcionalidades avanzadas de inteligencia artificial, automatización e inferencia queda reservado para futuras versiones.
