Pour préciser l'espèce aquatiques de nos patients, nous avons besoin d'une **extension** . 

Nous avons le choix de rendre l'extension **en** **ligne** ou **autonome**.   
  
Les extensions en ligne ne donnent pas lieu à une StructureDefinition distincte et ne peuvent pas être réutilisées dans d'autres profils.   
  
Les extensions autonomes sont à l'opposé : elles ont des StructureDefinitions indépendantes et peuvent être réutilisées.   
  
Pour cet exemple, on va créer une extension autonome. Les extensions sont créées à l'aide du mot clé « contains ». Pour ajouter une extension d'espèce autonome, ajouter la règle suivante après les règles de cardinalité :

|\* extension contains FishSpecies named species 0..1|
| :- |

Cette règle stipule que **l’extension** tableau de la ressource Patient intégrera l'extension **FishSpecies** avec le nom local **species**.
  
Pour définir l'extension **FishSpecies**, il faut ajouter les lignes suivantes à la fin du fichier **FishPatient.fsh** :

|<p>Extension:   FishSpecies</p><p>Id:          fish-species</p><p>Title:       "Fish Species"</p><p>Description: "The species of the fish."</p>|
| :- |
  
On exécute à nouveau SUSHI ( sushi .). Le nombre d'extensions devrait maintenant être 1.


[![precedent.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/left.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/D%C3%A9finition-des-cardinalit%C3%A9s-dans-un-profil)
[![suivant.png](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/right.png)](https://github.com/nizarbs2508/SUSHI-FHIR/wiki/D%C3%A9finition-de-Value-Set-pour-les-esp%C3%A8ces-poissons)