## 0) Alimentation
L'alimentation électrique de la balance se fait par la prise micro USB situe à l'arrière. Utilisez une alimentation 5 volts 1 ampère minimum (par exemple, un chargeur standard de téléphone portable ou une batterie USB "Power Bank").
La connexion de la balance au port USB d'un ordinateur peut également suffire à son alimentation.

## 1) Utilisation autonome
La balance BeCG peut être utilisée de manière autonome. L'alimentation électrique doit être assurée par une alimentation USB 5 volts 1A (connectée au secteur ou a un pack de batterie USB).
Une fois alimentée, la balance BeCG affiche sur son écran, les masses mesurées sur les appuis BA (Bord d'Attaque) et BF (Bord de Fuite), la masse totale et la distance (en millimètres) entre les butées avant de bord d'attaque et le centre de gravité calculé.
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/blob/master/images/BeCG_screen.png" width="264px" /></p>

- Un appuis court (<2 secondes) sur le bouton "Tare" permet de remettre l'affichage à 0 (zéro). Il est conseillé de l'effectuer avant chaque pesée.
- Un appuis long (> 2 secondes) sur le bouton "Tare" lance la procédure d'étalonnage de la balance. Suivre ensuite les consignes qui s'affichent sur l'écran de la balance. Cette procédure, qui commence par une remise à 0, demande ensuite de placer une masse de calibrage (par défaut 500 grammes) sur l’appui Bord d'Attaque, puis, sur l’appui Bord de Fuite afin de mémoriser les paramètres des capteurs de masse. Cette procédure est à effectuer après chaque flashage ou mise à jour du firmware, ou lorsque vous constatez que la balance affiche des valeurs qui ne correspondent pas à la réalité.
- Un appuis très long (>10 secondes) redémarre (reboot) le logiciel de la balance.

## 2) Se connecter à la balance
Lorsqu’elle est alimentée, la balance se comporte comme un point d’accès WiFi. Cela permet d’utiliser n’importe quel smartphone équipé d’une connexion WiFi pour la configurer et utiliser l'application de calcul de lests.
Les 2 lignes du bas de l'écran indiquent l'identifiant WiFi (SSID) de la balance ainsi que son adresse IP.
- Avec votre smartphone, accédez aux paramètres WiFi, vous devriez voir apparaitre le réseau de la balance sous la forme BeCG_XX:YY:ZZ : 
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/d9b9f47a-c60e-449a-98a1-21ed7ad10dc4" width="320px" /></p>
Connectez-vous à ce réseaux. La balance se comportant comme un "hot spot publique", votre smartphone devrait vous indiquer l'absence d'accès à Internet (ce qui est normal) et vous proposer d'accéder à la "page d'authentification du réseau" ou à la "page d'accueil du réseau". Acceptez cette option vous placera directement sur la page d'accueil de l'application de la balance : 
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/497b4574-f0a1-418d-8d7e-51d3d46df061" width="320px" /></p>
Si votre smartphone ne vous redirige pas automatiquement vers la page de l'application BeCG, après avoir effectué la connexion, ouvrez votre navigateur Internet (Google Chrome par exemple) et entrez dans la barre d'adresse : http://10.10.10.10, ce qui correspond à l'adresse IP de la balance affichée au bas de son écran.

## 3) Calcul de lest pour ajustement du centrage
Cliquez sur l'onglet "Calculs" permet d'entrer les éléments de lest pour modifier la position du centrage. 

Par exemple, dans l'image ci-dessous, supposons que vous voulez déplacer le centrage de votre appareil à 84 mm du bord d'attaque en plaçant un lest à l'arrière du fuselage (à 800 mm du bord d'attaque : 

- Entrez la valeur 84 dans le champ de saisie "Position CG désirée",
- entrez 800 dans le champ de saisie "Bras de levier du lest"

=> La valeur de la masse à ajouter est automatiquement affichée dans le champ de saisie "Masse du lest"
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/34926787-b801-4104-b396-e44a0bedbda4" width="320px" /></p>
Les 3 champs ("Position CG désirée", "Masse du lest" et "Bras de levier du lest") peuvent être modifiés à tout instant. C'est le champ de saisie qui à la saisie la plus ancienne qui sera recalculé à chaque modification.

## 4) Configuration de la balance
Cliquez sur le pictogramme : <img src="https://github.com/fra589/BeCG/blob/master/BeCG/data/settings.svg" width="32px" /> en haut à droite pour atteindre la page de configuration de la balance : 
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/ac5c1f47-9a1f-407d-bf7b-279e4dcad462" width="320px" /></p>
Dans cette page, il vous est possible d'ajuster les dimensions de la balance si vous avez construit votre balance avec des dimensions différentes de celles qui vous sont proposées ici. Vous pouvez également modifier la valeur en grammes de votre masse d’étalonnage.

- Cliquez sur le bouton "Valider" pour enregistrer vos modifications dans la balance.
- Cliquez sur le bouton "Recharger" relis les éléments en mémoire dans la balance et permet d'annuler une modification malencontreuse avant sa validation.
- Un click sur le pictogramme : <img src="https://github.com/fra589/BeCG/blob/master/BeCG/data/retour.svg" width="32px" /> en haut à droite de la fenêtre vous ramènera à la page d'accueil de l'application.

## 5) Connexion de la balance à un réseau WiFi
Au bas de la page de configuration de la balance, cliquez sur le lien "Configurer le réseau WiFi...". Vous obtiendrez la liste des réseaux à portée de connexion.

- Cliquez sur le réseau auquel vous voulez connecter la balance,
- Entrez le mot de passe correspondant à ce réseau,
- Si le mot de passe est correct, la balance se connecte au réseau et indique dans les champs "Réseau en cours" les éléments correspondants.
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/521610d5-aaa3-42b6-b1c4-95673714def2" width="31%" />
<img src="https://github.com/fra589/BeCG/assets/19529154/2f8b7aba-4e51-40bc-8f94-95335c53e768" width="31%" />
<img src="https://github.com/fra589/BeCG/assets/19529154/9c691076-102f-4172-a8f1-c3d9c8247c31" width="31%" /></p>
De plus, lorsqu'elle est connectée au réseau WiFi, l'écran de la balance indique le SSID auquel elle est connectée ainsi que l'adresse IP correspondante en lieu et place de ses propres SSID et adresse.
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/blob/master/images/BeCG_screen2.png" width="264px" /></p>

Vous pouvez maintenant utiliser un navigateur depuis n'importe quel ordinateur connecté sur le même réseau que la balance pour y accéder avec l'adresse "__http://becg.local__" ou bien à l'aide de l'adresse IP indiquée (dans l'exemple ci-dessus : __http://192.168.1.193__).<br />

<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/723f56cd-3fd4-4f9d-9ddb-6158f2d1e596" /></p>

## 6) mise à jour du logiciel de la balance
Lorsqu'une nouvelle version est publiée (correction de bug ou ajout de nouvelles fonctionnalités), rendez-vous dans la page https://github.com/fra589/BeCG/releases et téléchargez les dernières versions du Firmware et de l'application.
Dans la page de configuration de la balance, cliquez sur le lien "__Mettre à jour la balance__".
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/5c931fce-f744-4bd1-9fa7-722c948e648f" /></p>

Par défaut, c'est le bouton Firmware qui est sélectionné ![image](https://github.com/fra589/BeCG/assets/19529154/bb5bc3e8-38cf-4e86-8462-b623aa8ae020)<br />
Cliquez sur "Parcourir" et sélectionnez le fichier Firmware que vous venez de télécharger, puis, cliquez sur "Envoyer le fichier".
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/2814dea3-331d-4f32-97e1-d9c3df41beb2" width="49%"/><img src="https://github.com/fra589/BeCG/assets/19529154/faa5d79e-4dd1-4167-b9db-771d132e9818" width="49%"/></p>

Après envoi du Firmware et redémarrage de la balance, renouvelez l'opération en sélectionnant le bouton Application puis, le fichier téléchargé correspondant.<br />
__<p align="center">Une fois le deuxième fichier envoyé, la balance redémarrera une nouvelle fois<br />et sera mise à jour avec la nouvelle version.</p>__

<br/><br/>
