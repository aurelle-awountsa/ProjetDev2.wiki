## Description du MVP

Qu'est ce que le MVP? Minimimu Viable Product est est une version fonctionnelle et élémentaire du produit à soumettre au client afin d'apporter une valeur au client.
Pour notre projet enqueteur, nous avons réalisé un MVP en ligne de commande qui se compose de plusieurs fonctionnalités élementaire à savoir:
### L'ajout d'une enquête:
 Le client doit avoir la possibilité d'ajouter une enquête. L'ajout d'une enquête consiste à introduire les informations relatives à une enquête à savoir:
*  Un matricule qui permet d'identifier de façon unique une enquête
*  Une date de debut qui marque la date de début de l'enquête
* Une date de fin: Une contrainte devra permettre de ne remplir cette case qu'après un certains temps
* L'enqueteur en charge de l'enquête
* Le status de l'enquête 
Une fois ces informations introduit, une enquête est crée et ajoutée dans une base de données.
### Afficher la liste des enquêtes
Cette fonctionnalité permet d'afficher les enquêtes ainsi que les informations relatives à ces dernieres sous forme de tableau dans le console de l'IDE.
### Chercher une enquête
Cette fonctionnalité permet de retrouver une enquête. Sachant qu'une enquête est unique par son matricule, afin de trouver une enquête il suffit d'entrer le matricule de l'enquête qu'on aimerait retrouver.