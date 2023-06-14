
Al trabajar en este proyecto, utilizamos una convención de nombres para las ramas, los commits y las Pull Requests (PRs) con el objetivo de mantener una mejor organización y trazabilidad. A continuación, se detalla la convención:

Ramas
Las ramas deben seguir el siguiente formato:

bash
Copy code
feat/issue-<número_del_issue>
Por ejemplo, si estás trabajando en el issue número 3, el nombre de tu rama sería feat/issue-3.

Commits
En los commits, es necesario incluir una referencia al issue correspondiente en el mensaje utilizando el siguiente formato:

php
Copy code
feat(#<número_del_issue>): <descripción_del_commit>
Por ejemplo, si estás realizando cambios relacionados con el issue número 3, el mensaje del commit sería feat(#3): <descripción_del_commit>.

Pull Requests (PRs)
Para las Pull Requests (PRs), te pedimos que sigas la siguiente convención para el nombre:

php
Copy code
PR: <descripción_de_la_PR> (#<número_del_issue>)
Por ejemplo, si estás enviando una PR para abordar el issue número 3, el nombre de la PR sería PR: <descripción_de_la_PR> (#3).

Esta convención de nombres nos ayuda a mantener una conexión adecuada entre los issues, las ramas, los commits y las Pull Requests, lo que facilita el seguimiento del progreso y la comprensión del contexto de los cambios realizados.

Por favor, asegúrate de aplicar esta convención de manera consistente a lo largo del proyecto para mantener un proceso de desarrollo claro y organizado.