# Reporte de Práctica 1: Tu primer repositorio, de local a GitHub

**Alumno:** Saúl Correa Tovías  
**Usuario de GitHub:** `saulcorreatovias6-coder`  
**Repositorio:** <https://github.com/saulcorreatovias6-coder/practica-git>  
**Sistema Operativo:** Linux Mint  

---

## Objetivo
Crear un proyecto local desde la terminal, gestionar múltiples versiones mediante commits utilizando el flujo de trabajo de Git (`init`, `status`, `add`, `commit`, `diff`, `log`), configurar reglas de exclusión con `.gitignore` y vincular el repositorio local con GitHub para respaldar el historial en la nube.

---

## Desarrollo de la Práctica

### Paso 1 y 2. Creación del directorio e inicialización del repositorio
Se creó la carpeta `practica-git`, se accedió a ella y se inicializó el repositorio local vacío, verificando su estado inicial:

```bash
mkdir practica-git
cd practica-git
git init
git status
```

**Resultado obtenido:**
```text
Inicializado repositorio Git vacío en /home/saul/practica-git/.git/
En la rama main

No hay commits todavía
no hay nada para confirmar (crea/copia archivos y usa "git add" para hacerles seguimiento)
```

---

### Paso 3 y 4. Creación del primer archivo y primer commit
Se creó el archivo `pendientes.md`, se verificó como archivo sin seguimiento (*untracked*), se envió al área de preparación (*staging area*) y se confirmó el primer commit:

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
git add pendientes.md
git status
git commit -m "Crea lista de pendientes"
```

**Resultado obtenido:**
```text
[main (commit-raíz) d3c9da9] Crea lista de pendientes
 1 file changed, 1 insertion(+)
 create mode 100644 pendientes.md
```

---

### Paso 5. Modificación de archivo, revisión de diferencias y segundo commit
Se añadieron dos tareas a `pendientes.md`, se inspeccionaron las líneas agregadas mediante `git diff` y se registró el segundo commit:

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
git diff
git add .
git commit -m "Agrega dos tareas a la lista"
```

**Resultado obtenido (`git diff` y `commit`):**
```diff
@@ -1 +1,3 @@
 # Mi lista de pendientes
+- Aprender Git
+- Crear mi cuenta de GitHub
```
```text
[main da4c5d0] Agrega dos tareas a la lista
 1 file changed, 2 insertions(+)
```

---

### Paso 6 y 7. Creación de `README.md`, tercer commit y revisión del historial
Se generó el archivo `README.md` con la descripción del proyecto, se confirmó el tercer commit y se consultó el historial resumido con `git log --oneline`:

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
git log --oneline
```

**Resultado obtenido:**
```text
e429f52 (HEAD -> main) Agrega README
da4c5d0 Agrega dos tareas a la lista
d3c9da9 Crea lista de pendientes
```

---

### Paso 8 y 9. Vinculación con GitHub y subida del repositorio
Tras crear el repositorio vacío `practica-git` en GitHub, se configuró el origen remoto, se renombró la rama principal a `master` y se subieron los commits al servidor remoto:

```bash
git remote add origin https://github.com/saulcorreatovias6-coder/practica-git.git
git remote -v
git branch -M master
git push -u origin master
```

**Resultado obtenido:**
```text
Enumerando objetos: 9, listo.
Contando objetos: 100% (9/9), listo.
Compresión delta usando hasta 12 hilos
Comprimiendo objetos: 100% (5/5), listo.
Escribiendo objetos: 100% (9/9), 834 bytes | 417.00 KiB/s, listo.
Total 9 (delta 0), reusados 0 (delta 0), pack-reusados 0
To https://github.com/saulcorreatovias6-coder/practica-git.git
 * [new branch]      master -> master
rama 'master' configurada para rastrear 'origin/master'.
```

---

### Actividad Extra: Ignorar archivos con `.gitignore`
Se creó el archivo `.gitignore` con las reglas `*.log` y `secretos/`, y se comprobó mediante un archivo de prueba `prueba.log` que Git omite su seguimiento:

```bash
printf "*.log\nsecretos/\n" > .gitignore
touch prueba.log
git status
git add .gitignore
git commit -m "Agrega .gitignore"
git push
```

**Resultado obtenido:**
Al ejecutar `git status`, `prueba.log` fue ignorado por completo y únicamente apareció `.gitignore` como archivo sin seguimiento. Posteriormente, `.gitignore` se subió al repositorio remoto en el commit `cfa11b8`:

```text
[master cfa11b8] Agrega .gitignore
 1 file changed, 2 insertions(+)
 create mode 100644 .gitignore
To https://github.com/saulcorreatovias6-coder/practica-git.git
   e429f52..cfa11b8  master -> master
