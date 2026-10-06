# Rama protegida

## Configuración del ruleset

En **Settings → Rules → Rulesets** se creó un *branch ruleset* con esta configuración:

- **Nombre:** `proteger-main`
- **Enforcement status:** Active
- **Target branches:** Include default branch (`main`)
- **Require a pull request before merging:** activado
- **Require status checks to pass:** activado, con el check obligatorio `Build, pruebas y cobertura`

Con esto ya no se puede hacer push directo a `main`: todo cambio debe entrar por un Pull Request, y el Pull Request solo se puede integrar si el pipeline está en verde.

## Prueba del bloqueo

Para comprobar que la regla funciona se creó la rama `prueba-rota` y se modificó a propósito una prueba de `CalculadoraNotasTest` para que esperara un valor incorrecto (4.0 en lugar de 5.0). Luego se abrió un Pull Request de `prueba-rota` hacia `main`.

<img width="1917" height="781" alt="paso5-pr-bloqueado" src="https://github.com/user-attachments/assets/024254d6-7816-441f-9af6-03b34d4086ff" />

En la captura se observa que:

- Aparece **"All checks have failed"**, con dos checks fallidos: uno disparado por el `push` de la rama y otro por el `pull_request`.
- Ambos checks tienen la etiqueta **Required**, lo que confirma que el ruleset los exige.
- El botón **Merge pull request** está deshabilitado, así que el cambio defectuoso no puede llegar a `main`.

El Pull Request no se integró.