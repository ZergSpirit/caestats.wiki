# Zerg Incredible Tournament System

Système de classement homemade "Tournament Oriented".
Le but est de gratifier la participation à des tournois (et la réussite à ces tournois) plutôt que les rencontres particulières.

Le calcul se base sur une cote du tournoi qui est calculé en fonction de ses participants (plus ses participants ont un ZITS élevé, plus la cote est élevé).
La cote baisse au fur et à mesure que le temps passe pour tomber à 0 au bout d'un an révolu.
Les points de cette cote sont ensuite réparti entre les joueurs suivant leur classement.
Même le dernier obtient des points (ce qui permet de valoriser sa participation à des tournois, et donc son expérience).
Le score d'entrée d'un nouveau joueur est de 1000.

## Calcul de la cote
`(((%moyenne ZITS tournoi%/%%moyenne zits nationale%%)*(2+(nbjoueur/16)))*20)*((12+1-%%anciennete_tournoi%%)/12)`

Exemple Open du Sud:
`(1*(2+(13/16)))*20 = 56`
## Calcul des points du joueur
`%%Cote tournoi%%*(((nbjoueur+1-classement)/nbjoueur)+(0.5*(1/classement)))`


