# Pruebas

> Estrategia para verificar el comportamiento de la plataforma, validar las reglas de negocio y detectar regresiones durante el desarrollo.

## 1. Objetivo

Las pruebas tienen como objetivos principales:

* Verificar el cumplimiento de los requisitos funcionales.
* Validar las reglas de negocio.
* Detectar errores y regresiones.
* Mantener confianza en los cambios realizados durante el desarrollo.
* Facilitar el desarrollo mediante **TDD (Test-Driven Development)**.
* Garantizar que la aplicación pueda probarse sin depender de la colección documental real.

La estrategia busca mantener pruebas automatizadas, reproducibles y suficientemente independientes de la interfaz de usuario y de servicios externos.

---

## 2. Herramientas de pruebas

El proyecto utilizará principalmente:

| Herramienta              | Propósito                                                      |
| ------------------------ | -------------------------------------------------------------- |
| `unittest`               | Estructuración y ejecución de las pruebas automatizadas        |
| `Faker`                  | Generación de datos ficticios para las pruebas                 |
| Base de datos de pruebas | Persistencia aislada para pruebas de integración y funcionales |

`unittest` forma parte de la biblioteca estándar de Python, por lo que no requiere una dependencia externa adicional.

`Faker` se utilizará para generar datos de prueba realistas y evitar la utilización de información perteneciente a la colección documental real.

---

## 3. Tipos de pruebas

El proyecto utilizará tres niveles principales de pruebas:

1. **Pruebas unitarias**
2. **Pruebas de integración**
3. **Pruebas funcionales**

Los tres tipos pueden implementarse utilizando `unittest`. La diferencia está en el alcance de lo que se verifica.

```text
                    PRUEBAS
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
       Unitarias   Integración   Funcionales
          │            │            │
       Unidad       Componentes   Flujo completo
       aislada      integrados     del sistema
```

---

## 4. Pruebas unitarias

Las pruebas unitarias verifican unidades pequeñas de comportamiento de manera aislada.

Se utilizarán principalmente para:

* Entidades del dominio.
* Reglas de negocio.
* Validaciones.
* Servicios de aplicación.
* Transformaciones de datos.

Ejemplos:

* Una filmina puede tener máximo tres tags.
* Un boceto puede tener máximo tres tags.
* Una filmina puede registrarse sin archivo digital.
* Un tag puede asociarse a múltiples elementos.
* Una procedencia debe conservarse.
* No se debe eliminar automáticamente información por considerarla duplicada.

### Ejemplo

```python
import unittest

class FilminaTestCase(unittest.TestCase):

    def test_filmina_no_puede_tener_mas_de_tres_tags(self):
        filmina = Filmina(...)
        
        filmina.agregar_tag(tag1)
        filmina.agregar_tag(tag2)
        filmina.agregar_tag(tag3)

        with self.assertRaises(ValueError):
            filmina.agregar_tag(tag4)
```

La prueba verifica directamente una regla del dominio sin necesidad de utilizar la interfaz web ni una base de datos.

---

## 5. Pruebas de integración

Las pruebas de integración verifican la interacción entre diferentes componentes del sistema.

Se utilizarán para comprobar, entre otros:

* Integración con SQLAlchemy.
* Persistencia de entidades.
* Relaciones entre entidades.
* Repositorios.
* Persistencia de metadatos.
* Asociación de archivos digitales.
* Consultas y filtros.

Estas pruebas utilizarán una **base de datos de pruebas independiente** de la base de datos utilizada por la aplicación.

Por ejemplo:

```text
Gestión de Filminas
        ↓
Modelo de dominio
        ↓
Repositorio
        ↓
SQLAlchemy
        ↓
Base de datos de pruebas
```

El objetivo es verificar que los componentes funcionan correctamente cuando interactúan entre sí.

---

## 6. Pruebas funcionales

Las pruebas funcionales verifican flujos completos de la aplicación desde la perspectiva del comportamiento esperado por el usuario.

También pueden implementarse utilizando `unittest`.

Ejemplos:

* Registrar una filmina y posteriormente consultarla.
* Registrar una filmina con sus tags.
* Consultar elementos relacionados.
* Buscar elementos mediante tags.
* Crear y consultar una agrupación de materiales.
* Visualizar las relaciones entre elementos.
* Importar inicialmente una carpeta de filminas.

