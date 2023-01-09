Ouvrir la ligne de commande « cmd » et taper :

|$ \_updatePublisher|
| :- |

En tapant cette commande, le téléchargement de la dernière version de l'outil HL7 FHIR IG Publisher dans ./input-cache s’effectue.

Après avoir exécuter cette commande, il faut lancer dans l’étape d’après :

|$ \_genonce|
| :- |

Cela exécutera le générateur HL7 FHIR IG, ce qui peut prendre plusieurs minutes. Une fois l'éditeur terminé, ouvrir le fichier /FishExample/output/index.html pour voir l'IG résultant.

Si on clique sur l'élément résumé des artefacts dans le menu, on verra que l'IG contient deux profils, FishPatient et Veterinarian. Si on regarde chacun d'eux, on remarquera qu'ils ont des différentiels minimes. La seule façon dont ils diffèrent de leur ressource de base est qu'ils nécessitent au moins un nom.

[![precedent.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/Ex%C3%A9cution-de-SUSHI)
[![suivant.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/D%C3%A9finition-des-cardinalit%C3%A9s-dans-un-profil)