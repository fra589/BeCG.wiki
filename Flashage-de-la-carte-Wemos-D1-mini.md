<p align="center">(Procédure fonctionnant sous Microsoft Windows)</p>

Prérequis : Avant de commencer, vous devez avoir correctement installé le driver (disponible ici : https://www.wemos.cc/en/latest/ch340_driver.html) et connecté votre carte Wemos D1 mini.

Le firmware (partie du logiciel gérant le matériel) et l'application (partie gérant l'interface web) de la balance BeCG sont disponible déja compilés et prêt à l'utilisation ici : https://github.com/fra589/BeCG/releases

1) Téléchargez la dernière release disponible des deux éléments : 
  - BeCG.firmware\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
  - BeCG.application\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
2) Téléchargez le logiciel "Flash download tool" ici : https://www.espressif.com/en/support/download/other-tools
  - Décompressez et exécutez le programme décompressé : flash_download_tool_3.9.5.exe
<p align="center"><img align="center" width="80%" src="https://github.com/fra589/BeCG/assets/19529154/341c24c6-96d1-4451-aa8b-ca0675b9e1a0" /></p>

  - Cliquez sur OK.
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/acf730d0-fbc4-40c5-9d17-9a8ff257ff0c" /></p>

   - Cochez la première ligne, puis cliquez sur le bouton ![image](https://github.com/fra589/BeCG/assets/19529154/0a2070db-9ae5-4d9f-b6db-38b3b736e7d8) de la même ligne pour sélectionner le fichier firmware et entres l'adresse = 0x0 dans la case à droite de la ligne,
   - cochez la deuxième ligne et sélectionnez le fichier application et entrez l'adresse 0x200000,
   - en bas de la fenêtre, sélectionnez le port COM sur lequel la carte Wemos D1 mini est conneté ainsi que la vitesse de communication (BAUD) à 921600,
   - enfin, cliquez sur le bouton START : 
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/a66bd473-149f-487a-8ef5-641c438d74a9" /></p>

   - A la fin du téléchargement dans la carte Wemos D1 mini, le programme de flashage affiche "FINISH" en bleu : 
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/16d94fb8-982c-4119-acbf-ea7dbca35241" /></p>

<h2 align="center" style="bold">
Votre carte Wemos D1 mini est prête<br />à faire fonctionner votre balance BeCG.
</h2>