Una prueba funcional puede involucrar varias capas:

```text
Interfaz / solicitud
        ↓
Controlador
        ↓
Aplicación
        ↓
Dominio
        ↓
Persistencia
        ↓
Base de datos de pruebas
```

El objetivo es verificar que el flujo completo produzca el resultado esperado.

---

## 7. Base de datos de pruebas

El proyecto utilizará una **base de datos específica para pruebas**, completamente separada de los datos reales de la colección.

La separación será conceptualmente:

```text
Aplicación
    │
    └── Base de datos de producción
            └── Colección real


Pruebas
    │
    └── Base de datos de pruebas
            └── Datos ficticios
```

La base de datos de pruebas permitirá ejecutar pruebas de integración y funcionales sin modificar la información utilizada durante el funcionamiento normal de la aplicación.

Las pruebas deberán preparar el estado necesario de la base de datos antes de ejecutarse y dejarla en un estado controlado después de cada prueba o conjunto de pruebas.

---

## 8. Generación de datos de prueba con Faker

Para poblar la base de datos de pruebas se utilizará **Faker**, una biblioteca de Python para generar datos ficticios.

Faker permitirá crear datos de prueba realistas sin utilizar información perteneciente a la colección documental real.

Los datos generados podrán incluir:

* Identificadores.
* Descripciones.
* Fechas.
* Nombres de tags.
* Nombres de archivos.
* Tipos MIME.
* Rutas ficticias.
* Datos asociados a recursos.
* Combinaciones de relaciones entre filminas, bocetos, recursos y tags.

Por ejemplo, una prueba de integración podría generar:

```text
100 filminas
50 bocetos
30 recursos
20 tags
```

y establecer las relaciones necesarias para comprobar consultas y reglas de negocio.

---

## 9. Fixtures y datos de prueba

Los datos generados mediante Faker se organizarán mediante mecanismos reutilizables de preparación de datos.

Una posible organización será:

```text
tests/
├── unit/
├── integration/
├── functional/
└── fixtures/
    ├── filminas.py
    ├── bocetos.py
    ├── recursos.py
    └── tags.py
```

Estas fixtures permitirán evitar que cada prueba tenga que construir manualmente grandes cantidades de información.

Con `unittest`, la preparación y limpieza de los datos también podrá realizarse mediante:

* `setUp()`
* `tearDown()`
* `setUpClass()`
* `tearDownClass()`

Por ejemplo:

```python
import unittest
from faker import Faker

class FilminaIntegrationTestCase(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.fake = Faker()
        Faker.seed(1000)

    def setUp(self):
        # Crear estado inicial de la prueba
        pass

    def tearDown(self):
        # Limpiar estado de la prueba
        pass
```

---

## 10. Reproducibilidad de los datos

Los datos generados aleatoriamente deben poder reproducirse cuando sea necesario.

Para ello se utilizará una **semilla (`seed`) de Faker** en las pruebas que requieran resultados deterministas.

Por ejemplo:

```python
from faker import Faker

fake = Faker()
Faker.seed(1000)
```

Esto permite que una prueba vuelva a ejecutarse utilizando la misma secuencia de datos generados.

Cuando una prueba dependa específicamente de determinados valores, se podrán utilizar datos explícitos en lugar de depender de valores aleatorios.

---

## 11. Faker no reemplaza las pruebas específicas

Faker se utilizará para generar **datos de prueba**, pero no debe utilizarse para ocultar las condiciones específicas que una prueba necesita verificar.

Por ejemplo, para probar la regla de máximo tres tags, es preferible expresar explícitamente la condición:

```text
Filmina
 ├── Tag 1
 ├── Tag 2
 ├── Tag 3
 └── Tag 4  ← debe producir el comportamiento esperado
```

Faker puede generar los nombres y demás atributos de los tags, pero la condición de cuatro tags debe ser explícita dentro de la prueba.

---

## 12. Desarrollo guiado por pruebas (TDD)

El proyecto utilizará **TDD (Test-Driven Development)** como práctica principal de desarrollo.

El ciclo será:

```text
RED
  ↓
Escribir una prueba que falle
  ↓
GREEN
  ↓
Implementar lo mínimo necesario
  ↓
REFACTOR
  ↓
Mejorar el código manteniendo las pruebas
```

