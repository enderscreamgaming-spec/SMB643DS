# Bannière 3D Mario Builder 64

Le CIA contient `banner.bnr`, avec le modèle `COMMON` de `banner.cgfx`.
La géométrie provient du fichier 3D Studio `.3ds` fourni ; sa texture et ses normales ont été récupérées depuis le modèle OBJ précédent par correspondance des 50 000 triangles. Le fichier `.3ds` seul ne contenait aucune UV ni texture.

La version HOME Menu contient 6 000 triangles, 5 882 sommets et une texture 256 × 256. Le CGFX pèse 362 600 octets, sous la limite de 524 288 octets. L’OBJ allégé, son MTL et la texture sont inclus ; le modèle original n’a pas été modifié.

Le modèle n’a pas d’animation personnalisée. `preview.png` est un aperçu logiciel du maillage allégé, pas une capture du HOME Menu. Le rendu sur une console physique reste à tester.

Conversion : https://github.com/skyfloogle/pycgfx
Réduction du maillage : https://github.com/zeux/meshoptimizer

Pour recréer le CGFX : installer gltflib et Pillow, puis lancer `python chemin/pycgfx/main.py banner.gltf banner.cgfx`.
Pour créer la bannière : `bannertool makebanner -ci banner.cgfx -a silence.wav -o banner.bnr` avec la piste silencieuse du projet.
Le script `tools/package_native.py` des sources reconstruit le CIA avec ce CGFX.
