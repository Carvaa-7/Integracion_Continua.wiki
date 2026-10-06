# Reflexión final

## ¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas fallidas y por cobertura?

Los tres dejan el pipeline en rojo, pero fallan en etapas distintas de `mvn verify` y significan cosas diferentes:

- **Por compilación** (paso 3, Red): el código ni siquiera compila, por ejemplo porque una prueba llama a un método que no existe (`cannot find symbol`). El pipeline se detiene antes de ejecutar cualquier prueba, así que tampoco hay reporte de cobertura.
- **Por pruebas fallidas**: el código compila, pero al menos una prueba no obtiene el resultado esperado. Significa que el comportamiento del código no es el correcto. Fue lo que pasó en el Pull Request del paso 5.
- **Por cobertura** (paso 4): el código compila y **todas las pruebas pasan**, pero hay demasiado código que ninguna prueba ejecuta. No significa que el código esté mal, sino que no hay suficiente evidencia de que esté bien.

Distinguirlos ayuda a saber qué arreglar: un error de compilación se corrige en el código, una prueba fallida obliga a revisar la lógica (o la prueba), y la falta de cobertura se resuelve escribiendo pruebas nuevas.

## ¿Qué garantiza y qué no garantiza un 80% de cobertura?

Garantiza que al menos el 80% de las líneas del código **se ejecutaron** durante las pruebas, así que no puede entrar código nuevo completamente sin probar, como pasó con el método `concepto` en el paso 4.

Lo que **no** garantiza es que ese código se haya **verificado**. La cobertura mide qué líneas se ejecutaron, no si las pruebas comprobaron el resultado. Una prueba que llame a `concepto(4.8)` sin ningún `assert` sube la cobertura igual que una prueba bien hecha, pero no detectaría un error. Tampoco garantiza que se hayan probado los casos de borde (por ejemplo 4.5 contra 4.4) ni todas las ramas de una condición. Por eso en el paso 4 las pruebas se escribieron con aserciones y probando los valores límite de cada rango.

## ¿Por qué el umbral de cobertura se define en el `pom.xml` y no en el YAML?

Porque así el umbral es parte del **build** y no del servidor de CI. Cualquier persona que ejecute `mvn verify` en su computador obtiene exactamente el mismo resultado que el pipeline, así que puede saber antes de hacer push si su cambio va a pasar. Además, si mañana se cambia de GitHub Actions a GitLab CI u otra herramienta, el umbral sigue funcionando sin reescribirlo, porque el YAML solo ejecuta `mvn verify`. Si estuviera en el YAML, el resultado local y el del servidor podrían ser distintos.

## ¿Qué tendríamos que agregarle a este pipeline para cumplir la entrega 3 del proyecto?

Según lo que plantea el taller, este pipeline es la base y le faltaría:

- **Contenerización con Docker:** construir una imagen del proyecto dentro del pipeline para que se ejecute igual en cualquier entorno.
- **Escaneos de seguridad (DevSecOps):** análisis de vulnerabilidades en las dependencias y en la imagen Docker, y análisis estático del código.
- **Despliegue continuo (CD):** que cuando el pipeline esté en verde en `main`, el proyecto se despliegue automáticamente.

Además, en el repositorio del proyecto habría que adaptar el pipeline al lenguaje del equipo, mantener el umbral del 80%, publicar los reportes como artefactos y proteger `main` igual que en este taller.