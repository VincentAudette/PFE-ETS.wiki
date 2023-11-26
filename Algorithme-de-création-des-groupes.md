### Raison d'être de cet algorithme
Les étudiants qui sont inscrits au projet de fin d'étude (PFE) doivent répondre à un sondage sur la plateforme Moodle afin de choisir 4 projets en ordre de préférence parmi plusieurs projets. Une fois l'échéance du sondage atteint, un coordonnateur extrait les résultats des étudiants au sondage dans un tableur Excel. Il doit ensuite manuellement faire des groupes selon les choix des étudiants. 

Il est difficile de faire cette sélection manuellement puisque plusieurs **contraintes** doivent être respectées : 
- Il doit y avoir entre 3 et 4 étudiants par équipe, 5 si équipe déjà conçue.
- 4 ou 5 choix sont fait par étudiant. On doit essayer que tout le monde soit le plus satisfait possible.
- Les étudiants qui souhaitent être en équipe ensemble doivent choisir tous les mêmes projets.
- On doit favorise un plus grand nombre d'équipe afin d'essayer de faire le plus de projets possibles.
- Il y a des projets multidépartements où des gens qui ont une branche spécifique.
- Tous les étudiants doivent avoir une équipe
- Il n'y a pas de système selon premier arrivé, premier servi.

### Intrants
L'algorithme prend un fichier contenant un tableur Excel en entrée. Le fichier en question doit respecter une structure avec des noms de colonnes précises. Si le fichier initial ne correspond pas à ces critères, il est nécessaire de le modifier afin de respecter le format demandé. 

| Courriel                 | Choix1 | Choix2 | Choix3 |
| ------------------------ | ------ | ------ | ------ |
| prenom.nom@ens.etsmtl.ca | PFE001 | PFE002 | PFE003 |

*Si une équipe est prédéterminé, les 4 choix de tous les membres de l'équipe doivent être identiques. 

### Extrants

  
### Interface UI 

### Explication déroulement du sondage  

### Pseudo-Code  

### Explications  

### Tentatives  
