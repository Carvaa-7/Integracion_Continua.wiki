# Cobertura

El reporte de cobertura lo genera **JaCoCo** en cada ejecución del pipeline y se publica como artefacto con el nombre **reportes**. Para verlo se descarga el artefacto desde la página Summary de la ejecución, se descomprime y se abre `site/jacoco/index.html`.

## Resumen de cobertura en la ejecución

<img width="1917" height="866" alt="paso2-resumen-cobertura" src="https://github.com/user-attachments/assets/b0f355ee-65de-47d6-be99-be2922d5f315" />


## Reporte JaCoCo

<img width="1917" height="418" alt="Captura de pantalla 2026-10-06 142932" src="https://github.com/user-attachments/assets/a4200ab4-bed5-4e6e-a53b-80dd72035e63" />


El reporte muestra, por paquete y por clase, el porcentaje de instrucciones, ramas y líneas que fueron ejecutadas por las pruebas. El umbral del taller se aplica a la **cobertura de líneas** y está configurado en el `pom.xml`:

```xml
<jacoco.cobertura.minima>0.80</jacoco.cobertura.minima>
```

Si la cobertura de líneas queda por debajo de ese valor, el goal `check` de JaCoCo hace fallar el build, como se ve en el paso 4 de las [Evidencias](Evidencias).