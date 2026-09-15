# Backlog — E01: Sistematización de la colección

Esta épica comprende el desarrollo del núcleo funcional necesario para registrar y organizar los elementos que conforman la colección documental de Olga de Chica.

El trabajo incluye la implementación del modelo de dominio, persistencia, reglas de negocio, gestión de archivos digitales, filminas, bocetos, recursos y tags.

Las tareas se desarrollarán siguiendo el enfoque **TDD (RED → GREEN → REFACTOR)** y respetando la arquitectura por capas definida para el proyecto.

---

## Historias de usuario

| ID    | Historia de usuario                | Prioridad | Estado    |
| ----- | ---------------------------------- | --------- | --------- |
| HU-01 | Registrar una filmina              | Must      | Por hacer |
| HU-02 | Registrar un boceto                | Must      | Por hacer |
| HU-03 | Registrar un recurso               | Must      | Por hacer |
| HU-04 | Clasificar elementos mediante tags | Must      | Por hacer |

---

# E01.1 — Configuración y base técnica

Estas tareas preparan la estructura necesaria para implementar las historias de usuario de la épica.

| ID  | Tarea                                           | Tipo    | Prioridad | Dependencia | Estado    |
| --- | ----------------------------------------------- | ------- | --------- | ----------- | --------- |
| T01 | Crear estructura base del proyecto Flask        | Técnica | Must      | —           | Por hacer |
| T02 | Configurar entorno virtual de Python            | Técnica | Must      | T01         | Por hacer |
| T03 | Configurar SQLAlchemy                           | Técnica | Must      | T01         | Por hacer |
| T04 | Configurar base de datos local                  | Técnica | Must      | T03         | Por hacer |
| T05 | Configurar estructura de pruebas con `unittest` | Técnica | Must      | T01         | Por hacer |
| T06 | Configurar datos de prueba con Faker            | Técnica | Should    | T05         | Por hacer |

---

# E01.2 — Modelo de dominio

Implementación de las entidades que representan los elementos de la colección.

| ID  | Tarea                                              | Tipo       | Prioridad | Dependencia | Estado    |
| --- | -------------------------------------------------- | ---------- | --------- | ----------- | --------- |
| T07 | Implementar entidad `Filmina`                      | Desarrollo | Must      | T01         | Por hacer |
| T08 | Implementar entidad `Boceto`                       | Desarrollo | Must      | T01         | Por hacer |
| T09 | Implementar entidad `Recurso`                      | Desarrollo | Must      | T01         | Por hacer |
| T10 | Implementar entidad `Tag`                          | Desarrollo | Must      | T01         | Por hacer |
| T11 | Implementar entidad `Archivo`                      | Desarrollo | Must      | T01         | Por hacer |
| T12 | Implementar enumeración de procedencia de filminas | Desarrollo | Must      | T07         | Por hacer |
| T13 | Implementar tipos iniciales de recurso             | Desarrollo | Must      | T09         | Por hacer |
| T14 | Implementar relación filmina–boceto                | Desarrollo | Must      | T07, T08    | Por hacer |
| T15 | Implementar relación filmina–recurso               | Desarrollo | Must      | T07, T09    | Por hacer |
| T16 | Implementar relación boceto–recurso                | Desarrollo | Must      | T08, T09    | Por hacer |
| T17 | Implementar relación filmina–tag                   | Desarrollo | Must      | T07, T10    | Por hacer |
| T18 | Implementar relación boceto–tag                    | Desarrollo | Must      | T08, T10    | Por hacer |

> **Nota:** `Selección` no se implementa como entidad de dominio. Las selecciones corresponden a una funcionalidad de aplicación que se desarrollará en una épica posterior.

---

# E01.3 — Reglas de negocio

Implementación y validación de las reglas que garantizan la integridad de la información.

| ID  | Tarea                                                | Tipo              | Prioridad | Dependencia   | Estado    |
| --- | ---------------------------------------------------- | ----------------- | --------- | ------------- | --------- |
| T19 | Validar máximo de tres tags por filmina              | Prueba/Desarrollo | Must      | T17           | Por hacer |
| T20 | Validar máximo de tres tags por boceto               | Prueba/Desarrollo | Must      | T18           | Por hacer |
| T21 | Impedir asociación de un cuarto tag                  | Prueba/Desarrollo | Must      | T19, T20      | Por hacer |
| T22 | Validar independencia de registros según procedencia | Prueba/Desarrollo | Must      | T07, T12      | Por hacer |
| T23 | Permitir filminas sin archivo digital                | Prueba/Desarrollo | Must      | T07, T11      | Por hacer |
| T24 | Permitir bocetos sin archivo digital                 | Prueba/Desarrollo | Must      | T08, T11      | Por hacer |
| T25 | Validar asociación obligatoria de recursos           | Prueba/Desarrollo | Must      | T09, T15, T16 | Por hacer |
| T26 | Validar reutilización de tags                        | Prueba/Desarrollo | Must      | T17, T18      | Por hacer |

