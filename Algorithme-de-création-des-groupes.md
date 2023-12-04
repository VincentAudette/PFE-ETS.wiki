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

| Courriel                 | Choix1 | Choix2 | Choix3 | Choix4 | Choix5 |
| ------------------------ | ------ | ------ | ------ | ------ | ------ |
| prenom.nom@ens.etsmtl.ca | PFE001 | PFE002 | PFE003 | PFE004 | PFE005 |

*Si une équipe est prédéterminé, les choix de tous les membres de l'équipe doivent être identiques.

| Courriel                  | Choix1 | Choix2 | Choix3 | Choix4 | Choix5 |
| ------------------------- | ------ | ------ | ------ | ------ | ------ |
| prenom.nom1@ens.etsmtl.ca | PFE001 | PFE001 | PFE001 | PFE001 | PFE001 |
| prenom.nom2@ens.etsmtl.ca | PFE001 | PFE001 | PFE001 | PFE001 | PFE001 |
| prenom.nom3@ens.etsmtl.ca | PFE001 | PFE001 | PFE001 | PFE001 | PFE001 |
| prenom.nom4@ens.etsmtl.ca | PFE001 | PFE001 | PFE001 | PFE001 | PFE001 |

### Extrant
L'algorithme retourne un JSON avec contenant la liste des équipes formées avec le niveau de satisfaction des étudiants.

Voici un exemple :
```json
{
    "equipesFormees": {
        "totalEtudiants": 4,
        "satisfactionGlobale": 390,
        "projets": [
            {
                "projet": "PFE001 - Projet de conception",
                "etudiants": [
                    {
                        "courriel": "Étudiant 1",
                        "satisfaction": 90
                    },
                    {
                        "courriel": "Étudiant 2",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Étudiant 3",
                        "satisfaction": 100
                    },
                    {
                        "courriel": "Étudiant 4",
                        "satisfaction": 100
                    }
                ],
                "satisfaction": 390
            }
        ]
    }
}
```

Le niveau de satisfaction d'un étudiant correspond à son projet attribué par rapport à ses choix de projets:
* 1er choix: 100
* 2e choix: 90
* 3e choix: 80
* 4e choix: 70
* 5e choix: 60
* Aucun choix: 0

### Interface UI 
Interface actuelle qui permet de déposer le fichier Excel.
![image](https://github.com/VincentAudette/PFE-ETS/assets/44421022/841eb9de-6515-434f-9276-044705866cd1)

### Explications générales de l'algorithme
L'algorithme se résume en 4 étapes:
1. Extraire les données du fichier excel fourni en entrée
2. Filtrer les équipes déjà formées
3. Créer les équipes avec les étudiants qui n'ont pas d'équipe
4. Afficher les équipes formées avec leur score de satisfaction  

### Pseudo-Code


### Explications  

### Tentatives
#### AI
Une première tentative d'algorithme en utilisant l'AI (chatGPT) a été faite, mais a vite été abandonnée. La première raison étant une question d'argent : il était impossible de tester sans payer et il n'y avait pas de budget disponible. La deuxième raison est que nous n'étions pas convaincu que le choix des groupes par l'AI serait fiable étant donné la façon dont chatGPT peut répondre avec confiance tout en ayant complètement tord.

#### Algorithme de création de groupe en testant tout les cas possibles
Une deuxième tentative d'algorithme était de générer tous les cas possibles d'équipes et de sélectionner le meilleur cas. En théorie, il s'agit du meilleur algorithme. En pratique, on se rend compte que c'est extrêmement compliqué. D'abord, la taille des équipes peut varier, ce qui veut dire qu'on a déjà beaucoup plus de cas possibles. Ensuite, il y a plus de places disponibles que d'étudiants en tenant compte de tous les projets disponibles. Ajoutons à cela des contraintes de PFE disponibles seulement pour les étudiants dans une certaine branche ou encore les projets multi-départements. Non seulement il s'agit d'un algorithme extrêmement compliqué à faire, il est difficile de savoir s'il pourrait générer tous les cas possibles dans un temps raisonnable. De plus, il serait très difficile à tester et à maintenir en cas de modification.

#### Algorithme de création de groupe en générant le plus de scénarios possible et en sélectionnant le meilleur
Une troisième tentative d'algorithme a été de générer le plus de scénarios possibles en plaçant aléatoirement les étudiants dans les projets disponibles. Après avoir répété cet exercice un très grand nombre de fois, on choisi le meilleur scénario en se servant d'un système de pointage. Plus un étudiant a un choix qu'il voulait, plus le pointage est élevé. Cependant, cet façon de faire demande beaucoup de ressources et donne des résultats pas toujours optimaux dépendant du nombre de générations de scénario. Il fallait attendre trop longtemps pour avoir un résultat acceptable.

#### Algorithme de création de groupe en générant le plus de scénarios possible et en sélectionnant le meilleur, version améliorée
La dernière tentative (et la bonne) a été de reprendre la troisième tentative mais d'y faire des optimisations en réduisant un peu le côté aléatoire en essayant de favoriser les projets globalement appréciés des étudiants et en favorisant leurs choix de projet. Comme il s'agit de l'algorithme actuel, je vous invite à relire les sections ci-dessus si vous voulez en apprendre davantage.