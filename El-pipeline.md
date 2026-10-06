
El pipeline está definido en el archivo `.github/workflows/ci.yml`. A continuación se explica cada bloque.

## `name: CI`

Es el nombre del workflow. Es el que aparece en la pestaña **Actions** del repositorio.

## `on:` (cuándo se ejecuta)

```yaml
on:
  push:
  pull_request:
    branches: [main]
  workflow_dispatch:
```

Define los eventos que disparan el pipeline. Se ejecuta en **cada push a cualquier rama**, en **cada Pull Request hacia `main`** y también se puede lanzar a mano desde la pestaña Actions gracias a `workflow_dispatch`. Por eso en el Pull Request del paso 5 aparecen dos checks: uno por el push de la rama y otro por el Pull Request.

## `permissions: contents: read`

Aplica el principio de **mínimo privilegio**: el pipeline solo puede leer el código del repositorio, no puede modificarlo ni publicar nada. Si alguien lograra inyectar código malicioso en el pipeline, el daño posible sería mucho menor.

## `jobs` y `runs-on: ubuntu-latest`

```yaml
jobs:
  build-y-pruebas:
    name: Build, pruebas y cobertura
    runs-on: ubuntu-latest
```

Un workflow se compone de uno o varios *jobs*. Aquí hay uno solo, llamado **"Build, pruebas y cobertura"** (este es el nombre del check que se exige en la rama protegida). `runs-on: ubuntu-latest` indica que corre en una máquina virtual Ubuntu que GitHub crea **nueva y limpia en cada ejecución**, así que el resultado no depende de nada instalado en el computador de un desarrollador.

## Paso: Descargar el código (`actions/checkout`)

Descarga en la máquina virtual el código exacto del commit que disparó el pipeline. Sin este paso la máquina estaría vacía.

## Paso: Instalar Java 17 (`actions/setup-java`)

Instala Java 17 (distribución Temurin) y activa `cache: maven`, que guarda las dependencias descargadas entre ejecuciones. Así las siguientes ejecuciones no tienen que descargar todo de nuevo y el pipeline es más rápido.

## Paso: Compilar, probar y verificar cobertura (`mvn -B verify`)

Es el paso principal. El comando `mvn verify` ejecuta en orden:

1. Compilación del código.
2. Pruebas unitarias con JUnit (plugin Surefire).
3. Generación del reporte de cobertura con JaCoCo.
4. Verificación del umbral: si la cobertura de líneas es menor al 80% (definido en el `pom.xml` con `jacoco.cobertura.minima`), el build falla.

Si cualquiera de estas etapas falla, el paso falla y el pipeline queda en rojo. La opción `-B` (batch mode) hace que Maven no pida interacción y genere un log más limpio.

## Paso: Resumen de cobertura

Lee el archivo `jacoco.csv` que generó JaCoCo, calcula el porcentaje de líneas cubiertas y lo escribe en el **resumen de la ejecución** (la página Summary). Tiene `if: always()`, así que corre aunque el paso anterior haya fallado; si no hay reporte, escribe un mensaje indicándolo.

## Paso: Publicar reportes de pruebas y cobertura (`actions/upload-artifact`)

Sube como **artefacto** las carpetas `target/surefire-reports/` (resultados de las pruebas) y `target/site/jacoco/` (reporte HTML de cobertura), para poder descargarlos y revisarlos después. También usa `if: always()`, porque justamente cuando el build falla es cuando más se necesitan los reportes para entender la causa.