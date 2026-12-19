# Dyson Sphere Modeler

Planificateur indépendant et gratuit pour Dyson Sphere Program, sous Windows 11 x64. Choisissez un objectif de production et obtenez les besoins en ressources, le nombre de machines à poser et le débit réalisable.

## Télécharger et démarrer

**[Télécharger gratuitement la version Windows 11 x64 (65 Mio)](https://github.com/Cleobullet/dyson-sphere-modeler/releases/download/v1.1.0/Dyson-Sphere-Modeler-1.1.0-win-x64.zip)** · [Toutes les versions](https://github.com/Cleobullet/dyson-sphere-modeler/releases)

Dans **Releases**, ouvrez la dernière version et téléchargez **Dyson-Sphere-Modeler-1.1.0-win-x64.zip** dans la liste des fichiers. Les archives « Source code » créées par GitHub ne contiennent pas le logiciel installé.

Extrayez tout le ZIP et lancez **Dyson Sphere Modeler.exe** en gardant le dossier **ui** à côté. Le programme utilise [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Le logiciel est fourni sans signature numérique. Comparez le résultat de la commande suivante avec le fichier .sha256 de la version.

~~~powershell
Get-FileHash .\Dyson-Sphere-Modeler-1.1.0-win-x64.zip -Algorithm SHA256
~~~

![Plan de production de matrices électromagnétiques](apercu.png)

## Électricité et recherche · Version 1.1.0

Dans **Électricité**, ajoutez une centrale thermique au charbon. Indiquez **10,8 MW** puis cliquez sur **Dimensionner la chaîne**. Le modèle calcule 5 centrales et 300 charbons/min. Pour dimensionner un générateur sur le déficit actuel, utilisez **Couvrir le besoin du réseau**. Le bilan ne simule ni les coupures ni le cycle jour/nuit. Il exclut les transports et les sources abstraites.

![Production électrique à partir de charbon](electricite.png)

Dans **Recherche**, cherchez « matrice électromagnétique » ou un nom de technologie en anglais. Choisissez parmi 108 technologies et 199 améliorations. La cible en H/s détermine les débits de matrices et les laboratoires. Les calculs représentent un rythme continu, sans durée totale de déblocage ni prérequis.

Avant une mise à jour, exportez vos plans au format JSON. Les nouveaux blocs nécessitent la version 1.1.0 ou ultérieure.

## Premier plan

Ajoutez un objectif de 60 matrices électromagnétiques par minute puis choisissez **Compléter et calculer**. Pour rechercher la limite de votre usine, réglez une source sur un débit fixe puis effacez le débit de l’objectif. Appuyez sur F1 pour afficher les raccourcis.

Les plans sont mémorisés localement. Exportez-les en JSON pour les conserver. Les calculs utilisent des recettes de base et ne simulent ni les convoyeurs ni la prolifération. Les débits sont des estimations.

## Crédits et confidentialité

Projet communautaire sans affiliation officielle avec le studio ou l’éditeur du jeu. Les pictogrammes de cette édition sont propres au projet. Les données de calcul proviennent de [FactorioLab](https://github.com/factoriolab/factoriolab) et le solveur de [javascript-lp-solver](https://github.com/JWally/jsLPSolver). Voir les [conditions et crédits](Conditions.txt) et la [notice de confidentialité](Confidentialite.txt). Le ZIP contient les licences des composants distribués.
Projet personnel gratuit de Cleobullet. Voir les [mentions de publication](Mentions.txt).