---

# E01.4 — Persistencia

Implementación de la persistencia de las entidades y sus relaciones.

| ID  | Tarea                                               | Tipo         | Prioridad | Dependencia | Estado    |
| --- | --------------------------------------------------- | ------------ | --------- | ----------- | --------- |
| T27 | Crear modelo SQLAlchemy de `Filmina`                | Persistencia | Must      | T07, T03    | Por hacer |
| T28 | Crear modelo SQLAlchemy de `Boceto`                 | Persistencia | Must      | T08, T03    | Por hacer |
| T29 | Crear modelo SQLAlchemy de `Recurso`                | Persistencia | Must      | T09, T03    | Por hacer |
| T30 | Crear modelo SQLAlchemy de `Tag`                    | Persistencia | Must      | T10, T03    | Por hacer |
| T31 | Crear modelo SQLAlchemy de `Archivo`                | Persistencia | Must      | T11, T03    | Por hacer |
| T32 | Implementar tablas de asociación de tags            | Persistencia | Must      | T17, T18    | Por hacer |
| T33 | Implementar relaciones filmina–boceto               | Persistencia | Must      | T14         | Por hacer |
| T34 | Implementar relaciones con recursos                 | Persistencia | Must      | T15, T16    | Por hacer |
| T35 | Crear migración inicial de base de datos            | Persistencia | Must      | T27-T34     | Por hacer |
| T36 | Implementar operaciones de persistencia de filminas | Persistencia | Must      | T27, T35    | Por hacer |
| T37 | Implementar operaciones de persistencia de bocetos  | Persistencia | Must      | T28, T35    | Por hacer |
| T38 | Implementar operaciones de persistencia de recursos | Persistencia | Must      | T29, T35    | Por hacer |
| T39 | Implementar operaciones de persistencia de tags     | Persistencia | Must      | T30, T35    | Por hacer |

---

# E01.5 — Gestión de archivos digitales

Implementación del almacenamiento y asociación de archivos digitales.

| ID  | Tarea                                            | Tipo       | Prioridad | Dependencia | Estado    |
| --- | ------------------------------------------------ | ---------- | --------- | ----------- | --------- |
| T40 | Definir estructura de almacenamiento de archivos | Técnica    | Must      | T01         | Por hacer |
| T41 | Implementar almacenamiento de archivos           | Desarrollo | Must      | T40         | Por hacer |
| T42 | Registrar nombre y tipo MIME del archivo         | Desarrollo | Must      | T11, T41    | Por hacer |
| T43 | Registrar ubicación del archivo                  | Desarrollo | Must      | T11, T41    | Por hacer |
| T44 | Asociar archivo a una filmina                    | Desarrollo | Must      | T07, T41    | Por hacer |
| T45 | Asociar archivo a un boceto                      | Desarrollo | Must      | T08, T41    | Por hacer |
| T46 | Asociar archivo a un recurso                     | Desarrollo | Must      | T09, T41    | Por hacer |
| T47 | Permitir registros sin archivo digital           | Desarrollo | Must      | T44-T46     | Por hacer |

---

# E01.6 — HU-01 Registrar una filmina

| ID  | Tarea                                          | Tipo         | Prioridad | Dependencia   | Estado    |
| --- | ---------------------------------------------- | ------------ | --------- | ------------- | --------- |
| T48 | Definir comportamiento de registro de filmina  | TDD          | Must      | T07, T22, T23 | Por hacer |
| T49 | Implementar caso de uso `Registrar Filmina`    | Aplicación   | Must      | T48           | Por hacer |
| T50 | Validar datos obligatorios y opcionales        | Desarrollo   | Must      | T49           | Por hacer |
| T51 | Asociar procedencia                            | Desarrollo   | Must      | T49           | Por hacer |
| T52 | Asociar hasta tres tags                        | Desarrollo   | Must      | T49, T19      | Por hacer |
| T53 | Asociar archivo digital cuando exista          | Desarrollo   | Must      | T49, T44      | Por hacer |
| T54 | Persistir filmina registrada                   | Desarrollo   | Must      | T49, T36      | Por hacer |
| T55 | Crear controlador de filminas                  | Presentación | Must      | T49           | Por hacer |
| T56 | Crear formulario de registro de filmina        | Presentación | Must      | T55           | Por hacer |
| T57 | Crear vista de registro de filmina             | Presentación | Must      | T56           | Por hacer |
| T58 | Crear prueba funcional del registro de filmina | Prueba       | Must      | T49, T55      | Por hacer |

