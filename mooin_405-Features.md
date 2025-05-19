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

* Insofern die Moodle Instanz Boost Union auch als Plattform-Design verwendet, können Features wie z.Bsp.  Fußzeileninformationen, Infobanner von boost_union verwendet werden. 

## Anzeigen und Ausblenden von mooin-Features  
Das Kursformat mooin kann an die Bedürfnisse der Moodle Instanz angepasst werden, indem verschiedene Elemente auf Kursebene oder sogar direkt auf Systemebene ausgeblendet werden können. Folgende Komponenten sind davon betroffen:

![feature1-marked](https://github.com/user-attachments/assets/6df803d7-34c4-474a-ae3f-8d209d71e9ec)
![feature2-marked](https://github.com/user-attachments/assets/74ac21a1-8bb7-4176-b93f-7455ee403f55)
    *Abbildung: mooin-Elemente (umrahmt), die konfiguriert werden können: mooin-Kacheln Badge-Kachel (3), Zertifikate-Kachel (4), im Community-Bereich die letzter Beitrag-Kachel (6) und die Teilnehmenden-Kachel (7) und die entsrpechenden Links von (3-7) als Link im Kursindex (1)*  

### Systemweite Optionen
In den globalen Settings können die Elemente **für alle Kurse bereitgestellt oder ausgeblendet** werden. 
![globale-settings1](https://github.com/user-attachments/assets/a5ccecdd-d54d-41d6-9e4d-70986202597f)


<img width="600" alt="image" src="https://github.com/user-attachments/assets/1bc0260f-4a45-4de9-a4dd-8840b08c209e" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/43e53773-3b89-4a4c-9e1e-18affac62354" />


### Lokale Optionen in den Kurssettings
* in den Kurssettings können **alle 7 Elemente bereitgestellt oder ausgeblendet** werden, sofern sie global verfügbar sind
![coursesettings](https://github.com/user-attachments/assets/07f61706-d551-44c0-8c15-f9dadee30987)

## Prefix für Kapitel und Lektionen ein- und ausblenden
* in den Kurssettings können die Prefixe für Kapitel und Lektionen ein- und ausgeblendet werden
![chapternbr](https://github.com/user-attachments/assets/6f3598f2-a753-4e6c-bcbe-e4df5714b9ae)
![ausblenden](https://github.com/user-attachments/assets/d6817f2d-15e7-4aa7-8db9-4eda9d4e7204)

## Rollenbedingte Sichtbarkeit der Teilnehmenden-Liste auf der Kursstartseite
* abhängig davon, ob die Moodle-Rolle die Berechtigung **moodle/course:viewparticipants** besitzt oder nicht, wird die Teilnehmenden-Liste angezeigt oder durch eine Default-Grafik mit Angabe der Teilnehmenden-Zahl ersetzt
![has](https://github.com/user-attachments/assets/16556f1f-00c0-47fa-b320-4f3b5d65ed4e) ![not](https://github.com/user-attachments/assets/9b7aba6a-3c15-488c-8c95-05b05d7c11ac)



