## Expression du besoin : 

IOTIAQUARIUM a pour but d’aider à prendre soin de vos poissons en automatisant les tâches de contrôle et de maintenance. L’objectif est de communiquer des données liées à la survie de la faune et de la flore à une application qui génèrera des alertes et permettra d’intervenir sur les actionneurs. Contrairement à la nature, un aquarium n’est pas un environnement autonome et a besoin d’une assistance constante, ces tâches sont le plus souvent assurées manuellement et donc susceptible d’erreurs, le système devra donc reproduire au mieux un milieu de vie viable avec un minimum d’intervention humaine.

## Problématiques :
- Alimenter les poissons.
- Allumer/éteindre la lumière.
- Entretien de l’eau.
- Hyper-vision de l’environnement.


## Solution proposée :

Six capteurs sont utilisés dans la plate-forme pour mesurer les paramètres clés de l'aquarium, tels que la température, le pH, et d'autres pour contrôler l'état de l'aquarium (niveau et fuites, luminosité). De plus, il y a 3 actionneurs différents pour automatiser des tâches telles que nourrir les poissons, l'activation des pompes pour le changement d'eau, le contrôle de l'intensité de la lumière pour simuler les cycles jour/nuit et créer un réflexe de Pavlov pour l’alimentation des poissons. Une API complète sera créée pour contrôler facilement le système via un Raspberry. Nous prévoyons également de concevoir une application web qui permettra de stocker dans une base de données les informations recueillies et de les visualiser à partir d'un navigateur et d'appareils iPhone/Android.

![architecture systeme](https://github.com/mapfra/LPIOTIA_2019_IOTIAquarium/blob/master/documents/IOTIAQUARIUM_architecture_systeme.png?raw=true)

Notre but est de mettre en avant l’hétérogénéité de nos compétences, en répartissant le travail en fonction des différentes matières concernant le projet.

## Acteurs :
Olivier Durand, Raphaël Betti, Dieunelson Dorcelus, Eric Harkat.

## Calendrier :

| Date       | Tâche                                                               | Avancement |
|------------|---------------------------------------------------------------------|------------|
| 13/03/2020 | \-          Cahier des charges                                      | 0%         |
| 19/03/2020 | \-          Livraison du Brain                                      | 10%        |
| 20/03/2020 | \-          Livraison du cœur de l’API                              | 20%        |
|            | \-          Intégration entre le Brain et l’API                     | 30%        |
|            | \-          Configuration du Broker                                 | 35%        |
| 26/03/2020 | \-          Livraison de la partie Arduino                          | 40%        |
|            | \-          Intégration entre la partie Arduino et Brain via Broker | 50%        |
| 27/03/2020 | \-          Livraison des vues de l’application mobile              | 70%        |
| 02/04/2020 | \-          Intégration entre l’application et l’API                | 75%        |
| 03/04/2020 | \-          Livraison de l’application mobile                       | 85%        |
| 09/04/2020 | \-          Préparation de la livraison finale                      | 95%        |
| 10/04/2020 | \-          Livraison finale                                        | 100%       |

## Sous-équipes :

| Partie : Circuit et arduino | Partie : virtualisation et communication | Partie : web et mobile         |
|-----------------------------|------------------------------------------|--------------------------------|
| Raphael Betti \(leader\)    | Olivier Durand \(leader\)                | Dieunelson Dorcelus \(leader\) |
| Eric Harkat                 | Eric Harkat                              | Eric Harkat                    |
| Olivier Durand              | Dieunelson Dorcelus                      | Raphael Betti                  |
