# Flujo de trabajo Git

## 1. Objetivo

El proyecto utiliza un **flujo de trabajo Git simplificado para un único desarrollador**, inspirado en los principios de GitFlow.

El objetivo es mantener la rama `main` siempre estable, trabajar los cambios de forma aislada y conservar trazabilidad entre las historias de usuario, los commits, las pruebas y las versiones del sistema.

A diferencia del GitFlow tradicional, el proyecto no utiliza una rama permanente `develop` ni ramas `release/*`. Para un único desarrollador, estas ramas introducirían pasos adicionales sin aportar un beneficio proporcional.

El flujo principal es:

```text
main
 │
 ├── feature/*
 ├── fix/*
 └── hotfix/*
```

Las versiones estables se identifican mediante **tags de Git**.

Esta página describe la estrategia de ramas, el flujo de integración y las convenciones de trabajo. La preparación del entorno se documenta en [Configuración del entorno](Desarrollo) y la estrategia de pruebas en [Pruebas](Pruebas).

---

# 2. Principios del flujo

El flujo de trabajo se basa en los siguientes principios:

1. `main` representa siempre el estado estable del proyecto.
2. El desarrollo cotidiano no se realiza directamente sobre `main`.
3. Cada cambio significativo se desarrolla en una rama independiente.
4. Una rama debe tener un objetivo concreto y acotado.
5. Antes de integrar un cambio deben ejecutarse las pruebas relevantes.
6. Los cambios deben ser pequeños y trazables.
7. Las versiones estables se identifican mediante tags.
8. No se utilizarán ramas permanentes que no aporten valor al desarrollo individual.
9. Las decisiones de Git deben facilitar el desarrollo, no convertirse en una carga administrativa.
10. La historia de Git debe permitir identificar por qué y cuándo se incorporó cada cambio.

---

# 3. Ramas del repositorio

## `main`

Es la rama principal y representa el estado estable del proyecto.

`main` debe:

* contener únicamente cambios verificados;
* poder ejecutarse desde su estado actual;
* tener las pruebas relevantes aprobadas;
* utilizar tags para identificar versiones publicadas;
* permanecer libre de cambios experimentales.

No se deben desarrollar funcionalidades directamente sobre `main`.

La rama `main` puede visualizarse como:

```text
main
 │
 ├── v0.1.0
 ├── v0.2.0
 └── v1.0.0
```

---

## Ramas de funcionalidad: `feature/*`

Se utilizan para desarrollar nuevas funcionalidades.

Preferiblemente, una rama corresponde a una historia de usuario o a una unidad de trabajo suficientemente pequeña para ser integrada de forma independiente.

Ejemplos:

```text
feature/HU-01-registrar-filmina
feature/HU-04-clasificar-con-tags
feature/HU-06-buscar-por-tags
feature/HU-08-visualizar-relaciones
```

Cuando una historia de usuario sea demasiado grande para una sola rama, puede dividirse en varias ramas de trabajo siempre que cada una tenga un objetivo claro.

---

## Ramas de corrección: `fix/*`

Se utilizan para corregir errores encontrados durante el desarrollo.

Ejemplos:

```text
fix/validacion-maximo-tags
fix/consulta-bocetos
fix/ruta-archivo-filmina
```

Estas ramas parten de `main`, salvo que la corrección corresponda exclusivamente a un cambio que todavía no haya sido integrado.

---

## Ramas de corrección urgente: `hotfix/*`

Se reservan para corregir problemas críticos en una versión ya publicada.

Ejemplos:

```text
hotfix/error-inicio-aplicacion
hotfix/0.1.1
```

Durante las primeras etapas del proyecto probablemente no serán necesarias. Se incorporan como mecanismo disponible para el momento en que exista una versión distribuida que necesite una corrección urgente.

---

# 4. Ramas que no se utilizan

El proyecto no utiliza inicialmente:

```text
develop
release/*
```

Estas ramas son características de una implementación más completa de GitFlow, pero no son necesarias para el flujo de trabajo de un único desarrollador.

La ausencia de `develop` significa que `main` cumple simultáneamente dos funciones:

```text
main
 │
 ├── rama estable
 └── rama base para nuevo desarrollo
```

La estabilidad se mantiene mediante la disciplina de trabajar siempre en ramas de funcionalidad o corrección y verificar los cambios antes de integrarlos.

La ausencia de `release/*` significa que la preparación de una versión se realiza directamente sobre una rama de trabajo cuando sea necesario, y posteriormente se integra en `main` y se crea un tag.

---

# 5. Flujo normal de desarrollo

El flujo general es:

```text
                    ┌──────────────────┐
                    │      main        │
                    │  estado estable  │
                    └────────┬─────────┘
                             │
                             ▼
                    Crear feature/* o fix/*
                             │
                             ▼
                    Desarrollo + TDD
                             │
                    RED → GREEN → REFACTOR
                             │
                             ▼
                    Ejecutar comprobaciones
                             │
                             ▼
                    Merge hacia main
                             │
                             ▼
                    ┌──────────────────┐
                    │      main        │
                    │ cambio integrado │
                    └────────┬─────────┘
                             │
                             ▼
                       Tag de versión
```

