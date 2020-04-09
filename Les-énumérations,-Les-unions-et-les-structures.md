# Welcome to the Enum-Union-and-Struct wiki!

## Les Enumérations:
 Une énumération se définit à l’aide du mot-clé enum suivi du nom de l’énumération et de ses membres.
* `enum nombre { zero, un ,deux, tois };`
* Ceci traduit la création d'un type dit « énuméré » enum naturel et des constantes dites « énumérées » zero, un, deux, etc.
* A défaut de préciser leur valeur, chaque constante énumérée se voit attribuer la valeur de celle qui la précède augmentée de un, c'est à dire, zero égale par défaut 0 , un est égale à 1 , deux est égale à 2 etc.. 

Il est possible de préciser la valeur de certaines constantes (voire de toutes les constantes) à l’aide d’une affectation.
* `enum nombre {douze = 12, treize, quatorze };`
* Dans ce cas, la règle habituelle s’applique : les constantes sans valeur se voit attribuer celle de la constante précédente augmentée de un et celle dont la valeur est spécifiée sont initialisées avec celle-ci.

