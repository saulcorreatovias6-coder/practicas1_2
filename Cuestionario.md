# Cuestionario de Repaso: Git y GitHub

1. **¿Qué significa que un archivo aparezca como *Untracked* en `git status`?**
   El archivo existe en la carpeta, pero Git aún no rastrea sus cambios ni lo ha incluido en el historial.

2. **¿Qué comando permite revisar línea por línea los cambios antes de hacer `git add`?**
   `git diff`

3. **¿Qué ocurre con `README.md` en `master` si lo modificas y haces commit dentro de otra rama?**
   Permanece sin cambios en `master`, ya que cada rama aísla su propio historial hasta que se fusionan.

4. **¿Cómo sacas un archivo del *staging area* sin perder lo que escribiste dentro?**
   Con `git restore --staged <archivo>`.

5. **¿Cómo deshaces un commit que ya subiste a GitHub sin borrar el historial?**
   Con `git revert <id-commit>`, que crea un nuevo commit inverso, seguido de `git push`.

6. **¿Qué diferencia hay entre `git fetch` y `git pull`?**
   `git fetch` solo descarga los cambios remotos para revisarlos; `git pull` los descarga y los fusiona automáticamente en tu rama actual.

7. **¿Por qué se crea vacío el repositorio en GitHub antes del primer `git push`?**
   Para evitar que GitHub genere un commit inicial distinto que choque con tu historial local.
