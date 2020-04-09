# Welcome to the Enum-Union-and-Struct wiki!

## Les Enumérations:
 Une énumération se définit à l’aide du mot-clé enum suivi du nom de l’énumération et de ses membres.
* `enum nombre { zero, un ,deux, tois };`
* Ceci traduit la création d'un type dit « énuméré » enum naturel et des constantes dites « énumérées » zero, un, deux, etc.
* A défaut de préciser leur valeur, chaque constante énumérée se voit attribuer la valeur de celle qui la précède augmentée de un, c'est à dire, zero égale par défaut 0 , un est égale à 1 , deux est égale à 2 etc.. 

Il est possible de préciser la valeur de certaines constantes (voire de toutes les constantes) à l’aide d’une affectation.
* `enum nombre {douze = 12, treize, quatorze };`
* Dans ce cas, la règle habituelle s’applique : les constantes sans valeur se voit attribuer celle de la constante précédente augmentée de un et celle dont la valeur est spécifiée sont initialisées avec celle-ci.

## Les Unions:
  Une union, c'est comme une structure, c'est un regroupement d'objet de type différent, mais ne pouvant en stocker qu’un seul à la fois.
  Concernant la définition, elle est identique à celle d’une structure ci ce n’est que le mot-clé `union` est employé en lieu et place de `struct`.
*  `**union **_type_
{
    int entier;
    double flottant;
    void *pointeur;
    char lettre;
};`

  la taille de l’union correspond à la taille du plus grand type stocké à savoir les types void * et double qui font huit 
  octets. Ceci traduit bien l’impossiblité de stocker plusieurs objets à la fois.

  une union s’utilise de la même manière qu’une structure et l’accès aux membres s’effectue à l’aide 
  des opérateurs . et ->.

