# Simulation d'entrepôt à robots autonomes

**https://amazon.mrcx.fr**

Simulation interactive à grande échelle d'un entrepôt logistique automatisé : des milliers de robots mobiles circulent au sol, soulèvent des étagères mobiles, les transportent jusqu'à des postes de préparation de commandes, puis les rangent — sans jamais se percuter, sans jamais rester bloqués indéfiniment, et en s'adaptant en temps réel à la charge.

Ce document décrit la logique et les algorithmes qui rendent ça possible, pas l'implémentation.

---

## Le problème de fond

Faire circuler quelques centaines d'agents mobiles sur une grille est trivial. En faire circuler plusieurs milliers, simultanément, à un rythme d'affichage fluide, sans qu'aucun ne reste jamais bloqué, et avec un comportement de placement/priorisation qui ressemble à un vrai système logistique — c'est un problème d'ingénierie à part entière, où chaque raccourci naïf casse quelque chose d'autre. La majorité de ce document décrit des bugs réels rencontrés, pas des cas hypothétiques : chaque mécanisme ci-dessous existe parce qu'une version plus simple a été essayée d'abord et s'est cassée en conditions réelles.

## Recherche de chemin

Chaque robot calcule son trajet une seule fois, au moment où une mission lui est assignée — jamais recalculé image par image, ce qui serait bien trop coûteux à grande échelle. La recherche utilise un algorithme A* classique (heuristique de distance de grille), mais avec deux optimisations nécessaires pour tenir la cadence :

- **Tas binaire réutilisable** pour la file de priorité, plutôt qu'une structure réallouée à chaque recherche.
- **Marquage par génération** : au lieu de réinitialiser les tableaux de coût/parcours sur toute la grille avant chaque recherche (des centaines de milliers de cases), chaque case porte un numéro de "génération" comparé à un compteur global incrémenté à chaque appel. Une case dont le numéro ne correspond pas à la recherche en cours est traitée comme jamais visitée — la réinitialisation devient instantanée au lieu de proportionnelle à la taille de la grille.

## Anti-collision : trois strates, découvertes dans cet ordre

La première règle est simple, façon signalisation ferroviaire : un agent avance vers la case suivante si elle est libre, sinon il attend. Ça marche pour la grande majorité des cas — et ça échoue de trois façons différentes, chacune découverte en observant le système tourner à charge réelle, pas en les anticipant sur le papier.

**1. Le face-à-face.** Deux agents qui se croisent dans un couloir large d'une seule case veulent chacun la case exacte occupée par l'autre. Avec la seule règle « j'avance si libre », aucun des deux ne libère jamais sa case : blocage permanent, qui gèle aussi tout le trafic derrière eux. Détecté et mesuré en conditions réelles (des centaines de paires bloquées en quelques dizaines de secondes sous charge). Résolu en détectant précisément ce cas symétrique et en faisant avancer les deux agents en même temps, comme deux trains qui se croisent sur une double voie ponctuelle.

**2. L'obstacle immobile.** Un agent sans mission active peut se retrouver arrêté n'importe où sur la grille, y compris en travers d'un couloir de passage. Il n'a aucune raison de bouger de lui-même : la seule règle "j'attends" laisse n'importe quel agent derrière lui bloqué indéfiniment. C'est, de loin, la cause la plus fréquente de blocage mesurée (environ huit fois plus fréquente que la suivante). La solution qui semble évidente — recalculer un chemin pour l'agent bloqué en excluant la case gênante — s'est révélée être une erreur de conception : ça ne fait jamais disparaître l'obstacle, donc le même agent immobile coûte un recalcul de chemin complet à *chaque* agent qui voudrait passer par sa case, indéfiniment. Sous charge réaliste, ça a fait exploser le budget de calcul par cycle de simulation d'un facteur supérieur à 10. La vraie solution : pousser directement l'agent immobile vers une case libre adjacente — un coût constant, qui règle le problème à la source une bonne fois pour toutes, plutôt que de faire contourner sans cesse sa position par tout le monde.

**3. Le cycle à trois agents ou plus.** A attend B, B attend C, C attend A — aucun échange à deux ne s'applique, et aucun des trois n'est un obstacle immobile isolé. Plus rare, mais réel. Détecté en remontant la chaîne de blocage d'un agent à l'autre : si elle se termine sur un agent réellement figé ou revient sur elle-même (cycle), un recalcul de chemin est déclenché — mais seulement dans ce cas précis, jamais pour une simple file derrière un agent qui va avancer normalement au cycle suivant, sous peine de retomber dans l'erreur du point 2. Le nombre de recalculs autorisés par cycle de simulation est plafonné, pour qu'un pic de trafic dense ne puisse jamais, à lui seul, dépasser le budget de temps alloué.

