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

### Interface (UI) 
Interface actuelle qui permet de déposer le fichier Excel.
![image](https://github.com/VincentAudette/PFE-ETS/assets/44421022/841eb9de-6515-434f-9276-044705866cd1)

### Explications générales de l'algorithme
L'algorithme se résume en 4 étapes:
1. Extraire les données du fichier excel fourni en entrée
2. Filtrer les équipes déjà formées
3. Créer les équipes avec les étudiants qui n'ont pas d'équipe
4. Afficher les équipes formées avec leur score de satisfaction  

### Pseudo-Code
Voici le pseudo-code de la fonction principale de l'algorithme:

```typescript
fonction Handler(req: Request, res: Response):
    Essayer
        // Traitement du formulaire
        formulaire = new Formidable()
        donnéesFormulaire = formulaire.parseSync(req)

        // Lire les étudiants depuis le fichier
        listeEtudiants = readStudents(donnéesFormulaire.files.file[0].filepath)

        // Extraire les projets uniques
        listeProjets = extractUniqueProjects(listeEtudiants)

        // Filtrer les étudiants déjà en équipe
        filtrerEtudiantDejaEnEquipe(listeEtudiants, listeProjets)

        // Trouver le meilleur scénario de répartition des étudiants dans les équipes. En d'autres mots, on complète l'assignation des 
        // étudiants qui n'avaient pas d'équipe au préalable
        listeFinaleProjets = trouverMeilleurScenario(listeEtudiants, listeProjets, 100000)

        // Calculer le total des étudiants dans les projets finaux
        totalEtudiants = réduire(listeFinaleProjets, (total, projet) => total + longueur(projet.etudiants), 0)

        // Formater la réponse
        reponseFormatee = {
            totalEtudiants: totalEtudiants,
            satisfactionGlobale: calculerSatisfactionScenario(listeFinaleProjets),
            projets: mapper(listeFinaleProjets, (projet) => {
                etudiantsAvecSatisfaction = mapper(projet.etudiants, (etudiant) => {
                    return { courriel: etudiant.courriel, satisfaction: etudiant.satisfaction }
                })

                retourner {
                    projet: projet.nom,
                    etudiants: etudiantsAvecSatisfaction,
                    satisfaction: projet.satisfaction
                }
            })
        }

        // Renvoyer la réponse formatée
        res.status(200).json(reponseFormatee)

    Attraper (erreur)
        // Gérer les erreurs et renvoyer une réponse appropriée
        res.status(500).json({ erreur: "Une erreur s'est produite lors du traitement de la requête." })
```

Voici le pseudo-code de la fonction trouverMeilleurScenario. Il s'agit de la fonction la plus importante de l'algorithme.

```typescript
fonction trouverMeilleurScenario(etudiants: Etudiant[], projets: Projet[], iterationMax: nombre): Projet[]
    // Initialisation des variables
    iteration = 0
    meilleurScenario = []
    meilleurScenarioSatisfaction = 0
    copieProjets = []
    copieEtudiants = []
    etudiantsEquipeIncomplete = []
    projetsEquipeIncomplete = []

    // On fait plusieurs itérations pour trouver le meilleur scénario
    tant que (iteration < iterationMax)
        copieProjets = copierProjets(projets)
        copieEtudiants = copierEtudiants(etudiants)
        copieEtudiants = randomizeArrayOrder(copieEtudiants)    // On mélange l'ordre des étudiants dans la liste à chaque itération
        scenario = []
        
        // On tente de placer l'étudiant dans le projet qui le satisfait le plus
        pour chaque etudiant dans copieEtudiants
            pour chaque choix dans etudiant.choix
                projet = trouverProjetParNom(copieProjets, choix)
                si (projet && !estEquipeComplete(projet))
                    projet.etudiants.ajouter(etudiant)
                    si (estEquipeComplete(projet))
                        scenario.ajouter(projet)
                        copieProjets.retirer(projet)
                    continuer boucleEtudiant

            // Si aucun choix de l'étudiant est disponible, on le place aléatoirement dans un projet
            index = 0
            si (copieProjets.longueur > 1)
                index = randomInt(0, copieProjets.longueur - 1)
            projet = copieProjets[index]
            si (projet)
                projet.etudiants.ajouter(etudiant)
                // On retire le projet des projets disponibles si l'équipe est complète et on ajoute le projet au scénario en cours
                si (estEquipeComplete(projet))
                    scenario.ajouter(projet)
                    copieProjets.retirer(index)

        pour chaque projet restant dans copieProjets
            scenario.ajouter(projet)
        
        // On vérifie que le scénario est valide. Un scénario est valide si tous les projets ont un nombre d'étudiants suffisant ou 
        // s'ils en ont aucun (ces projets ne seront tout simplement pas retenus). Si un scénario n'est pas valide, on doit le rendre 
        // valide pour pouvoir l'évaluer.
        tant que (non estScenarioValide(scenario))
            etudiantsEquipeIncomplete = []
            projetsEquipeIncomplete = []

            // On retire tous les étudiants dans les équipes incomplètes et on retient les projets dont les équipes sont incomplètes. Le
            // but ici est de retirer un projet de la liste et de réassigner les étudiants à une équipe. On répète ceci jusqu'à ce qu'on
            // ait un scénario valide
            pour chaque projet dans scenario
                si (non estEquipeComplete(projet))
                    projetsEquipeIncomplete.ajouter(projet)

            pour chaque projet dans projetsEquipeIncomplete
                pour chaque etudiant dans [...projet.etudiants]
                    etudiantsEquipeIncomplete.ajouter(etudiant)
                    projet.etudiants.retirer(etudiant)
                scenario.retirer(projet)

            // On change l'ordre d'assignation de façon aléatoire encore une fois.
            etudiantsEquipeIncomplete = randomizeArrayOrder(etudiantsEquipeIncomplete)

            // Pour les prochaines lignes, on cherche à retirer un projet de la liste. On le fait 
            // de façon semi-aléatoire, c'est à dire qu'on va retirer un projet de façon aléatoire, mais on va donner plus de chance à 
            // un projet moins apprécié des étudiants d'être retiré de la liste.
            projetsApprecies = calculerScoreAppreciationProjets(etudiantsEquipeIncomplete, projetsEquipeIncomplete)
            poids = projetsApprecies.map((_, index) => index + 1)
            poidsTotal = poids.reduire((acc, poids) => acc + poids, 0)
            valeurAleatoire = Math.random() * poidsTotal
            poidsCumulatif = 0
            indexChoisi = 0

            pour chaque [index, poids] dans poids.entrées
                poidsCumulatif += poids

                si (valeurAleatoire <= poidsCumulatif)
                    indexChoisi = index
                    interrompre

            projetsApprecies.retirer(indexChoisi)

            // On assigne les étudiants dans les équipes
            pour chaque etudiant dans etudiantsEquipeIncomplete
                pour chaque choix dans etudiant.choix
                    projet = projetsApprecies.trouver((p) => p.nom === choix)
                    si (projet && !estEquipeComplete(projet))
                        projet.etudiants.ajouter(etudiant)
                        si (estEquipeComplete(projet))
                            scenario.ajouter(projet)
                            projetsApprecies.retirer(projetsApprecies.trouver((p) => p === projet))
                        continuer boucleEtudiant2

                index = 0
                si (projetsApprecies.longueur > 1)
                    index = randomInt(0, projetsApprecies.longueur - 1)
                projet = projetsApprecies[index]
                si (projet)
                    projet.etudiants.ajouter(etudiant)
                    si (estEquipeComplete(projet))
                        scenario.ajouter(projet)
                        projetsApprecies.retirer(index)

            pour chaque projet dans projetsApprecies
                scenario.ajouter(projet)

        // On calcule la satisfaction des étudiants. On retient le scénario qui a la plus grande satisfaction générale.
        satisfaction = calculerSatisfactionScenario(scenario)
        si (satisfaction > meilleurScenarioSatisfaction)
            meilleurScenario = copierProfondement(scenario)
            meilleurScenarioSatisfaction = satisfaction

        iteration++

    // Lorsqu'on a complété toutes les itérations, on retourne le scénario le plus apprécié.
    retourner meilleurScenario
```

### Explications additionnelles
Vous remarquerez que certains cas ne sont pas gérés, comme les projets multi-départements et les projets qui incluent des étudiants aux cycles supérieurs. La raison est que le reste du site pfeets n'est pas complété et il est difficile de dire à ce stade comment ces cas seront gérés avant et après l'algorithme. Après avoir discuté avec un professeur, nous avons conclu que pour le moment, les cas spéciaux seront gérés avant l'utilisation de l'algorithme. Il suffira de retirer les étudiants du fichier excel donné à l'algorithme et l'algorithme s'occupera d'assigner le reste des étudiants à leur équipe respective.

### Tentatives
#### AI
Une première tentative d'algorithme en utilisant l'AI (chatGPT) a été faite, mais a vite été abandonnée. La première raison étant une question d'argent : il était impossible de tester sans payer et il n'y avait pas de budget disponible. La deuxième raison est que nous n'étions pas convaincu que le choix des groupes par l'AI serait fiable étant donné la façon dont chatGPT peut répondre avec confiance tout en ayant complètement tord.

#### Algorithme de création de groupe en testant tout les cas possibles
Une deuxième tentative d'algorithme était de générer tous les cas possibles d'équipes et de sélectionner le meilleur cas. En théorie, il s'agit du meilleur algorithme. En pratique, on se rend compte que c'est extrêmement compliqué. D'abord, la taille des équipes peut varier, ce qui veut dire qu'on a déjà beaucoup plus de cas possibles. Ensuite, il y a plus de places disponibles que d'étudiants en tenant compte de tous les projets disponibles. Ajoutons à cela des contraintes de PFE disponibles seulement pour les étudiants dans une certaine branche ou encore les projets multi-départements. Non seulement il s'agit d'un algorithme extrêmement compliqué à faire, il est difficile de savoir s'il pourrait générer tous les cas possibles dans un temps raisonnable. De plus, il serait très difficile à tester et à maintenir en cas de modification.

#### Algorithme de création de groupe en générant le plus de scénarios possible et en sélectionnant le meilleur
Une troisième tentative d'algorithme a été de générer le plus de scénarios possibles en plaçant aléatoirement les étudiants dans les projets disponibles. Après avoir répété cet exercice un très grand nombre de fois, on choisi le meilleur scénario en se servant d'un système de pointage. Plus un étudiant a un choix qu'il voulait, plus le pointage est élevé. Cependant, cet façon de faire demande beaucoup de ressources et donne des résultats pas toujours optimaux dépendant du nombre de générations de scénario. Il fallait attendre trop longtemps pour avoir un résultat acceptable.

#### Algorithme de création de groupe en générant le plus de scénarios possible et en sélectionnant le meilleur, version améliorée
La dernière tentative (et la bonne) a été de reprendre la troisième tentative mais d'y faire des optimisations en réduisant un peu le côté aléatoire en essayant de favoriser les projets globalement appréciés des étudiants et en favorisant leurs choix de projet. Comme il s'agit de l'algorithme actuel, je vous invite à relire les sections ci-dessus si vous voulez en apprendre davantage.