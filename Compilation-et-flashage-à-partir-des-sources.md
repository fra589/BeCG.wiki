## Logiciels requis
### 1) IDE ARDUINO 1.8.X
Le logiciel utilisé pour compiler le firmware et flasher la carte Wemos D1 mini est l'IDE Arduino Legacy (1.8._X_) disponible en téléchargement ici : https://www.arduino.cc/en/software.
Téléchargez et installez la **version 1.8._X_** la plus récente. Attention ! la version 2 de l'IDE Arduino ne permet pas aujourd'hui (décembre 2023) de flasher la partie application WEB sur le système de fichier LittleFS interne à la carte.

### 2) Prise en charge de la carte Wemos D1 mini
Basée sur le micro-contrôleur ESP8266, il faut en installer la prise en charge.
1) Dans l'IDE Arduino, cliquez sur le menu "Fichier"->"Préférences"
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/0156dfc9-01ba-4cd5-adf6-8f73dea4b07d" /></p>
2) Dans la boite de dialogue des préférences, au champ intitulé "URL de gestionnaire de cartes supplémentaires", collez l’adresse suivante : http://arduino.esp8266.com/stable/package_esp8266com_index.json
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/11f85942-785e-4849-8a7a-e66d78bf501d" /></p>
3) Dans le menu : "Outils"->"Type de carte" cliquez sur "Gestionnaire de cartes" :
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/79848d28-39aa-4c65-a2d2-7cf479259c51" /></p>
4) Dans le champs de recherche, entrez "esp8266" :
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/21690ab6-03a7-4bf8-9dd8-18aef1754d74" /></p>
5) Installez "esp8266 by ESP8266 Community" :
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/4924638e-76a0-4169-97ef-a0227966a22a" /></p>
Après quelque minutes d’installation, vous pouvez sélectionner la carte "LOLIN(WEMOS) D1 mini (clone)" dans "Outils"->"Type de carte"
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/f9ca931b-cdd2-46ae-b507-2068e40f1c4f" /></p>

(...) A suivre...




<p align="center"><img align="center" src="" /></p>
