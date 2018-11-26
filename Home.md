# DOCKERS

## SOMMAIRE

I- PRESENTATION
* Notion d’Images.

II- AVANTAGES

III - INCONVENIENTS



I- PRESENTATION

Docker est un outil qui peut empaqueter une application et ses dépendances dans un conteneur virtuel, qui pourra être exécuté sur n’importe quel serveur Linux. Elle permet de créer des conteneurs qui vont uniquement contenir des applications et leurs dépendances.
Ils permettent d’embarquer des applications afin de les exécuter au sein de l’OS hôte mais de manière virtuellement isolée.
Le Docker Engine ou moteur Docker fait tourner les conteneurs et joue le rôle de contrôleur.
Docker fonctionne sur une architecture Client-serveur. Le client Docker communique avec le daemon Docker qui fait tourner  le Docker Engine. Le client Docker et le Daemon Docker peuvent tourner sur la même machine ou sur différentes machines.

* Notion d’Images.

L’environnement d’exécution d’un conteneur peur nécessiter l’empilement de plusieurs images. L’image Docker est un template prêt-à-l’emploi avec des instructions pour la création des conteneurs. On trouve à la base les composants nécessaires à Docker qui sont fournis par le noyau Linux de l’hôte.

II- AVANTAGES

Docker présente de nombreux avantages que sont :
* Elle permet de composer, de créer, de déployer et d’échelonner rapidement des containers sur les hôtes Docker. 
* Elle offre aussi un haut degré de portabilité, ce qui permet aux utilisateurs de s’enregistrer et de partager des containers sur une large variété d’hôtes au sein d’environnements publics et privés.
* Par rapport aux machines virtuelles, Docker présente également plusieurs avantages. Elle permet de développer des applications de façon plus efficiente, en utilisant moins de ressources, et de déployer ces applications plus rapidement.

III - INCONVENIENTS

Cependant, elle présente aussi plusieurs inconvénients. 
* Il peut être difficile de gérer de façon efficiente un grand nombre de containers simultanément.
* La sécurité être un problème. Les containers sont isolés, mais partagent le même système d’exploitation. De fait, une attaque ou une faille de sécurité sur l’OS peut compromettre tous les containers. Pour minimiser ce risque, certaines entreprises exécutent leurs containers au sein d’une machine virtuelle.

