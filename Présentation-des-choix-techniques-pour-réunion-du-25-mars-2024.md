Welcome to the 12_zero_dechet_sauvage wiki!

# Présentation du projet 
## Objectif

L'objectif de cette saison est de fournir une première application qui permettra à des collectivités territoriales de visualiser les données de ramassage des déchets et ses acteurs sur son territoire.

Cette application doit comprendre/permettre : 
* plusieurs onglets présentant les différents aspects des données (Actions, structures, hotspot et data)
* l'authentification des collectivités
* la restriction de l'accès des données selon l'utilisateur qui se connecte
* la mise à jour des données avec les nouveaux ramassages

## Contexte relatif à l'application déjà existante
Un site web permet déjà à l'ensemble des acteurs du ramassage de rentrer les données relatives à leurs différents ramassages. Une partie de ces données sont ensuite présentées sur un site web de manière globale.
Ce site permet également à un(des) acteur(s) comme MerTerre d'avoir accès à des exports des données sous-jacente.
Ces exports n'ont pas le même schéma que celui de la base du site zéro déchet sauvage mais permettent le traitement et l'analyse des données par MerTerre (base de type wide cad avec énormément de colonnes).

L'application est en Php / réact et la base de données est stockée sur une base Cassandra.
Nous n'avons pas accès à la base de données directement mais un dump nous a été fournis. Il contient de nombreux objets dont nous n'avons pas besoin et nous n'avons pas une bonne connaissance de ces bases. (La connaissance de Merterre est sur les bases fournies grâce aux exports par sur la base elle-même).


## Scope
L'intégration de cette application au sein du site web zéro déchet sauvage n'est pas à l'ordre du jour pour cette saison.
Par conséquent : 
* nous n'irons pas taper directement sur la base de données de l'application mais travaillerons à partir d'exports fourni par Merterre
* nous devons prévoir un process de mise à jour des données
* nous devons gérer la partie authentification 
* nous devons permettre à des admins de créer des utilisateurs et de gérer les données auxquelles ces utilisateurs ont accès


# Choix techniques

## Application de dashboarding
Au vu du besoin présenté nous pouvons : 
1. développer une application en python type Dash
2. se servir d'outil de dahsboarding comme métabase et superset

### Dash
Avantages
* permet de soigner les graphiques présentés (bonne intégration avec plotly)
* cohérent avec les compétences des bénévoles sur le projet jusque là
* permet de gérer la partie ingestion de nouveaux export et de contrôler la qualité des données avant de les insérer (note : on peut faire deux applications : une pour la partie admin qui irait écrire en base et une seconde de visualisation simple. Auquel cas on peut avoir une application dash et une de type superset/métabase)

Inconvénients 
* nécessite des compétences en code pour faire évoluer les graphiques / les visualisations
* nécessite le développement de la partie authentification
* nécessite la création d'une interface administrateur pour gérer l'accès aux données des différents clients


### Superset / métabase
Avantages
* application de dashboarding : tous les graphiques peuvent être réalisés en clique bouton. Il sera possible pour MerTerre de faire évoluer les graphiques / pages mise à disposition des collectivités
* la partie authentification est gérer par l'app 
* on peut gérer l'accès aux données grâce au row-level security qui peut être gérer à la main par un utilisateur admin
* peut s'intégrer facilement à un autre site grâce à l'embedding
* MerTerre pourrait se servir de superset pour exploiter et analyser les données de son côté (pas dans les objectifs de la saison)


Inconvénients
* Plus limité sur ce qu'il est possible de faire graphiquement mais malgré tout large choix (gallerie superset [ici](https://apache-superset.readthedocs.io/en/0.35.2/gallery.html) / gallerie métabase [ici](https://www.metabase.com/dashboards/))
* sur superset il est possible de développer de nouveaux plugins si les librairies ne nous conviennent pas (avec des compétences en javascript)
* sauf si on met un process de mise en prod spécifique des graphiques / tableau de bord, un utilisateur avec un compte admin pourrait accidentellement modifier un graphique en production



