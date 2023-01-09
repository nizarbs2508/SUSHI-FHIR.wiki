FHIR est conçu pour être utilisé aussi bien en médecine vétérinaire qu'humaine. Pour un patient non humain, il faut enregistrer l'espèce. Les patients de ce tutoriel seront d’espèces poissons.

Étant donné que les poissons ne se marient pas légalement (bien que certaines espèces créent des liens de couple) et qu'ils ne communiquent pas dans un language humain, la première chose que nous ferons dans le profil FishPatient est d'éliminer ces éléments.   
  
Pour ce faire, il faut ouvrir le fichier FishPatient.fsh dans l’éditeur de texte et ajouter les règles suivantes après la dernière ligne non vide du fichier :

|<p>\* maritalStatus 0..0</p><p>\* communication 0..0</p>|
| :- |
  
- Les règles commencent par \*. FSH exprime la cardinalité comme, {min}..{max}, identique à FHIR.

[![precedent.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/G%C3%A9n%C3%A9ration-de-l%E2%80%99IG)
[![suivant.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/Cr%C3%A9ation-d%E2%80%99extension-pour-FishPatient)