Por ejemplo:

```text
Regla:
Una filmina no puede tener más de tres tags.
            ↓
Escribir prueba
            ↓
La prueba falla
            ↓
Implementar regla
            ↓
La prueba pasa
            ↓
Refactorizar
```

La prueba debe expresar primero el comportamiento esperado antes de implementar la solución.

---

## 13. Reglas de negocio prioritarias

Las pruebas deberán cubrir especialmente las reglas de negocio definidas para la plataforma.

Entre ellas:

* **RN-01:** una filmina puede tener máximo tres tags.
* **RN-02:** un boceto puede tener máximo tres tags.
* **RN-03:** los tags son entidades reutilizables.
* **RN-04:** los elementos deben conservar su procedencia.
* **RN-05:** un elemento puede existir sin archivo digital.
* **RN-06:** las relaciones entre filminas y bocetos deben conservarse.
* **RN-07:** los recursos deben estar asociados al elemento correspondiente.
* **RN-08:** la información de diferentes procedencias no debe fusionarse o eliminarse automáticamente.

Estas reglas deberán contar con pruebas automatizadas antes de considerarse completamente implementadas.

---

## 14. Pruebas de archivos digitales

Las pruebas deberán contemplar que la existencia de un archivo digital es independiente del registro de metadatos.

Se verificarán, entre otros casos:

* Registro de un elemento con archivo.
* Registro de un elemento sin archivo.
* Asociación de un archivo existente.
* Conservación del nombre del archivo.
* Conservación del tipo MIME.
* Conservación de la ubicación del archivo.
* Consulta de los metadatos de un archivo.

Los archivos utilizados durante las pruebas deberán ser archivos de prueba y no archivos pertenecientes a la colección real.

---

## 15. Pruebas de búsqueda y relaciones

Se probarán las funcionalidades relacionadas con la exploración de la colección:

* Búsqueda por tags.
* Filtrado de filminas.
* Filtrado de bocetos.
* Consulta de elementos relacionados.
* Consulta de filminas relacionadas mediante tags.
* Construcción de relaciones para la visualización del grafo.

Faker permitirá generar conjuntos de datos suficientemente grandes para comprobar que las consultas funcionan correctamente con múltiples registros y relaciones.

---

## 16. Pruebas del poblamiento asistido por IA

El poblamiento inicial asistido por IA tendrá una estrategia de pruebas independiente.

Las pruebas unitarias de la integración con IA **no dependerán de un modelo real, Internet, VPN ni tiempos de respuesta externos**.

Para estas pruebas se utilizarán respuestas simuladas (*mock* o *fake*) del servicio de IA.

El flujo podrá probarse conceptualmente como:

```text
Imagen de prueba
      ↓
Servicio de IA simulado
      ↓
Información generada
      ↓
Importación de Filminas
      ↓
Gestión de Filminas
      ↓
Base de datos de pruebas
```

Se verificará especialmente que:

* La información generada pueda ser recibida correctamente.
* La aplicación valide la información antes de almacenarla.
* La información pase por `Gestión de Filminas`.
* El servicio de IA no escriba directamente en la base de datos.
* Un error del servicio externo pueda ser manejado adecuadamente.

La integración con el modelo real se probará de manera separada.

---

## 17. Organización de las pruebas

La organización inicial será:

```text
tests/
├── unit/
│   └── domain/
│       ├── test_filmina.py
│       ├── test_boceto.py
│       └── test_tag.py
│
├── integration/
│   ├── test_filmina_repository.py
│   ├── test_relationships.py
│   └── test_database.py
│
├── functional/
│   └── test_registro_filmina.py
│
└── fixtures/
    ├── filminas.py
    ├── bocetos.py
    ├── recursos.py
    └── tags.py
```

La estructura podrá evolucionar a medida que aumente el código del proyecto.

---

## 18. Ejecución de las pruebas

Las pruebas se ejecutarán utilizando el descubrimiento de pruebas incluido en `unittest`.

Ejecutar todas las pruebas:

```bash
python -m unittest discover
```

Ejecutar las pruebas de una carpeta:

```bash
python -m unittest discover tests/unit
```

Ejecutar las pruebas de integración:

