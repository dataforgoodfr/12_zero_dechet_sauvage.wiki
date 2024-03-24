# Présentation du projet 
## Objectif

L'objectif de cette saison est de fournir une première application qui permettra à des collectivités territoriales de visualiser les données de ramassage des déchets et des acteurs sur son territoire.

Cette application doit comprendre/permettre : 
* plusieurs onglets présentant les différents aspects des données (actions, structures, hotspots et data)
* l'authentification des collectivités
* la restriction de l'accès des données selon l'utilisateur qui se connecte
* la mise à jour des données avec les nouveaux ramassages

## Contexte relatif à l'application déjà existante
Un site web permet déjà à l'ensemble des acteurs du ramassage de rentrer les données relatives à leurs différents ramassages. Une partie de ces données sont ensuite présentées sur un site web de manière globale.
Ce site permet également à un(des) acteur(s) comme MerTerre d'avoir accès à des exports des données sous-jacente.
Ces exports n'ont pas le même schéma que celui de la base du site zéro déchet sauvage mais permettent le traitement et l'analyse des données par MerTerre (base de type wide cad avec énormément de colonnes). Ces exports sont retraités à la main par MerTerre qui corrige certaines erreurs de saisie.

L'application est en Php / réact et la base de données est stockée sur une base Cassandra.
Nous n'avons pas accès à la base de données directement mais un dump nous a été fournis. Il contient de nombreux objets dont nous n'avons pas besoin et nous n'avons pas une bonne connaissance de ces tables. (La connaissance de Merterre est sur les bases fournies grâce aux exports par sur la base elle-même). Un premier schéma partiel a été réalisé [ici](https://data-for-good.slack.com/archives/C06F4TJM665/p1709915761319029).


## Scope
L'intégration de cette application au sein du site web zéro déchet sauvage n'est pas à l'ordre du jour pour cette saison.

Par conséquent : 
* nous n'irons pas taper directement sur la base de données de l'application mais travaillerons à partir d'exports fournis par Merterre
* nous devons prévoir un process de mise à jour des données
* nous devons gérer la partie authentification 
* nous devons permettre à des admins de créer des utilisateurs et de gérer les données auxquelles ces utilisateurs ont accès

Question pour MerTerre : il a été acté que nous n'allons pas intégrer notre travail dans le site zéro-dechet-sauvage pour le moment, souhaitez-vous déjà le mettre à disposition de collectivités ou la mise à disposition se fera plus tard quand tout aura été intégré?

# Choix techniques

## Application de dashboarding
Au vu du besoin présenté nous pouvons : 
1. développer une application en python type Dash
2. se servir d'outil de dahsboarding comme métabase et superset


### Dash
Avantages
* permet de soigner les graphiques présentés (bonne intégration avec plotly)
* cohérent avec les compétences des bénévoles sur le projet jusque là
* répond au besoin technique
* permet de gérer la partie ingestion de nouveaux export et de contrôler la qualité des données avant de les insérer (note : on peut faire deux applications : une pour la partie admin qui irait écrire en base et une seconde de visualisation simple. Auquel cas on peut avoir une application dash et une de type superset/métabase)

Inconvénients 
* nécessite des compétences en code pour faire évoluer les graphiques / les visualisations
* nécessite le développement de la partie authentification, cf [la doc](https://dash.plotly.com/authentication). Pour ça la version gratuite de dash ne suffira pas et il faudra sûrement intégré du flask pour gérer ça
* nécessite la création d'une interface administrateur pour gérer l'accès aux données des différents clients


### Superset / Métabase
Avantages
* application de dashboarding : tous les graphiques peuvent être réalisés en clique bouton. Il sera possible pour MerTerre de faire évoluer les graphiques / pages mise à disposition des collectivités avec un compte admin
* la partie authentification est géré par l'outil 
* peut gérer l'accès aux données grâce au row-level security qui peut être gérer à la main par un utilisateur admin
* peut s'intégrer facilement à un autre site grâce à l'embedding
* il y a une gestion du cache intégré
* [Bonus] MerTerre pourrait se servir de l'outil pour exploiter et analyser les données de son côté (pas dans les objectifs de la saison)


Inconvénients
* Plus limité sur ce qu'il est possible de faire graphiquement mais malgré tout large choix (galerie superset [ici](https://apache-superset.readthedocs.io/en/0.35.2/gallery.html) / galerie métabase [ici](https://www.metabase.com/dashboards/)). [Sur superset il est possible de développer de nouveaux plugins si les librairies ne nous conviennent pas (avec des compétences en javascript) mais c'est assez loin de notre scope actuel]
* sauf si on met un process de mise en prod spécifique des graphiques / tableau de bord, un utilisateur avec un compte admin pourrait accidentellement modifier un graphique en production
* sur superset : la gestion des filtres est absolument pas user friendly ! (C'est dans la roadmap 2024 d'améliorer les possibilités)
* sur superset : la traduction française est parfois douteuse. (Mais si l'anglais est ok c'est bien.)

### Choix 
Pour aider à se décider [une petite vidéo](https://www.youtube.com/watch?v=0JHHWe6LysE) ?


## Stockage des données
Les données nous sont transmises sous la forme de fichiers Excel d'export. Ces fichiers ont été retraités par MerTerre en partie.
Pour le moment nous avons : 
* un export concernant les informations des ramassages qui ont eu lieu
* un export concernant les structures
* un export concernant les actions à venir

Ces données sont ensuite retraitées / remises en forme par nos soins (cf branche exploration augmentation des données) avant d'être exploitées pour la visualisation. 

Nous envisageons de les stocker sur une base SQL (Postgresql?).

L'usage d'une base de données pose / implique deux points : 
1. La définition d'une modélisation des données (TODO)
2. Le langage utilisé pour transformer les données : 
2.1. Est-ce que nous transformons les données grâce à un code python avant de les insérer en base?
2.2. Est-ce que nous insérons les données puis nous les transformons en SQL (utilisation possible de dbt)?

Note le point 1 : ne pas oublier d'inclure la partie gestion des clients / accès aux données dans la bdd.

Sur le point 2 : 
- côté export sur les structures nous n'avons que l'adresse mais pas les coordonnées gps. Il va être nécessaire de faire appel à une api en open-source pour obtenir les points gps (==python). Ce point peut être traité de manière isolée en python même si nous prenons l'option 2.2.

## Ingestion / mise à jour des données
Comme nous n'avons pour le moment pas accès à la base de données nous allons devoir gérer un mécanisme qui permet de mettre à jour les données à partir des exports à une fréquence donnée.

Question pour MerTerre : à quelle fréquence pense-t-on mettre à jour les données?

Nous avons deux possibilités : 
1. déposer les fichiers sur un bucket et avoir un process cron (ou plus évolué) qui recharge / va checker si on a de nouvelles données et les insère
2. prévoir dans la partie admin de l'app (ou créer une seconde app spécifique pour ce sujet) la possibilité de mettre à jour les données
* Avantages : on peut imaginer faire des checks pour que Merterre puisse s'assurer la validité des données qui sont insérées. On ne lance le process d'insertion / renouvellement des données uniquement lorsqu'on a un nouvel export.
* Inconvénient : travail supplémentaire pour créer cette partie de l'app / cette nouvelle app.






