Après l’installation de SUSHI et un squelette de projet FSH, on ouvre une fenêtre en ligne de commande « cmd » et on accède au répertoire FishExample . On Exécute après SUSHI sur ces fichiers FSH en exécutant :

|$ sushi .|
| :- |

L'exécution de SUSHI va créer le répertoire **FishExample/fsh-generated** et le remplira avec les fichiers nécessaires pour créer l'IG à l'aide de l'outil HL7 FHIR IG Publisher.

Lors de l'exécution de SUSHI, il y aura une série de messages d'information. Une fois SUSHI terminé, une sortie récapitulative semblable à celle-ci apparaîtra :


![](https://github.com/nizarbs2508/SUSHI-FHIR/blob/main/images/Image2.png)



Les fichiers générés par SUSHI se trouvent dans le répertoire FishExample/fsh-generated . Il faut vérifier aussi que le sous-répertoire FishExample/fsh-generated/resources contient deux StructureDefinitions générées et une ImplementationGuide générée.