```bash
python -m unittest discover tests/integration
```

Ejecutar las pruebas funcionales:

```bash
python -m unittest discover tests/functional
```

Ejecutar una clase o archivo específico:

```bash
python -m unittest tests.unit.domain.test_filmina
```

También podrán ejecutarse pruebas individuales desde el entorno de desarrollo cuando sea necesario.

---

## 19. Casos positivos y negativos

Las pruebas deberán contemplar tanto escenarios válidos como inválidos.

### Caso positivo

```text
Filmina
 ├── Tag 1
 ├── Tag 2
 └── Tag 3

Resultado: operación válida.
```

### Caso negativo

```text
Filmina
 ├── Tag 1
 ├── Tag 2
 ├── Tag 3
 └── Tag 4

Resultado: operación rechazada.
```

Este enfoque también se aplicará a:

* Datos obligatorios.
* Relaciones inválidas.
* Archivos inexistentes.
* Tags duplicados.
* Identificadores.
* Consultas sin resultados.
* Información generada incorrectamente por el servicio de IA.

---

## 20. Trazabilidad

Las pruebas deberán mantener trazabilidad con los elementos de especificación:

```text
Historia de usuario
        ↓
Requisito funcional
        ↓
Regla de negocio
        ↓
Caso de prueba
        ↓
Implementación
```

Por ejemplo:

```text
HU-01 Registrar filmina
        ↓
RF-01 Registrar filminas
        ↓
RN-01 Máximo 3 tags
        ↓
test_filmina_maximo_tres_tags()
        ↓
Filmina / Gestión de Filminas
```

Esto permite relacionar el comportamiento solicitado con su verificación y posterior implementación.

---

## 21. Pruebas manuales

Aunque se priorizarán las pruebas automatizadas, algunas funcionalidades requerirán validación manual.

Entre ellas:

* Presentación visual de la interfaz.
* Navegación entre vistas.
* Visualización del grafo.
* Visualización de archivos digitales.
* Experiencia general de consulta.
* Instalación de la aplicación.
* Ejecución de la aplicación instalada.
* Comportamiento general desde la perspectiva del usuario.

Las pruebas manuales complementan las pruebas automatizadas y no las sustituyen.

---

## 22. Estrategia para un único desarrollador

Al tratarse inicialmente de un proyecto desarrollado por una sola persona, la estrategia buscará mantener rigor sin introducir procesos innecesarios.

Se priorizará:

* TDD.
* `unittest`.
* `Faker` para generación de datos.
* Base de datos de pruebas independiente.
* Fixtures reutilizables.
* Pruebas unitarias, de integración y funcionales.
* Commits pequeños.
* Ramas de corta duración.
* Revisión del `diff` antes de integrar cambios.
* Ejecución de pruebas antes de integrar cambios en `main`.
* Trazabilidad entre historias, requisitos, pruebas e implementación.

La generación automatizada de datos permitirá realizar pruebas con volúmenes mayores de información sin tener que construir manualmente cada registro.

---

## 23. Flujo de regresión

Cuando se encuentre un error:

```text
Error
  ↓
Crear prueba que reproduzca el error
  ↓
RED
  ↓
Corregir implementación
  ↓
GREEN
  ↓
REFACTOR
  ↓
Mantener la prueba como protección contra regresiones
```

De esta manera, los errores encontrados durante el desarrollo contribuyen progresivamente a fortalecer la suite de pruebas.

---

## 24. Evolución de la estrategia

A medida que la aplicación evolucione podrán incorporarse:

* Pruebas de rendimiento.
* Pruebas de instalación.
* Pruebas de compatibilidad.
* Pruebas automatizadas de interfaz.
* Integración continua (CI).
* Pruebas con volúmenes mayores de datos generados.
* Estrategias adicionales de generación de datos.

Estas herramientas se incorporarán únicamente cuando aporten valor al proyecto.

---

## 25. Relación con otras páginas

* [Requisitos](Requisitos)
* [Historias de usuario](Historias-de-usuario)
* [Desarrollo](Desarrollo)
* [Estructura del proyecto](Estructura-del-proyecto)
* [Flujo de trabajo Git](Flujo-de-trabajo-Git)
* [Arquitectura](Arquitectura)
* [Diseño técnico](Diseno-tecnico)
