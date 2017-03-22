# Pasos:
1. Hacer un fork del [proyecto](https://github.com/UNIZAR-30249-2017-CampusManager/CampusManagerWebapp).
2. Hacer un clone del fork creado.
3. Configurar el upstream al de la organización: `git remote add upstream https://github.com/UNIZAR-30249-2017-CampusManager/CampusManagerWebapp.git`.
4. Para mantenerse al día de cualquier cambio en el repositorio principal de la organización:
    1. `git fetch` para obtener los últimos cambios.
    1. `git merge` de las ramas locales con las del `upstream` para juntar los cambios de ambas ramas.
4. Tras realizar algún cambio y tras haber hecho `push` al repositorio del fork, solicitar un `pull request` al repositorio del [proyecto](https://github.com/UNIZAR-30249-2017-CampusManager/CampusManagerWebapp).