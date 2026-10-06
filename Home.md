# Taller de Integración Continua con GitHub Actions

## Integrantes

| Nombre | Correo institucional |
|---|---|
| David Carvajal Velandia | davidcave@unisabana.edu.co |

## Propósito del taller

El objetivo de este taller es configurar un **pipeline de Integración Continua (CI)** con GitHub Actions sobre un proyecto Java + Maven. En cada push el pipeline compila el proyecto, ejecuta las pruebas unitarias con JUnit, mide la cobertura con JaCoCo y **falla si la cobertura de líneas baja del 80%**. Además, la rama `main` quedó protegida para que ningún cambio con el pipeline en rojo pueda integrarse.

La aplicación usada es una calculadora de la nota definitiva con tres cortes (30% - 30% - 40%). El foco del taller no es la calculadora sino el pipeline que la verifica.

## Contenido del Wiki

- [El pipeline](El-pipeline): explicación de cada bloque del `ci.yml`.
- [Evidencias](Evidencias): ejecuciones en verde y en rojo de los pasos 2, 3 y 4.
- [Cobertura](Cobertura): reporte de JaCoCo.
- [Rama‐protegida](Rama‐protegida): ruleset y Pull Request bloqueado.
- [Reflexión final](Reflexión-final): reflexión.

---

*Taller basado en el material del profesor César Augusto Vega Fernández – Diseño y Arquitectura de Software, Universidad de La Sabana (licencia CC BY-NC-SA 4.0).*
