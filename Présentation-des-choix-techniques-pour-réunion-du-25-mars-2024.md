# Présentation du projet 
## Objectif & scope

L'objectif de cette saison est de fournir une poc qui permettra de tester la pertinence de visualisations de données de ramassage des déchets pour des collectivités territoriales.

Cette poc doit comprendre/permettre : 
* plusieurs onglets présentant les différents aspects des données (actions, structures, hotspots et data)
* à une collectivité de sélectionner son territoire dans une liste pour filtrer les données affichées sur son territoire
* la mise à jour des données avec les nouveaux ramassages

Non couvert :
* l'authentification des collectivités
* la restriction de l'accès des données selon l'utilisateur qui se connecte
* L'intégration de cette poc au sein du site web zéro déchet sauvage n'est pas à l'ordre du jour pour cette saison


## Contexte relatif à l'application déjà existante
Un site web permet déjà à l'ensemble des acteurs du ramassage de rentrer les données relatives à leurs différents ramassages. Une partie de ces données sont ensuite présentées sur un site web de manière globale.
Ce site permet également à un(des) acteur(s) comme MerTerre d'avoir accès à des exports des données sous-jacente.
Ces exports n'ont pas le même schéma que celui de la base du site zéro déchet sauvage mais permettent le traitement et l'analyse des données par MerTerre (base de type wide cad avec énormément de colonnes). Ces exports sont retraités à la main par MerTerre qui corrige certaines erreurs de saisie.

L'application est en Php / réact et la base de données est stockée sur une base MariaDB.
Nous n'avons pas accès à la base de données directement mais un dump nous a été fournis. Il contient de nombreux objets dont nous n'avons pas besoin et nous n'avons pas une bonne connaissance de ces tables. (La connaissance de Merterre est sur les bases fournies grâce aux exports par sur la base elle-même). Un premier schéma partiel a été réalisé [ici](https://data-for-good.slack.com/archives/C06F4TJM665/p1709915761319029).



# Choix techniques

## Application de dashboarding
Au vu du besoin présenté nous pouvons : 
1. développer une application en python type Dash / Streamlit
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
* application assez complète, prise en main plus compliqué qu'une solution de type streamlit


### Streamlit
Avantages
* permet de soigner les graphiques présentés (possibilité d'intégrer plotly)
* cohérent avec les compétences des bénévoles sur le projet jusque là
* répond au besoin technique
* permet de gérer la partie ingestion de nouveaux export et de contrôler la qualité des données avant de les insérer (modulo la ram disponible sur le serveur où nous déploierons)

Inconvénients 
* nécessite des compétences en code pour faire évoluer les graphiques / les visualisations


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
* choix limité de cartographies

### Choix 
Pour aider à se décider [une petite vidéo](https://www.youtube.com/watch?v=0JHHWe6LysE) ?

Les outils de type Métabase / Superset ont été écartés car il y a un enjeux fort sur ce projet à présenter des cartographies assez poussées.

D'après un retour d'expérience du projet Tax observability pour un même rendu il a fallut 400 lignes de codes en dash versus 40 lignes en Streamlit.

Au vu du délai qu'il nous reste partir sur Streamlit semble plus judicieux.


## Stockage des données
Les données nous sont transmises sous la forme de fichiers Excel d'export. Ces fichiers ont été retraités par MerTerre en partie.
Pour le moment nous avons : 
* un export concernant les informations des ramassages qui ont eu lieu
* un export concernant les structures
* un export concernant les actions à venir

Ces données sont ensuite retraitées / remises en forme par nos soins (cf branche exploration augmentation des données) avant d'être exploitées pour la visualisation. 

Nous envisageons de les stocker sur une base mysql.

L'usage d'une base de données pose / implique deux points : 
1. La définition d'une modélisation des données (TODO)
2. Le langage utilisé pour transformer les données : 
2.1. Est-ce que nous transformons les données grâce à un code python avant de les insérer en base?
2.2. Est-ce que nous insérons les données puis nous les transformons en SQL (utilisation possible de dbt)?


Sur le point 2 : 
- côté export sur les structures nous n'avons que l'adresse mais pas les coordonnées gps. Il va être nécessaire de faire appel à une api en open-source pour obtenir les points gps (==python). Ce point peut être traité de manière isolée en python même si nous prenons l'option 2.2.

## Ingestion / mise à jour des données
Comme nous n'avons pour le moment pas accès à la base de données nous allons devoir gérer un mécanisme qui permet de mettre à jour les données à partir des exports à une fréquence donnée.


Nous avons deux possibilités : 
1. déposer les fichiers sur un bucket et avoir un process cron (ou plus évolué) qui recharge / va checker si on a de nouvelles données et les insère
2. prévoir dans la partie admin de l'app (ou créer une seconde app spécifique pour ce sujet) la possibilité de mettre à jour les données

La fréquence de la mise à jour des données par Merterre ne va pas se faire à un rythme défini, raison pour laquelle l'option 2 si elle est possible serait préférable.






