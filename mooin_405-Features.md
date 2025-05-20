Folgende neunen Features sind im Kursformat Mooin in der Version 405 verfügbar.
1. Moodle 4.5 Kompatibilität
2. [Systemweite Farbschemen](#systemweite-farbschemen-für-das-kursformat-verwenden)
3. [Nutzung von Boost Union Theme Features](#mooin_405-theme-ist-nun-ein-childtheme-vom-theme-boost_union)
4. [Anzeigen und Ausblenden von mooin-Features](#anzeigen-und-ausblenden-von-mooin-features)
    * einzelne Kacheln
    * einzelne Links
    * Fortschrittsbalken
    * News
    * Kapitel- und Lektionprefixes

5. [Rollenbedingte Sichtbarkeit der Teilnehmenden-Liste auf der Kursstartseite](#rollenbedingte-sichtbarkeit-der-teilnehmenden-liste-auf-der-kursstartseite)

## Systemweite Farbschemen für das Kursformat verwenden

Folgende voreingestellte Farbpaletten sind wählbar: 

| Palette          | Beispiel                                                                 |
|------------------|--------------------------------------------------------------------------|
| mooin classic    | <img src="https://github.com/user-attachments/assets/ab6cdfa7-c4ed-4809-b1db-9069cd2136b9" width="600px" /> |
| green            | <img src="https://github.com/user-attachments/assets/580b02cf-79f7-40b4-8e01-910636ecd5b7" width="600px" /> |
| blue             | <img src="https://github.com/user-attachments/assets/24204e83-0afc-4440-9206-a52842dd108a" width="600px" /> |
| pastell blue     | <img src="https://github.com/user-attachments/assets/6669acad-d0ca-4dbd-b5ae-b90f1a679d34" width="600px" /> |

Unter den Settings zum theme mooin_405 unter der URL **/admin/settings.php?section=themesettingmooin4** sind globale Farbeistellungen für das mooin Kursformat einstellbar, neben den voreingestellten Farbpaletten besteht die Möglichkeit, sich eine eigene (Custom) zu erstellen.

![colormenu](https://github.com/user-attachments/assets/70fea0a2-f68c-4531-b4e6-2804259e3514)

## mooin_405 theme ist nun ein Childtheme vom theme boost_union
Insofern die Moodle Instanz Boost Union auch als Plattform-Design verwendet, können Features wie z.Bsp.:  
* Anzeigen oder Verbergen von Fußzeileninformationen
* Hinzufügen von Infobannern
* Verbergen von Knoten in der Primärnavigation
* und viele mehr 

verwendet werden. 
<img width="674" alt="image" src="https://github.com/user-attachments/assets/c8ccd6c3-a24f-4e3c-a6d3-b220aa7b82e1" />

## Anzeigen und Ausblenden von mooin-Features  
Das Kursformat mooin kann an die Bedürfnisse der Moodle Instanz angepasst werden, indem verschiedene Elemente auf Kursebene oder sogar direkt auf Systemebene ausgeblendet werden können. Folgende Komponenten sind davon betroffen:

![feature1-marked](https://github.com/user-attachments/assets/6df803d7-34c4-474a-ae3f-8d209d71e9ec)
![feature2-marked](https://github.com/user-attachments/assets/74ac21a1-8bb7-4176-b93f-7455ee403f55)
![ausblenden](https://github.com/user-attachments/assets/d6817f2d-15e7-4aa7-8db9-4eda9d4e7204)
    *Abbildung: mooin-Elemente (umrahmt), die konfiguriert werden können: mooin-Kacheln Badge-Kachel (3), Zertifikate-Kachel (4), im Community-Bereich die letzter Beitrag-Kachel (6) die Teilnehmenden-Kachel (7) zusätzlich die entsprechenden Links von (3-7) im Kursindex (1) als auch die Kapitel- und Lektionprefixes*  

* In den globalen Settings können die Elemente (3-7) **für alle Kurse bereitgestellt oder ausgeblendet** werden. 
![globale-settings1](https://github.com/user-attachments/assets/a5ccecdd-d54d-41d6-9e4d-70986202597f)

* in den Kurssettings können **alle Elemente bereitgestellt oder ausgeblendet** werden, sofern sie global verfügbar sind.
![image](https://github.com/user-attachments/assets/34b1238a-4291-4b80-916b-ef42ce3b8458)

## Rollenbedingte Sichtbarkeit der Teilnehmenden-Liste auf der Kursstartseite
Nicht alle Moodle Instanzen werden von einer geschlossenen Gruppe an Teilnehmenden genutzt. Es gibt somit den Bedarf, dass Teilnehmenden nichr ohne weiteres sichtbar sein dürfen. Abhängig davon, ob die Moodle-Rolle die Berechtigung **moodle/course:viewparticipants** besitzt oder nicht, wird die Teilnehmenden-Liste angezeigt oder durch eine Default-Grafik mit Angabe der Teilnehmenden-Anzahl ersetzt
| *mit Berechtigung*                                                                | *ohne Berechtigung*                                                                |
|-------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| ![has](https://github.com/user-attachments/assets/16556f1f-00c0-47fa-b320-4f3b5d65ed4e) | ![not](https://github.com/user-attachments/assets/9b7aba6a-3c15-488c-8c95-05b05d7c11ac) |