---

# E01.7 — HU-02 Registrar un boceto

| ID  | Tarea                                         | Tipo         | Prioridad | Dependencia | Estado    |
| --- | --------------------------------------------- | ------------ | --------- | ----------- | --------- |
| T59 | Definir comportamiento de registro de boceto  | TDD          | Must      | T08, T24    | Por hacer |
| T60 | Implementar caso de uso `Registrar Boceto`    | Aplicación   | Must      | T59         | Por hacer |
| T61 | Validar datos del boceto                      | Desarrollo   | Must      | T60         | Por hacer |
| T62 | Asociar hasta tres tags                       | Desarrollo   | Must      | T60, T20    | Por hacer |
| T63 | Asociar archivo digital cuando exista         | Desarrollo   | Must      | T60, T45    | Por hacer |
| T64 | Asociar boceto con filmina                    | Desarrollo   | Must      | T60, T33    | Por hacer |
| T65 | Persistir boceto registrado                   | Desarrollo   | Must      | T60, T37    | Por hacer |
| T66 | Crear controlador de bocetos                  | Presentación | Must      | T60         | Por hacer |
| T67 | Crear formulario de registro de boceto        | Presentación | Must      | T66         | Por hacer |
| T68 | Crear vista de registro de boceto             | Presentación | Must      | T67         | Por hacer |
| T69 | Crear prueba funcional del registro de boceto | Prueba       | Must      | T60, T66    | Por hacer |

---

# E01.8 — HU-03 Registrar un recurso

| ID  | Tarea                                          | Tipo         | Prioridad | Dependencia | Estado    |
| --- | ---------------------------------------------- | ------------ | --------- | ----------- | --------- |
| T70 | Definir comportamiento de registro de recurso  | TDD          | Must      | T09, T25    | Por hacer |
| T71 | Implementar caso de uso `Registrar Recurso`    | Aplicación   | Must      | T70         | Por hacer |
| T72 | Validar tipo de recurso                        | Desarrollo   | Must      | T71, T13    | Por hacer |
| T73 | Validar asociación con filmina o boceto        | Desarrollo   | Must      | T71         | Por hacer |
| T74 | Asociar archivo digital cuando exista          | Desarrollo   | Must      | T71, T46    | Por hacer |
| T75 | Persistir recurso registrado                   | Desarrollo   | Must      | T71, T38    | Por hacer |
| T76 | Crear controlador de recursos                  | Presentación | Must      | T71         | Por hacer |
| T77 | Crear formulario de registro de recurso        | Presentación | Must      | T76         | Por hacer |
| T78 | Crear vista de registro de recurso             | Presentación | Must      | T77         | Por hacer |
| T79 | Crear prueba funcional del registro de recurso | Prueba       | Must      | T71, T76    | Por hacer |

---

# E01.9 — HU-04 Clasificar elementos mediante tags

| ID  | Tarea                                        | Tipo         | Prioridad | Dependencia | Estado    |
| --- | -------------------------------------------- | ------------ | --------- | ----------- | --------- |
| T80 | Definir comportamiento de gestión de tags    | TDD          | Must      | T10         | Por hacer |
| T81 | Implementar creación de tags                 | Aplicación   | Must      | T80         | Por hacer |
| T82 | Implementar consulta de tags                 | Aplicación   | Must      | T80         | Por hacer |
| T83 | Implementar asociación de tags a filminas    | Aplicación   | Must      | T81, T17    | Por hacer |
| T84 | Implementar asociación de tags a bocetos     | Aplicación   | Must      | T81, T18    | Por hacer |
| T85 | Validar límite de tres tags por elemento     | Desarrollo   | Must      | T19, T20    | Por hacer |
| T86 | Impedir tags duplicados en un mismo elemento | Desarrollo   | Must      | T83, T84    | Por hacer |
| T87 | Crear controlador de tags                    | Presentación | Must      | T81         | Por hacer |
| T88 | Crear vista de consulta de tags              | Presentación | Must      | T82, T87    | Por hacer |
| T89 | Crear pruebas de asociación de tags          | Prueba       | Must      | T83, T84    | Por hacer |
| T90 | Crear prueba de reutilización de tags        | Prueba       | Must      | T83, T84    | Por hacer |
| T91 | Crear prueba de límite máximo de tags        | Prueba       | Must      | T85         | Por hacer |

---

# E01.10 — Pruebas de integración

Estas pruebas verifican la interacción entre dominio, aplicación y persistencia.

