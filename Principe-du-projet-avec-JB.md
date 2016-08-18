Donc c'est sur les paris sportifs. 

Le principe se base sur le fait que les bookers (nom donné à ceux qui donnent une estimation des cotes) cherchent a gagner le max de thunes, PAS a coller avec la "réalité" des chances de win des deux parties. (leur algo est fait composé de trois parties : en fonction du résultat pur estimé mathématiquement (via un systeme complexe d'elo par exemple), de la thunes mis dans chaque résultat, et d'un biais)

Exemple, match roumanie/france de l'euro, les cotes (genre une semaine avant) étaient d'environ : 

15 Roumanie win
5 tie
1.33 France win 


Ce qui veut dire, 1/15 : 6%, 1/5 : 20%, 1/1.33 : 75% respectivement de "chances" des resultats. 
Il reste a comprendre ce que représentent ces "chances" (Tu es peut-etre familier avec ca mais j'explique quand meme)

On avait calculé "vite fait" avec notre algo qui donnait 25% de chance de win pour la roumanie, contre 6% "annoncé". (et 50% de win pour la france en reel)
CAD : on 'sait' que la roumanie a 25% de win, alors que sa cote est a 15 (ou 6% de win calculé, un huge écart).

Ton "espérance" mathématique en jouant sur le win de la roumanie est simple : 15*0.25 - 1*(1 - 0.25)  = 3. Ce qui veut dire qu'en moyenne, tu gagnes TROIS fois ta mise. (Globalement, des que ton espérance est >1, faut jouer, meme si intervient la notion de risque).

A l'inverse, l'espérance du coup en jouant sur la france est dégueu du coup : 1.33*0.75 - 1*0.25 = 0.75. Donc globalement, tu perds de l'argent en jouant sur la france. 

Alors, deux points qui vont venir pour expliquer tout ca : 

1/ Oui d'accord mais finalement la france a gagné, alors l'espérance tu te la fou au cul non ?
2/ Pourquoi les brokers ont donné un chiffre aussi "faux" ? Pourquoi tout le monde ne fait pas "comme nous" ? C'est pas votre algo qu'est de la merde ?
3/ Remarque marrante (Le grouvio qui win puis perds)

1/ On est bien d'accord que la france a tout de meme a peu pres 50/60% de chances de win, si bien sur notre algo est "exact". Donc si le match ne se passe qu'une seule fois, globalement, on se fait enculer (parce que si y'a match nul on perds aussi, donc en tout a 75%). Oui. Mais une fois sur quatre on touche le pactole. C'est le principe des stats. 

Jouer sur un match un seul est un peu débile. Pour diminuer ton risque, tu vas donc jouer sur tous les matchs qui ont une espérance >1. Et la, statistiquement, t'es op. 

Alors meme si on suppose que nos algos donnent des valeurs exactes, il faut bien se rendre compte que le risque, 'cest une donnée importante. Imaginons que les cotes sont a 3E10, 0.000001, 0.00001, et qu'en fait ton algo donne une espérance de fou, genre tu gagnes en moyenne 10 fois ta mise. Oui, ok, mais avec une chance méga méga ridicule. Si t'avais 500 000 match sur lesquels miser, statistiquement, c'est rentable, mais 1 : y'a pas autant de match pour que les stats soient en note faveur, 2 : il faut la mass de thunes de départ pour pouvoir miser sur un nombre de match important. 

Et c'est CA le risque, en finance notemment. (Reflechir au paris sportif m'a permis de comprendre ca). C'est tout con. Mais c'est mega important. Le risque, c'est pas "je fais nawak", c'est un compromis avec les stats et la thunes que t'as. Meme si t'as raison in fine. Si t'avais thunes infinies et assez de matchs pour notre exemple, t'es mega mega riche. (C'est pour ca que plus t'as de thunes, plus tu peux en avoir, pour les banques et les gros particulier notemment - parce que c'est le meme principe pour les actions, meme si y'a un peu plus d'incertitude)

2/ Toute la base de comment le projet peut gagner de la thunes se base sur ca : comme j'ai dit au début, les brokers veulent GAGNER DE LA THUNES. pas forcément donner les stats se rapprochant le plus du résultat. Et oui, reprenons le match France Roumanie. Qui va parier, et quel est le profil des parieurs ? 

Majoritairement des Francais, et majoritairement des cons. Oui ya des types qui réfléchissent un peu, mais en volume c'est beaucoup moins. Ces cons de francais vont voter pour qui ? Pour la france bien sur. C'est la ou tout est biaisé.

Imaginons que y'a eu 1000 unités de thunes pour la france, et 10 pour la roumanie, et 10 pour match nul (mais celui la osef un peu). (Enfin les brokers le font avant, pas apres hein, sinon trop facile, mais ca reste super easy a predire a peu pres). Donc le broker a recu 1020 balles.

En moyenne, le broker devra debourser, si il affiche les cotes theoriques : 1000 * 0.5 * 2 + 10 * 0.25 * 4 + 10 * 0.25 * 4 = 1020 bien sur, donc autant qu'ils ont eu de thunes.

(ce qui correspondait a avant, genre le PMU de l'ancient temps, ou du coup pour win de la thunes, ils se prennaient tout simplement une marge, et on en parle plus - ce que fait tjs la francaise des jeux, et certains brokers, mais du coup, ceux qui se prennent une marge affichent des cotes moins interessantes, donc ce n'est plus cette stratégie a adopter)

Et du coup, la stratégie, c'est de maximiser cette formule : les cotes affichées sont simplement calculées : 

On le refait : 1000 × 0.5 × 1.33 + 10 × 15 × 0.25 + 10 × 5 × 0.25 = 715...

Donc hop, en utilisant le fait que les francais sont cons et vont voter pour leur pays, on diminue la cote des francais, et le broker augmente drastiquement son espérance. (Ce qui est interessant c'est qu'en fait on peut savoir a quel point les francais sont cons en faisait le truc a l'envers en gros mais osef)

Et voila, c'est "tout simple". Il faut profiter du fait que les brokers profitent du biais. 

(Y'a pas mal d'autres trucs qui rentrent en compte, comme le fait qu'au fur et a mesure les cotes changent, etc etc, le risque, donc pas prendre juste esperance >1, et la quantité du thunes qu'on peut mettre, donc valoriser les mathcs qui affichent la plus grande espérance... Enfin c'est "facilement calculable" anyway. Le truc c'est que le biais va dépendre de la "passion" des joueurs pour leur équipe et le % de cons. Ce qui est extremement gros pour ce genre de match, mais plus faible en general, pour la ligue 1 par exemple. mais il existe)

3/ La remarque marrante, c'est qu'en fait, les jeux de paris sont PARFAITS comme attrapes cons. Tu vois le match france roumanie ? Les trizo vont jouer france. ILS GAGNENT, sur CE match. Ils sont content, ils continuent. Donc, perdent... parce que statistiquement, ils font l'inverse de ce qu'il faudrait faire. c'est tellement beau. 

Conclusions, remarques. 

Donc nous, la dedans, le but, c'est de faire un algo qui nous donne le % de victoire de scores, le comparer avec les cotes, et de jouer que si espérance > 1.1 par exemple. Et bien sur il faut que notre algo soit le meilleur possible, sinon on va pas gagner bcp de thunes, et meme, avant qu'on en gagne, on aura pt perdu trop, et plus de thunes pour jouer. (Parce que c'est un truc de "longue haleine" bien sur. Ceci dit au début osef on fera juste des tests hein on misera que dale mais fera comme si et on regardera si l'espérance est suffisante ou pas. 

Et pour que notre algo soit le mieux possible, ben y'a pas mal de choses qui rentrent en compte : faire un bon algo en soit (merci JB le type le plus intelligent du monde et qui fait sa these la dessus), porté par un bon outil (merci google pour tenserflow), et avec sufisement de match sur lesquels calibrer notre algo (merci merlin qui est allé recup les 85 000 machs de ligue 1... depuis 1850 mdr), et si possible intégrer le genre de trucs genre "forme actuelle", moral... le genre de trucs pas facile a prendre par des algos. 

Enfin voila ! JB a eu un peu la flemme ces derniers temps, mais on a deja un algo qui marche assez bien, il faut l'ameilliorer encore, et surtout on a enormement de données (les données suivantes sur lesquelles on peut travailler pour afiner encore sont les transferts : il existent, mais a implémenter derriere c'est le bordel)

Donc, pour ce qui est de COMBIEN on peut gagner ? C'est simple, y'a pas de limite du coup. Mais en fonction de la justesse de l'algo etc, ca peut prendre plus ou moins de temps, et plus ou moins de thunes de départ. (mais ca on etudiera avant de se lancer no est pas cons)... 

Voila voila =).

Ah oui, et pourquoi pesonne ne fait ca ? Oh si, il en existe enormement qui le font, mais pas forcement aussi "bien". Eux ont des algo de base nazes, mais suivent bien le foot du coup ponderent. Nous, on va utiliser un algo de fou (dernier cri de la recherche) + des reseaux de neurones integrand les 85k matchs puis tous les transferts, ce qui n'a jamais été fait ^^