Validé par instrumentation directe (détection automatique de paires et de chaînes mutuellement bloquées, rejouée sur des milliers de cycles à forte densité) : zéro blocage persistant dans les trois cas, contre plusieurs centaines sans ces trois correctifs.

## Placement et priorisation

Chaque étagère se voit attribuer un poids de probabilité de commande, calculé à partir de sa distance aux postes de préparation avec un facteur aléatoire — pondéré mais pas trié parfaitement, pour rester réaliste. Deux stratégies sont comparables en direct : un placement optimisé par fréquence (les articles populaires près des postes) contre un placement délibérément chaotique, où la position d'un article n'a plus aucun rapport avec sa popularité. C'est ce second mode qui est le plus fidèle à un vrai système entièrement robotisé : quand ce sont des agents mobiles qui parcourent la distance et non des humains, la distance elle-même cesse d'être un facteur de coût dominant, et le rangement chaotique devient rationnel — un choix contre-intuitif au premier abord mais qui a du sens une fois qu'on retire l'humain de l'équation.

Le tirage pondéré (quel article une commande cible) doit se faire en temps constant, indépendamment du nombre d'articles — pas en parcourant une distribution de probabilités à chaque commande, ce qui deviendrait de plus en plus coûteux à mesure que le catalogue grossit. La méthode de l'alias (algorithme de Vose) construit une fois une table qui permet ensuite un tirage en temps constant strict : deux tableaux (probabilité, alias) construits en temps proportionnel au nombre d'articles, puis consultés en une seule opération par tirage, quel que soit le nombre d'articles.

## Prévision — anticipation plutôt que réaction

Deux mécanismes de prévision à court terme, tous deux basés sur un lissage exponentiel double à tendance (méthode de Holt : un niveau et une tendance extrapolés dans le futur proche, mis à jour à chaque nouvelle observation). Pas un modèle d'apprentissage automatique — un lissage à deux paramètres, volontairement simple, suffisant pour anticiper un pic ou un ralentissement qui se dessine sur quelques fenêtres d'observation.

- **Demande** : le rythme de commandes par catégorie est suivi en continu ; quand la tendance projette un pic net dans les secondes à venir, le réapprovisionnement de cette catégorie est accéléré *avant* que le stock ne s'effondre réellement, pas après.
- **Congestion** : le nombre d'agents actifs par secteur de la grille est suivi de la même façon, et l'excédent *prévu* (au-delà de ce qui est déjà observé) devient un surcoût ajouté directement au calcul de trajet. Un agent ne route donc plus seulement autour de ce qui est déjà encombré — la réservation de case s'en charge déjà — mais aussi autour de ce qui va s'encombrer dans les prochaines secondes. L'heuristique de recherche de chemin reste valide sous cette pondération : le coût réel par case ne fait qu'augmenter par rapport à l'estimation, jamais diminuer.

## Autonomie énergétique

Chaque agent consomme de l'énergie proportionnellement à la distance parcourue, et se dirige lui-même vers une zone de recharge quand son niveau devient bas — jamais en interrompant une mission en cours, toujours au prochain point de décision naturel. La zone de recharge a une capacité physique volontairement limitée, avec un nombre de bornes ouvertes réglable : quand toutes les bornes ouvertes sont occupées, un agent qui a besoin de charger patiente réellement à proximité plutôt que de se voir attribuer une charge fictive — une vraie file d'attente, servie au fur et à mesure qu'une borne se libère, avec un débit de service plafonné par cycle pour ne jamais faire exploser le coût de calcul en cas d'afflux simultané.

Détail de cohérence trouvé en testant : une case de recharge, comme une case d'étagère, n'est pas un obstacle pour la recherche de chemin — ce qui veut dire qu'une zone de recharge simplement délimitée mais ouverte se faisait traverser en raccourci par des agents en mission n'ayant rien à voir avec la recharge. La zone est maintenant physiquement close, avec un unique point d'entrée, comme un vrai enclos.

## Panne et correction automatique

Un agent peut tomber en panne en plein trajet et devenir un obstacle physique immobile — sans qu'aucune modification ne soit nécessaire dans la logique de mouvement, puisqu'un agent en panne se comporte simplement comme n'importe quel obstacle du point de vue des autres. Un superviseur automatique détecte la panne après un court délai, réassigne la mission interrompue à un autre agent, évacue proprement ce qui était transporté, et remorque l'agent en panne vers une case libre — le tout journalisé, pour observer la correction se dérouler en direct plutôt que de la traiter comme une boîte noire.

## Échelle et robustesse

Testé et mesuré à plusieurs milliers d'agents simultanés, avec plusieurs milliers de commandes par minute, sans dégradation du budget de calcul par cycle au-delà de quelques millisecondes — vérifié en instrumentant directement le nombre d'agents bloqués, le nombre de recalculs de trajet déclenchés, et le temps réellement consommé par cycle, plutôt qu'en supposant que ça tiendrait.
