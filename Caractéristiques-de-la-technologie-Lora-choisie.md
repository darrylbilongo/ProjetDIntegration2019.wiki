## Description des outils du prototypage
Pour mettre en place de module de géolocalisation utilisé pour notre application mobile, nous avons choisi des outils de prototypage. Dans la vie réelle, nous pensons qu'il serait avantageux pour toute personne ou organisation d'utiliser des outils plus sophistiqués.
Nous sommes connectés au réseau TTN(The Things Network) qui est opensource et offre la possibilité de mettre en place autant de devices que l'on désire à condition de ne pas dépasser le nombre de paquets limites journalières.
Notre module GPS est constitué d'un traqueur GPS et d'un routeur.

### Traqueur GPS
Le traqueur GPS est formé d'une carte *Arduino UNO* et d'un *Lora/GPS Shield Dragino*.
![Traqueur GPS](http://wiki.dragino.com/images/2/2c/Lora_GPS_Shield_with_arduino.jpg)
Il émet des ondes sur 868.1Mhz suivant la norme européenne pouvant envoyer des données de 256 octests avec CRC(Contrôleur d'erreur). Il comprend également un capteur de température et un indicateur de batterie basse, fonctions qui n'ont été exploité dans ce projet. 

### Le routeur 
Pour le prototypage, il fallait trouver des modules respectant notre budget, fonctionnels et surtout offrant des fonctionnalités recherchées dans notre projet. Notre choix c'est porté sur le routeur *LG01-N*. 
![LG01-N](https://wiki.dragino.com/images/thumb/9/95/LG01_t1.jpg/900px-LG01_t1.jpg)
Il présente que des fonctionnalités basiques, il est impossible de le configurer en tant serveur dans un réseau Lorawan. En plus, il est déconseillé de l'utiliser pour un réseau Lorawan n'allant pas sur de grande distance(1~300m) sans obstacles.
Dans notre projet, il va juste se contenter d'envoyer et recevoir des données: fonctions basiques du routeur jusqu'ici. Il est *single channel* c'est-à-dire qu'il est limité en terme d'envoie et de reception de données sur un seul device.

## Idée pouvant être implémenté en cas générale
Comme précisé bien avant, l'idée est d'avoir un routeur avec plus de capacités et surtout de fonctionnalités, qui pourraient recevoir des données sur de longues distance. Nous pourrons par exemple utiliser le *LPS8 Indoor LoRaWAN Gateway* qui permet aux utilisateurs d'envoyer des données sur des distances allant de 1 à 1000m sur de faibles à longs débits. Il fournit 10 chemins de modulations en parallèles. Donc pour chaque device, on peut également personnaliser les bandes de fréquences à utiliser dans son propre réseau LoRa.
![LPS8](https://www.dragino.com/media/k2/galleries/148/LPS8-10.jpg)