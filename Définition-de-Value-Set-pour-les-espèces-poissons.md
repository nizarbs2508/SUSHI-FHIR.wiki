L'extension « FishSpecies » ne fait pas encore tout à fait son travail, car nous n'avons pas spécifié le type de valeurs qu'elle pourrait accepter. Pour ajouter ces informations, entrez ces lignes après la description de FishSpecies :

|<p>\* value[x] only CodeableConcept</p><p>\* valueCodeableConcept from FishSpeciesValueSet (extensible)</p><p></p>|
| :- |

La première règle limite la valeur [x] (un élément intégré de chaque extension FHIR) à un « CodeableConcept » utilisant le mot clé **only**.   
  
La seconde le lie à un ensemble de valeurs (encore à définir) à l'aide du mot clé **from**. La force de liaison sera extensible, ce qui signifie que les codes de « FishSpeciesValueSet » doivent être utilisés sauf lorsqu'il manque une espèce de poisson spécifique dans l'ensemble de valeurs.
  
Pour définir « FishSpeciesValueSet », on ajoute les lignes suivantes au même fichier :

|<p>ValueSet:    FishSpeciesValueSet</p><p>Title:       "Fish Species Value Set"</p><p>Id:          fish-species-value-set</p><p>Description: "Codes describing various species of fish, taken from SNOMED-CT."</p><p>\* codes from system http://snomed.info/sct where concept is-a SCT#90580008  "Fish (organism)"</p><p></p>|
| :- |
  
Il faut après exécuter à nouveau SUSHI. Le nombre de ValueSets devrait maintenant être 1.   
Générer l'IG en exécutant **\_genonce** à nouveau.    
Il faut au final ouvrir le fichier **/FishExample/output/index.html** pour voir l'IG résultant.

[![precedent.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/Cr%C3%A9ation-d%E2%80%99extension-pour-FishPatient)
[![suivant.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/D%C3%A9finition-d%E2%80%99alias)