---

## 5.1. Actualizar `main`

Antes de comenzar un nuevo trabajo:

```bash
git switch main
git pull --ff-only origin main
```

El uso de `--ff-only` evita crear merges accidentales al actualizar la rama local.

---

## 5.2. Crear una rama de trabajo

Para una nueva funcionalidad:

```bash
git switch -c feature/HU-01-registrar-filmina
```

Para una corrección:

```bash
git switch -c fix/validacion-maximo-tags
```

La rama se crea siempre a partir de un `main` actualizado.

---

# 6. Desarrollo mediante TDD

Las funcionalidades se desarrollan siguiendo el ciclo:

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
Mejorar la implementación manteniendo las pruebas
```

Por ejemplo, para la regla:

```text
Una filmina no puede tener más de 3 tags.
```

La secuencia puede ser:

```text
feature/HU-04-clasificar-con-tags
        │
        ├── test: valida máximo de tres tags
        │
        ├── feat: implementa límite de tags
        │
        └── refactor: mejora validación de tags
```

El detalle de la estrategia TDD se encuentra en [Pruebas](Pruebas).

---

# 7. Commits

Los commits deben ser pequeños y representar un cambio coherente.

Se recomienda utilizar:

```text
<tipo>: <descripción breve>
```

Tipos principales:

| Tipo       | Uso                                             |
| ---------- | ----------------------------------------------- |
| `feat`     | Nueva funcionalidad                             |
| `fix`      | Corrección de un error                          |
| `test`     | Creación o modificación de pruebas              |
| `refactor` | Cambio estructural sin modificar comportamiento |
| `docs`     | Documentación                                   |
| `build`    | Dependencias o configuración de construcción    |

Ejemplos:

```text
test: agrega prueba para máximo de tres tags
feat: implementa validación de tags
refactor: extrae validación de clasificación
docs: actualiza modelo de dominio
```

No es necesario realizar un commit por cada pequeño cambio realizado. El objetivo es que cada commit represente una unidad lógica comprensible.

---

# 8. Publicar una rama

Aunque el desarrollo sea individual, las ramas pueden publicarse en el repositorio remoto como respaldo:

```bash
git push -u origin feature/HU-01-registrar-filmina
```

Esto resulta especialmente útil cuando se trabaja desde varios equipos o cuando se desea conservar el estado del trabajo fuera de la máquina local.

La integración no requiere obligatoriamente un Pull Request.

---

# 9. Verificación antes del merge

Antes de integrar una rama en `main`, se debe comprobar:

* las pruebas relevantes pasan;
* la aplicación inicia correctamente cuando el cambio lo requiere;
* no existen errores de sintaxis;
* no existen archivos temporales o credenciales en el commit;
* el diff contiene únicamente cambios relacionados con el objetivo de la rama;
* la documentación afectada está actualizada.

Como desarrollador único, estas comprobaciones sustituyen en buena medida la revisión de código que normalmente realizaría otro desarrollador.

La revisión debe ser deliberada aunque no exista otra persona aprobando el cambio.

---

# 10. Integrar una funcionalidad

Una vez verificada la rama:

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff feature/HU-01-registrar-filmina
git push origin main
```

Se utiliza `--no-ff` para conservar en el historial el hecho de que el cambio se desarrolló como una unidad independiente.

Por ejemplo:

```text
*   Merge feature/HU-01-registrar-filmina
|\
| * feat: implementa registro de filminas
| * test: agrega pruebas de registro
|/
* estado anterior de main
```

Esto facilita posteriormente relacionar el historial de Git con las historias de usuario.

---

# 11. Eliminar una rama terminada

Después de integrar correctamente una rama:

```bash
git branch -d feature/HU-01-registrar-filmina
```

Si la rama también fue publicada:

```bash
git push origin --delete feature/HU-01-registrar-filmina
```

Eliminar la rama no elimina los commits que ya fueron integrados en `main`.

El repositorio conserva el historial mediante el merge.

---

# 12. Preparación de versiones

Cuando `main` alcanza un estado que debe identificarse como una versión, se crea un tag.

Por ejemplo:

```bash
git switch main
git pull --ff-only origin main

git tag -a v0.1.0 -m "Versión 0.1.0"

git push origin v0.1.0
```

El flujo es:

```text
feature/*
     │
     ▼
   main
     │
     ▼
  v0.1.0
```

No es necesario crear una rama `release/*` para preparar la versión.

Si la versión requiere una modificación antes de publicarse, se crea una rama temporal:

```text
main
 │
 └── fix/preparar-v0.1.0
```

Una vez corregida:

```text
fix/preparar-v0.1.0
          │
          ▼
         main
          │
          ▼
        v0.1.0
```

---

# 13. Correcciones urgentes

Cuando exista una versión publicada y aparezca un problema crítico:

```bash
git switch main
git pull --ff-only origin main

git switch -c hotfix/0.1.1
```

Después de implementar y verificar la corrección:

