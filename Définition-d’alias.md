An **Alias** est un moyen de définir un raccourci pour une URL ou un OID.   
Par exemple, dans la définition de l'ensemble de valeurs ci-dessus, nous aurions pu définir un **Alias** pour faciliter le référencement de l'url <http://snomed.info/sct>, comme indiqué ci-dessous.   
Les alias sont classiquement définis en haut du fichier.

On ajoute cette ligne en haut du fichier FishPatient.fsh :

|Alias:   SCT = <http://snomed.info/sct>|
| :- |
  
puis on remplace la dernière ligne de FishSpeciesValueSet par :
  
|\* codes from system SCT where concept is-a #90580008  "Fish (organism)"|
| :- |


[![precedent.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/D%C3%A9finition-de-Value-Set-pour-les-esp%C3%A8ces-poissons)
[![suivant.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/Cr%C3%A9ation-d%E2%80%99une-instance-de-FishPatient)