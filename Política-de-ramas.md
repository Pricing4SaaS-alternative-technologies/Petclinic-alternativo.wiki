En el proyecto se ha establecido la siguiente politica de ramas:
  - Rama `main`: Rama principal, a esta rama solo se subiran cambios desde `develop` ya probados y funcionales, será a partir de esta rama desde la que se realizarán el resto de ramas.
    
  - Rama `develop`: Rama de integración de caracteristicas y resolución de bugs, aqui se realizarán las correcciones o posibles bugs encontrados tras cerrar el ciclo de vida de las ramas `feature`.
    
  - Ramas `feature` o `caracteristica` (pendiente de decisión): Estas ramas serán creadas para cada issue de tipo caracteristica (aquellas que comienzan con feat:...) desde `main`. En ellas se realizará el desarrollo. Tras finalizar con la caracteristica, se realizará una pull request hacia `develop`, y en caso de que no se encuentren problemas o bugs durnte el proceso de revisión, se implementarán los cambios a esta y se procederá con el borrado de la rama caracteristica pertinente.