```

---

## Conclusión
Se completó exitosamente el ciclo de trabajo básico de Git y GitHub. El repositorio remoto refleja los 4 commits realizados (`pendientes.md`, `README.md` y `.gitignore`) manteniendo el historial ordenado y limpio.# Reporte de Práctica 2: Ramas y Pull Request

**Alumno:** Saúl Correa Tovías

**Usuario de GitHub:** `saulcorreatovias6-coder`

**Repositorio:** <https://github.com/saulcorreatovias6-coder/practica-git>

**Sistema Operativo:** Linux Mint

## Objetivo

Simular un flujo de trabajo colaborativo real utilizando Git y GitHub mediante la creación de ramas aisladas (`switch`, `branch`), la publicación de cambios remotos (`push`), la apertura y fusión de un Pull Request (`merge`), la sincronización local (`pull`) y la reversión controlada de errores (`restore` y `revert`).

## Desarrollo de la Práctica

### Paso 1 y 2. Verificación de actualización y creación de nueva rama

Se comprobó que la rama principal `master` estuviera sincronizada con el repositorio remoto y se creó la nueva rama `agrega-seccion-metas` cambiando automáticamente a ella:

```bash
git switch master
git pull
git switch -c agrega-seccion-metas
git branch
```

**Resultado obtenido:**

```text
Ya en 'master'
Tu rama está actualizada con 'origin/master'.
Ya está actualizado.
Cambiado a nueva rama 'agrega-seccion-metas'
* agrega-seccion-metas
  master
```

### Paso 3. Modificación de `README.md` en la rama de trabajo

Dentro de la rama `agrega-seccion-metas`, se añadió la sección de metas al archivo `README.md`, se revisaron las diferencias con `git diff` y se registró el commit `d8e6249`:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```

**Resultado obtenido:**

```text
[agrega-seccion-metas d8e6249] Agrega sección de metas al README
 1 file changed, 4 insertions(+)
```

### Paso 4. Comprobación del aislamiento entre ramas

Se alternó entre `master` y `agrega-seccion-metas` para verificar que los cambios realizados en la rama secundaria no alteran la rama principal antes de ser fusionados:

```bash
git switch master
cat README.md
```

**Salida en `master` (sin modificaciones):**

```text
Proyecto de práctica para aprender Git
```

```bash
git switch agrega-seccion-metas
cat README.md
```

**Salida en `agrega-seccion-metas` (con los cambios):**

```text
Proyecto de práctica para aprender Git

## Metas
- Dominar los comandos básicos de Git
- Colaborar en un proyecto de GitHub
```

### Paso 5, 6 y 7. Publicación de la rama y Pull Request en GitHub

Se subió la rama `agrega-seccion-metas` al repositorio remoto en GitHub:

```bash
git push -u origin agrega-seccion-metas
```

**Resultado obtenido:**

```text
To https://github.com/saulcorreatovias6-coder/practica-git.git
 * [new branch]      agrega-seccion-metas -> agrega-seccion-metas
rama 'agrega-seccion-metas' configurada para rastrear 'origin/agrega-seccion-metas'.
```

**Procedimiento realizado en la interfaz web de GitHub:**

1. En el repositorio `saulcorreatovias6-coder/practica-git`, se abrió el Pull Request **#1** desde la comparación **base: `master` ← compare: `agrega-seccion-metas`**.
2. Se asignó el título **`Agrega sección de metas al README`**, se añadió la descripción *"Se añade la sección de metas al archivo README.md"* y se pulsó **Create pull request**.
3. Tras verificar que las ramas podían fusionarse automáticamente, se confirmó la unión mediante **Merge pull request** → **Confirm merge**, generando el commit de fusión `6e78938`.

### Paso 8. Sincronización local y limpieza de rama fusionada

De vuelta en la terminal local, se cambió a `master`, se descargaron los cambios fusionados desde GitHub y se eliminó la rama local ya integrada:

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Resultado obtenido:**
La rama `master` incorporó el commit `d8e6249` y el commit de fusión `6e78938` (*Merge pull request #1 from saulcorreatovias6-coder/agrega-seccion-metas*), y la rama local `agrega-seccion-metas` fue eliminada.

### Paso 9. Práctica de reversión de errores (`restore` y `revert`)

#### Opción A: Descartar cambios no confirmados en el directorio de trabajo

Se introdujo una línea errónea en `pendientes.md` y se descartó antes de hacer commit utilizando `git restore`:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
git restore pendientes.md
git status
```

**Resultado obtenido:**

```text
En la rama master
Tu rama está actualizada con 'origin/master'.

nada para hacer commit, el árbol de trabajo está limpio
```

#### Opción B: Revertir un commit confirmado sin alterar el historial

Se registró intencionalmente un commit con texto equivocado (`984696b`) y posteriormente se revirtió mediante `git revert --no-edit HEAD`, generando el commit inverso `8580faa` que conserva la trazabilidad completa del historial:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert --no-edit HEAD
git log --oneline
cat pendientes.md
git push
```

**Historial completo obtenido (`git log --oneline`):**

```text
8580faa (HEAD -> master) Revert "Agrega texto por error"
984696b Agrega texto por error
6e78938 (origin/master) Merge pull request #1 from saulcorreatovias6-coder/agrega-seccion-metas
d8e6249 (origin/agrega-seccion-metas) Agrega sección de metas al README
cfa11b8 Agrega .gitignore
e429f52 Agrega README
da4c5d0 Agrega dos tareas a la lista
d3c9da9 Crea lista de pendientes
```

**Contenido final verificado en `pendientes.md` y subida remota:**

```text
# Mi lista de pendientes
- Aprender Git
- Crear mi cuenta de GitHub
```

```text
To https://github.com/saulcorreatovias6-coder/practica-git.git
   6e78938..8580faa  master -> master
```

## Conclusión

Se aplicó con éxito el flujo de trabajo colaborativo con ramas y Pull Requests en GitHub, comprobando cómo aislar nuevas funcionalidades sin comprometer la rama principal `master` y cómo corregir errores tanto antes del commit (`git restore`) como después de haber confirmado cambios en el historial (`git revert`).