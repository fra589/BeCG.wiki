<p align="center">(Procédure fonctionnant sous Linux, macOS ou Windows)</p>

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

### 3) Librairie Adafruit SSD1306.h

Installation de la prise en charge de l'écran OLED I2C SSD1306 : 
1) Dans l'IDE Arduino, cliquez sur le menu "Croquis"->"Inclure une bibliothèqe"->"Gérer les bibliothèques"
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/b3903d2c-d060-4f64-b212-9bdf69a07387" /></p>
2) Dans le champs de recherche, entrez "SSD1306", puis, sélectionnez la librairie "Adafruit SSD1306" et cliquez sur le bouton "Installer"
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/ce358817-ed39-40b7-a1db-e6f782e53534" /></p>
3) Validez l'installation des dépendances en cliquant sur le bouton "Install all"
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/fc08f38c-bda0-45a7-95d2-72b6f9c88c8b" /></p>

### 4) Librairie HX711
Installation de la prise en charge du module amplificateur HX711 : 
1) Toujours dans le gestionnaire de bibliothèques, entrez HX711 dans la zone de recherche
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/8d386fdf-4f7b-4db5-afa8-77cf2454d0d8" /></p>
2) Sélectionnez la librairie "HX711 Arduino Library" by **Bogdan Necula** et cliquez sur le bouton "Installer"

### 5) Compilation et flashage de BeCG
1) Téléchargez et décompressez la dernière version des programmes BeCG depuis le site de Github à l'adresse https://github.com/fra589/BeCG
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/be6cfceb-b9f9-4430-9ae8-c83a8ff8c5d7" /></p>
2) Dans l'IDE Arduino, ouvrez le Croquis BeCG.ino (menu "Fichier"->"Ouvrir") puis cliquez sur le menu "Croquis"->"Téléverser", ou bien cliquez sur le bouton : ![image](https://github.com/fra589/BeCG/assets/19529154/94baac87-0060-45bb-b614-8b41fb28ab14)
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/4b23b977-07ca-4faf-a0f6-3f1e66c8d3cf" /></p>

<h2 align="center" style="bold">A la fin de la compilation et du flashage, votre carte Wemos D1 mini est prête à faire fonctionner votre balance BeCG.</h2>