```bash
git switch main
git merge --no-ff hotfix/0.1.1

git tag -a v0.1.1 -m "Versión 0.1.1"

git push origin main --follow-tags
```

La rama puede eliminarse después de la integración:

```bash
git branch -d hotfix/0.1.1
git push origin --delete hotfix/0.1.1
```

Como no existe una rama `develop`, no es necesario realizar una segunda integración.

La siguiente rama `feature/*` partirá de `main`, que ya contiene la corrección.

---

# 14. Mantener `main` saludable

Al trabajar como único desarrollador, no se utilizan Pull Requests obligatorios ni revisiones por aprobación.

La estabilidad de `main` se mantiene mediante reglas operativas:

* No desarrollar directamente sobre `main`.
* Integrar únicamente ramas verificadas.
* Ejecutar las pruebas relevantes antes del merge.
* Revisar el diff antes de integrar.
* Mantener `main` ejecutable.
* No utilizar `push --force` sobre `main`.
* Crear tags para las versiones publicadas.
* Corregir inmediatamente los problemas detectados en `main`.

La ausencia de un segundo desarrollador no elimina la necesidad de revisar los cambios. Simplemente cambia la naturaleza de la revisión: pasa de una **revisión por pares** a una **verificación individual estructurada**.

---

# 15. Relación con las historias de usuario

Siempre que sea posible, una rama debe relacionarse con una historia de usuario.

Por ejemplo:

```text
HU-01 Registrar una filmina
        │
        ▼
feature/HU-01-registrar-filmina
        │
        ├── test: ...
        ├── feat: ...
        └── refactor: ...
        │
        ▼
      main
        │
        ▼
      v0.1.0
```

Esto permite mantener una relación entre:

```text
Historia de usuario
        ↓
Rama
        ↓
Commits
        ↓
Pruebas
        ↓
Implementación
        ↓
Versión
```

Esta trazabilidad es especialmente útil en un proyecto individual porque reduce el esfuerzo necesario para recordar por qué se realizó un cambio y qué partes del sistema fueron afectadas.

---

# 16. Convención para nombres de ramas

Se utilizarán nombres descriptivos y breves.

### Funcionalidades

```text
feature/HU-01-registrar-filmina
feature/HU-06-buscar-por-tags
feature/HU-08-visualizar-relaciones
```

### Correcciones

```text
fix/validacion-maximo-tags
fix/error-consulta-recursos
```

### Correcciones urgentes

```text
hotfix/error-inicio
hotfix/0.1.1
```

Los nombres deben utilizar minúsculas y separar palabras mediante guiones.

---

# 17. Reglas para un único desarrollador

El flujo está diseñado para minimizar la sobrecarga administrativa.

Por esta razón:

* No se requiere Pull Request para cada cambio.
* No se mantiene una rama `develop`.
* No se mantienen ramas `release/*`.
* No se mantienen ramas de larga duración.
* Las ramas `feature/*` deben ser relativamente cortas.
* Las versiones se identifican mediante tags.
* La documentación debe actualizarse únicamente cuando una decisión estable cambie.
* Las decisiones importantes deben quedar registradas en la documentación del proyecto.

La regla general es:

> **La estructura de Git debe proporcionar control y trazabilidad sin introducir procesos que no aporten valor a un desarrollador único.**

---

# 18. Flujo resumido

El flujo normal de trabajo es:

```text
1. Actualizar main

       ↓

2. Crear feature/* o fix/*

       ↓

3. Escribir pruebas

       ↓

4. RED → GREEN → REFACTOR

       ↓

5. Revisar cambios y ejecutar comprobaciones

       ↓

6. Merge --no-ff hacia main

       ↓

7. Push de main

       ↓

8. Crear tag cuando corresponda

       ↓

9. Eliminar la rama terminada
```

Para una corrección urgente:

```text
main
 │
 └── hotfix/*
       │
       ▼
     main
       │
       ▼
    tag vX.Y.Z
```

---

# 19. Evolución futura del flujo

La estrategia podrá modificarse si cambian las condiciones del proyecto.

Por ejemplo, si posteriormente participan varios desarrolladores, puede considerarse:

* Pull Requests obligatorios;
* protección de `main`;
* revisión por pares;
* CI/CD;
* una rama `develop`;
* ramas `release/*`;
* reglas adicionales de integración.

Estas medidas no forman parte del flujo inicial porque el proyecto está diseñado actualmente para ser desarrollado por una sola persona.

La estrategia de Git debe evolucionar junto con las necesidades reales del proyecto y no anticipar una estructura de colaboración que todavía no existe.

---

# 20. Relación con otras páginas

* [Configuración del entorno](Desarrollo) — preparación de la máquina y ejecución local.
* [Estructura del proyecto](Estructura-del-proyecto) — organización física del código.
* [Pruebas](Pruebas) — estrategia y organización de las pruebas.
* [Arquitectura](Arquitectura) — organización arquitectónica del sistema.
* [Instalación y distribución](Instalacion-y-distribucion) — publicación e instalación de versiones.

Esta página define el flujo de trabajo Git utilizado inicialmente para el desarrollo individual de la Plataforma Olga de Chica.
