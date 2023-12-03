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
Connectez-vous à ce réseaux. La balance se comportant comme un "hot spot publique", votre smartphone devrait vous indiquer l'absence d'accès à Internet (ce qui est normal) et vous proposer d'accéder à la "page d'authentification du réseau". Acceptez cette option vous placera directement sur la page d'accueil de l'application de la balance : 
<p align="center"><img src="https://github.com/fra589/BeCG/assets/19529154/497b4574-f0a1-418d-8d7e-51d3d46df061" width="320px" /></p>
Si votre smartphone ne vous redirige pas automatiquement vers la page de l'application BeCG, après avoir effectué la connexion, ouvrez votre navigateur Internet (Google Chrome par exemple) et entrez dans la barre d'adresse : http://10.10.10.10, ce qui correspond à l'adresse IP de la balance affichée au bas de son écran.

## 3) Calcul de lest pour ajustement du centrage

## 4) Configuration de la balance

## 5) Connexion de la balance à un réseau WiFi

## 6) mise à jour du logiciel de la balance