| ID  | Tarea                                       | Tipo        | Prioridad | Dependencia | Estado    |
| --- | ------------------------------------------- | ----------- | --------- | ----------- | --------- |
| T92 | Probar persistencia de filminas             | Integración | Must      | T36, T48    | Por hacer |
| T93 | Probar persistencia de bocetos              | Integración | Must      | T37, T59    | Por hacer |
| T94 | Probar persistencia de recursos             | Integración | Must      | T38, T70    | Por hacer |
| T95 | Probar persistencia y reutilización de tags | Integración | Must      | T39, T80    | Por hacer |
| T96 | Probar relaciones filmina–boceto            | Integración | Must      | T33         | Por hacer |
| T97 | Probar relaciones con recursos              | Integración | Must      | T34         | Por hacer |
| T98 | Probar asociación de archivos digitales     | Integración | Must      | T44-T46     | Por hacer |

---

# E01.11 — Pruebas funcionales y aceptación

| ID   | Tarea                                        | Tipo       | Prioridad | Dependencia | Estado    |
| ---- | -------------------------------------------- | ---------- | --------- | ----------- | --------- |
| T99  | Probar flujo completo de registro de filmina | Funcional  | Must      | T58         | Por hacer |
| T100 | Probar flujo completo de registro de boceto  | Funcional  | Must      | T69         | Por hacer |
| T101 | Probar flujo completo de registro de recurso | Funcional  | Must      | T79         | Por hacer |
| T102 | Probar clasificación mediante tags           | Funcional  | Must      | T91         | Por hacer |
| T103 | Verificar criterios de aceptación de HU-01   | Aceptación | Must      | T99         | Por hacer |
| T104 | Verificar criterios de aceptación de HU-02   | Aceptación | Must      | T100        | Por hacer |
| T105 | Verificar criterios de aceptación de HU-03   | Aceptación | Must      | T101        | Por hacer |
| T106 | Verificar criterios de aceptación de HU-04   | Aceptación | Must      | T102        | Por hacer |

---

# Dependencias principales

El desarrollo de la épica debe seguir aproximadamente la siguiente secuencia:

```text
Configuración
     │
     ▼
Modelo de dominio
     │
     ├───────────────┐
     ▼               ▼
Persistencia     Reglas de negocio
     │               │
     └───────┬───────┘
             ▼
      Casos de uso
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
  Filminas Bocetos Recursos
     │       │        │
     └───────┼────────┘
             ▼
            Tags
             │
             ▼
       Interfaz de usuario
             │
             ▼
       Pruebas funcionales
```

---

# Orden recomendado de implementación

Aunque las tareas están agrupadas por responsabilidad, el desarrollo puede realizarse incrementalmente:

### Iteración 1 — Núcleo

* T01–T06
* T07–T13
* T19–T26
* T27–T39

**Resultado:** dominio y persistencia funcionales.

### Iteración 2 — Filminas

* T40–T47
* T48–T58
* T92
* T98
* T99
* T103

**Resultado:** HU-01 completamente funcional.

### Iteración 3 — Bocetos y recursos

* T59–T79
* T93–T97
* T100–T101
* T104–T105

**Resultado:** HU-02 y HU-03 completamente funcionales.

### Iteración 4 — Tags

* T80–T91
* T95
* T102
* T106

**Resultado:** HU-04 completamente funcional.

---

# Criterio de finalización de la épica

La épica se considera terminada cuando:

* [ ] HU-01 cumple todos sus criterios de aceptación.
* [ ] HU-02 cumple todos sus criterios de aceptación.
* [ ] HU-03 cumple todos sus criterios de aceptación.
* [ ] HU-04 cumple todos sus criterios de aceptación.
* [ ] Las entidades del dominio están implementadas.
* [ ] Las relaciones principales están persistidas.
* [ ] Las reglas de negocio están cubiertas mediante pruebas.
* [ ] Los archivos digitales pueden asociarse y conservar su información.
* [ ] La aplicación permite registrar elementos sin archivo digital cuando corresponda.
* [ ] Las pruebas unitarias, de integración y funcionales pasan correctamente.
* [ ] No existen regresiones en las funcionalidades desarrolladas.
* [ ] La documentación correspondiente se encuentra actualizada.

---

# Trazabilidad

Cada tarea debe poder relacionarse con la historia de usuario y el requisito correspondiente.

El flujo de trazabilidad utilizado en el proyecto es:

**HU → RF → RN → tarea → rama Git → commits → pruebas → implementación**

Ejemplo:

```text
HU-01
  │
  └── RF-01
       │
       └── RN-01 / RN-04 / RN-05
             │
             └── T48–T58
                   │
                   ├── tests
                   ├── implementación
                   └── integración
```

Esta trazabilidad permite identificar qué trabajo técnico respalda cada funcionalidad y qué pruebas demuestran su cumplimiento.
