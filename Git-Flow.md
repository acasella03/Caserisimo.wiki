## Git Flow

Git Flow es un modelo de flujo de trabajo para el control de versiones en proyectos de desarrollo de software. Está diseñado para facilitar la colaboración y la administración de ramas en un repositorio Git. A continuación, se presentan los principales componentes de Git Flow:

- **Branches principales:**
  - `master`: La rama `master` contiene la versión estable y desplegable del proyecto. Se considera la rama principal del repositorio.
  - `develop`: La rama `develop` es la rama base para la integración continua. Se utiliza para la consolidación de características y correcciones de errores antes de ser fusionadas en la rama `master`.

- **Tipos de ramas:**
  - `feature`: Las ramas de características (`feature`) se utilizan para desarrollar nuevas funcionalidades o mejoras. Se crean a partir de la rama `develop` y se fusionan nuevamente en la misma una vez completadas.
  - `release`: Las ramas de lanzamiento (`release`) se utilizan para preparar una versión estable del software para su despliegue. Se crean a partir de la rama `develop` y se fusionan en `develop` y `master` una vez finalizadas.
  - `hotfix`: Las ramas de hotfix (`hotfix`) se utilizan para solucionar rápidamente problemas críticos en producción. Se crean a partir de la rama `master` y se fusionan en `develop` y `master` una vez completadas.
  - `support`: Las ramas de soporte (`support`) se utilizan para proporcionar correcciones de errores o mejoras en versiones anteriores del software. Se crean a partir de una rama de lanzamiento específica y se fusionan en `develop` y `master`.

Git Flow proporciona una estructura clara para el desarrollo colaborativo y la administración de ramas en proyectos Git. Ayuda a mantener una versión estable del software en producción mientras se continúa desarrollando nuevas características y solucionando problemas.

![git-model@2x](https://github.com/acasella03/Caserisimo/assets/43641397/accad8c6-bc2a-4a73-a1ec-51c1de2c0303)
