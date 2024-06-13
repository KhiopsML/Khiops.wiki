### Description
Retour de béta-test, en vrac, pour discussion

Ce qui est acté est supprimé du wiki et transformé en issues
- Add file menu in "Manage dictionaries" dialog box [#305](https://github.com/KhiopsML/khiops/issues/305)
- Remove unnecessary error messages for basic train actions [#291](https://github.com/KhiopsML/khiops/issues/291)


#### En mode "Fast path", voir le Dictionary" en évidence est génant (premier menu, premiers champs de la fenêtre "Train database")
  - il s'agit d'un conflit d'ergonomie
    - mode fast path: on voudrait "invisibiliser" les dictionnaires
    - mode standard: le dictionnaire (notamment en multi-table) est un choix préalable, qui conditionne la structure de la liste des "data table files"
  - compromis actuel acceptable?
    - mode standard
      - mode privilégié, car il représente l'essentiel des usages au quotidien
    - mode fast path
      - permet de faire des démos/formations en quelques clics
      - utile également même en mode expert, pour la découverte de nouvelles données
      - mais nécessite une micro-formation
        -  cf. info-bulle sur le champ "Analysis dictionary" du panneau "Train database"
        - cf. menu "Help/Quick start"
  - => OK, sauf si retour supplémentaire