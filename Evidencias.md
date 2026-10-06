# Evidencias

## Paso 2: Primer pipeline en verde

Se agregó el archivo `integrantes.txt` y se hizo push. El pipeline se ejecutó correctamente: las 11 pruebas pasaron, se cumplió el umbral de cobertura y el build terminó en `BUILD SUCCESS`.

<img width="1042" height="840" alt="paso2-actions-verde" src="https://github.com/user-attachments/assets/3092a2ca-413d-4914-a060-e463066ac9ea" />
-actions-verde.png`

<img width="752" height="617" alt="image" src="https://github.com/user-attachments/assets/0dc87613-e102-4d1e-866e-3fd690bbf066" />

En el log se observa `Tests run: 11, Failures: 0, Errors: 0, Skipped: 0`, luego `All coverage checks have been met.` y finalmente `BUILD SUCCESS`.

## Paso 3: TDD en el pipeline (Red → Green)

### Red: solo la prueba

Se creó `NotaNecesariaTest.java` con las pruebas del método `notaNecesariaTercerCorte`, **sin implementar el método**. El pipeline quedó en rojo porque la prueba ni siquiera compila: el compilador no encuentra el método (`cannot find symbol`).

<img width="1756" height="592" alt="paso3-rojo-cannot-find-symbol" src="https://github.com/user-attachments/assets/fac122d3-31c3-4601-8e50-a2689b1937f6" />

Este es un **rojo por compilación**: el pipeline se detiene en la etapa de compilación y nunca llega a ejecutar las pruebas.

### Green: implementación

Se implementó `notaNecesariaTercerCorte(corte1, corte2)` en `CalculadoraNotas` con la fórmula (3.0 − 0.3·corte1 − 0.3·corte2) / 0.4, redondeando hacia arriba a una décima. Si el resultado es mayor que 5.0 se lanza `IllegalStateException` (ya no es posible aprobar) y si es menor que 0.0 se devuelve 0.0. El pipeline volvió a verde con 16 pruebas ejecutadas.

<img width="1907" height="386" alt="paso3-verde" src="https://github.com/user-attachments/assets/876155f8-75d4-4173-ac0f-0865038fa48b" />

## Paso 4: Rojo por cobertura

### Rojo: método sin pruebas

Se agregó el método `concepto(definitiva)` sin escribirle pruebas. **Todas las pruebas pasaron**, pero el pipeline quedó en rojo porque la cobertura de líneas bajó del 80%. JaCoCo reportó un mensaje como:

```
Rule violated for bundle calculadora-notas: lines covered ratio is 0.XX, but expected minimum is 0.80
```
<img width="1916" height="397" alt="paso4-rojo" src="https://github.com/user-attachments/assets/54b356ae-ac11-48da-83b6-701d8e4cca93" />


### Verde: pruebas que faltaban

Se escribieron pruebas parametrizadas para `concepto` que verifican los cuatro resultados posibles y, sobre todo, **los valores de borde** de cada rango (4.5, 4.4, 4.0, 3.9, 3.0, 2.9), además de una prueba que verifica que se rechaza una definitiva fuera de rango (6.0). Todas usan aserciones (`assertEquals`, `assertThrows`), así que no solo suben la cobertura sino que verifican el comportamiento. El pipeline volvió a verde.

<img width="1917" height="402" alt="paso4-verde" src="https://github.com/user-attachments/assets/cfc0cd83-5465-410e-8053-5b6e5d51a4a3" />
