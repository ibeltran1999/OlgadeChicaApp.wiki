# Plataforma Olga de Chica

> Plataforma para la **sistematización, consulta y exploración de la colección documental relacionada con las obras de Olga de Chica**.

---

## Sobre el proyecto

La plataforma permite organizar y consultar **filminas, bocetos y recursos asociados**, facilitando la navegación entre los elementos de la colección y la identificación de las relaciones existentes entre ellos.

Está orientada principalmente a **investigadores y expertos** que requieren explorar la colección, seleccionar material y preparar actividades de investigación y socialización.

---

## ¿Qué permite hacer?

La primera versión de la plataforma contempla:

* 🖼️ Registrar y consultar **filminas**.

## Funcionalidades Posteriores? 
* ✏️ Registrar y consultar **bocetos**.
* 📚 Gestionar **recursos asociados**.
* 🏷️ Clasificar elementos mediante **tags**.
* 🔗 Navegar entre elementos relacionados.
* 🔎 Buscar y filtrar material.
* 🕸️ Visualizar las relaciones mediante un **grafo**.
* 📋 Crear y organizar **selecciones de material**.
* 📊 Verificar la cobertura de tags dentro de una selección.
* 📁 Gestionar los archivos digitales asociados a los elementos de la colección.

---

## Arquitectura

La aplicación se desarrolla como un **monolito modular basado en capas**, separando las responsabilidades de presentación, aplicación, dominio y persistencia.

```text
┌─────────────────────────────┐
│       Presentación          │
│   Flask · Controllers · UI  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         Aplicación          │
│          Casos de uso       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│           Dominio           │
│ Filmina · Boceto · Tag ·    │
│ Recurso · Selección         │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         Persistencia        │
│ SQLAlchemy · Base de datos  │
│      · Archivos digitales   │
└─────────────────────────────┘
```

Para conocer en detalle la arquitectura y sus decisiones de diseño, consulta **Arquitectura** en el panel de navegación.

---

## 🤖 Poblamiento inicial asistido por IA

La plataforma contempla un proceso controlado de **poblamiento inicial asistido por inteligencia artificial**.

Este proceso permite analizar un conjunto inicial de filminas y obtener información que posteriormente es registrada en la aplicación.

```text
Carpeta de filminas
        │
        ▼
Importación
        │
        ▼
Servicio de Poblamiento IA
        │
        ▼
Información generada
        │
        ▼
Gestión de Filminas
        │
        ▼
Colección
```

La IA constituye un mecanismo de **poblamiento inicial**, no una dependencia de la operación normal de la plataforma.

---

## 💻 Tecnologías

| Área                 | Tecnología                           |
| -------------------- | ------------------------------------ |
| Lenguaje             | Python                               |
| Framework web        | Flask                                |
| ORM                  | SQLAlchemy                           |
| Base de datos        | SQLite                               |
| Interfaz             | HTML / CSS / JavaScript              |
| Pruebas              | unittest                             |
| Control de versiones | Git                                  |
| Distribución         | Ejecutable e instalador para Windows |

---

## 📴 Operación local

La aplicación está diseñada para funcionar **localmente y sin conexión a Internet durante su operación normal**.

La interfaz se proporciona mediante un navegador web local, mientras que la base de datos y los archivos digitales de la colección se almacenan en el computador donde se ejecuta la aplicación.

La conexión con el servicio de IA corresponde únicamente al proceso de poblamiento asistido y se encuentra separada de la operación habitual del sistema.

---

## 📐 Trazabilidad

El diseño del proyecto mantiene una relación entre las diferentes etapas de ingeniería:

```text
Requisitos
    ↓
Casos de uso
    ↓
Arquitectura
    ↓
Modelo de dominio
    ↓
Implementación
    ↓
Pruebas
    ↓
Distribución
```

Esta trazabilidad permite relacionar las decisiones técnicas con las necesidades funcionales del sistema.

---

## 🚧 Estado del proyecto

**En desarrollo**

La Wiki constituye la documentación técnica viva del proyecto. Los diagramas, decisiones arquitectónicas, requisitos y procedimientos de desarrollo deben actualizarse junto con la evolución de la implementación.
