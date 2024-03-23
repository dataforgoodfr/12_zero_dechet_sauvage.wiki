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

Dash




