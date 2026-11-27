# Bitácora del laboratorio de rescate

## Reto 1: Ver el historial
- **Comandos que usé:** `git log`, `git log --oneline`, `git log --oneline --graph --all`
- **¿Qué muestra cada comando?**
  - `git log`: Muestra todo el historial detallado de los commits, incluyendo el código largo de identificación, el autor, la fecha y el mensaje completo.
  - `git log --oneline`: Resume la información mostrando cada commit en una sola línea con su código corto y el mensaje.
  - `git log --oneline --graph --all`: Muestra el historial resumido dibujando un árbol gráfico con las ramas y movimientos de todo el repositorio.
- **¿Qué es el código que aparece al inicio de cada commit?** Es el hash SHA-1, un identificador único que Git genera para cada commit para distinguirlo de los demás y asegurar que esa versión del proyecto no ha sido alterada.

## Reto 2: Ver qué cambió antes de guardar
- **Comandos que usé:** `git diff`, `git add notas.txt`, `git diff --staged`
- **¿Por qué el segundo `git diff` no mostró nada?** Porque `git diff` sin opciones compara lo que está modificado en mi carpeta de trabajo contra lo que ya pasé al área de preparación (staging). Como acababa de ejecutar `git add`, ambos tenían exactamente lo mismo y no había diferencias que mostrar.
- **¿Qué muestra `--staged`?** Muestra las diferencias entre los archivos que ya agregué al área de preparación y el último commit que está guardado.

## Reto 3: "Borré un archivo por error"
- **Comando que usé:** `git restore notas.txt`
- **¿Qué hace `git restore`?** Deshace los cambios no confirmados en mi carpeta de trabajo y restaura el archivo al estado exacto en el que estaba en el último commit.
- **¿Funcionaría si nunca hubieras hecho commit de ese archivo?** No, porque si el archivo nunca se guardó en un commit previo, Git aún no lo tiene rastreado en su historial y no tendría una versión anterior de dónde recuperarlo.

## Reto 4: "Agregué un archivo que no debía subir"
- **Comando que usé:** `git restore --staged secreto.env`
- **¿Qué diferencia hay entre `git restore` y `git restore --staged`?** `git restore` revierte el archivo directamente en mi carpeta (si lo borré o edité, lo devuelve a su estado anterior). En cambio, `git restore --staged` solo saca el archivo del área de preparación para que no se suba en el commit, pero deja el archivo intacto en mi computador.

## Reto 5: "Escribí mal el mensaje del commit"
- **Comando que usé:** `git commit --amend -m "docs: agrega línea 4 a notas"`
- **¿Qué hace?** Reemplaza el último commit local por uno nuevo con el mensaje corregido sin crear un historial sucio. Solo se debe usar antes de hacer `git push` para no modificar commits que ya están en GitHub.

## Reto 6: "Subí un commit que dañó el proyecto"
- **Comando que usé:** `git revert HEAD`
- **¿`git revert` borró el commit equivocado o creó uno nuevo?** No borró el commit malo; creó un commit nuevo encima (`Revert "fix: limpia notas"`) que aplica los cambios inversos para volver a dejar el archivo como estaba antes.
- **¿Por qué es la opción segura cuando ya se hizo push?** Porque mantiene intacto el historial público que ya está en GitHub sin reescribirlo, evitando conflictos cuando otros compañeros descarguen los cambios.

## Reto 7: "Hice un commit antes de tiempo"
- **Comando que usé:** `git reset --soft HEAD~1`
- **¿Qué diferencia hay entre `git reset --soft` y `git revert`?** `git reset --soft` retrocede un commit eliminándolo del historial local, pero deja los archivos y cambios intactos en el área de preparación. En cambio, `git revert` conserva el commit anterior y crea otro nuevo para anularlo.
- **¿Cuándo se usa cada uno?** Uso `git reset --soft` cuando el commit equivocado sigue solo en mi computador (sin `push`). Uso `git revert` cuando el commit ya se subió al repositorio remoto.

## Reto 8: "Tengo trabajo a medias y debo cambiar de tarea"
- **Comandos que usé:** `git stash`, `git stash pop`
- **¿Para qué sirve `git stash`?** Guarda de forma temporal los cambios que llevo a medias sin obligarme a hacer un commit incompleto, dejando el espacio de trabajo limpio para poder cambiarme de rama.
- **¿Qué hace `git stash pop`?** Recupera los últimos cambios que guardé en el stash, los vuelve a aplicar sobre mi archivo en la rama actual y los elimina de esa lista temporal.

## Cierre: Historial final
```text
[PEGA AQUÍ LO QUE TE SALGA EN CONSOLA AL EJECUTAR: git log --oneline --graph]
```