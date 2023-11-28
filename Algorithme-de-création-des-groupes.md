### Raisons d'être de l'algorithme
Les étudiants qui sont inscrits au projet de fin d'études (PFE) doivent répondre à un sondage sur la plateforme Moodle afin de choisir 4 projets en ordre de préférence parmi plusieurs projets. Une fois l'échéance du sondage atteint, un coordonnateur extrait les résultats des étudiants au sondage dans un tableur Excel. Il doit ensuite manuellement faire des groupes selon les choix des étudiants. 

Il est difficile de faire cette sélection manuellement puisque plusieurs **contraintes** doivent être prises en compte : 
* Il doit y avoir entre 3 et 4 étudiants par équipe, 5 si équipe déjà conçue.
* 4 ou 5 choix sont faits par étudiant. On doit essayer que tout le monde soit le plus satisfait possible.
* Les étudiants qui souhaitent être en équipe ensemble doivent choisir tous les mêmes projets.
* On doit essayer de favoriser le plus grand nombre d'équipes possible afin de compléter le plus de projets possible.
* Il y a des projets multidépartements où des gens ont une branche spécifique.
* Tous les étudiants doivent avoir une équipe
* Il n'y a pas de système selon le premier arrivé, premier servi.

### Intrant
L'algorithme prend un fichier contenant un tableur Excel en entrée. Le fichier en question doit respecter une structure avec des noms de colonnes précises. Si le fichier initial ne correspond pas à ces critères, il est nécessaire de le modifier afin de respecter le format demandé. 

| Courriel                 | Choix1 | Choix2 | Choix3 |
| ------------------------ | ------ | ------ | ------ |
| prenom.nom@ens.etsmtl.ca | PFE001 | PFE002 | PFE003 |

*Si une équipe est prédéterminé, les 4 choix de tous les membres de l'équipe doivent être identiques. 

### Extrant
```json
{
    "equipesFormees": {
        "totalEtudiants": 39,
        "satisfactionGlobale": 3640,
        "projets": [
            {
                "projet": "PFE-H 19-001 Conception d’un drone pour effectuer des relevés de couverture cellulaire",
                "etudiants": [
                    {
                        "courriel": "Tawfik Ihamouchene",
                        "satisfaction": 90
                    },
                    {
                        "courriel": "Schneider Douyon",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Marco Mudenge",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Crystel Grégoire",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Brian Moreno-Tates",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Minh Duong",
                        "satisfaction": 100
                    }
                ],
                "satisfaction": 590
            },
        }
    }
}
```
  
### Interface UI 
Interface actuelle qui permet de déposer le fichier Excel.
![image](https://github.com/VincentAudette/PFE-ETS/assets/44421022/841eb9de-6515-434f-9276-044705866cd1)

### Explication déroulement du sondage  

### Pseudo-Code  

### Explications  

### Tentatives  
