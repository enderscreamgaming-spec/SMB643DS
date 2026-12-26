# Mario Builder 64 — Old 3DS, version jouable 0.2 — niveaux partageables

Portage natif ARMv6K du dossier fourni, avec rendu Citro3D, éditeur, commandes 3DS, stockage SD et mixage audio logiciel. Cette version est jouable dans Azahar configuré en Old 3DS ; la version précédente a également été confirmée fonctionnelle sur Old 3DS physique par son utilisateur. Cette mise à jour du dossier de niveaux est testée séparément ; le portage reste expérimental.

## Démarrer

1. Copier le contenu du dossier `SD` à la racine de la carte SD.
2. Depuis le Homebrew Launcher, lancer `3ds/MB64/mb64.3dsx`. Autre possibilité sur une console déjà configurée pour les homebrews : installer `cia/MB64.cia` avec votre outil habituel.
3. Au premier lancement, saisir un nom : croix pour déplacer le curseur, A pour taper, START pour confirmer.
4. Choisir `Play`, puis `Parcours 3DS`, pour essayer le niveau fourni. Il contient un escalier, des pièces, une étoile et un Goomba.
5. Pour créer : `Build` → `New Level`. Utiliser le Circle Pad dans les listes. Dans l’éditeur, sélectionner `Save & Test` avec X/R, puis A, pour sauvegarder et contrôler Mario. Le curseur doit être dans un emplacement libre.

Les niveaux se trouvent dans `/3ds/MB64/levels/`. Les préférences sont dans `/3ds/MB64/settings.bin`. Le pack n’inclut aucun profil de test et n’écrase pas les préférences existantes.

## Jouer aux niveaux de la communauté et partager

- Sur la carte SD, placer les fichiers `.mb64` directement dans `3ds/MB64/levels/`, puis relancer le jeu et choisir `Play`. Décompresser les ZIP au préalable. Ce dossier est créé automatiquement s’il manque.
- Pour créer : `Build` → `New Level`. Dans l’éditeur, utiliser `Save & Test` pour enregistrer. Le fichier `NomDuNiveau.mb64` se trouve dans ce même dossier ; quitter le jeu avant de retirer la carte SD, puis copier ce fichier pour le partager.
- Les autres joueurs peuvent placer ce fichier dans leur dossier `levels`, le jouer depuis `Play`, ou l’ouvrir dans l’éditeur depuis `Build`. Le format de sauvegarde Mario Builder 64 est conservé.
- Utiliser des noms de 35 caractères ASCII maximum avant `.mb64` (40 octets avec l’extension). L’extension `.MB64` en majuscules est aussi acceptée. Le menu affiche jusqu’à 251 niveaux. Les sous-dossiers ne sont pas parcourus.
- La compatibilité concerne les niveaux du format MB64 v1.0/v1.1 reconnu par le mod fourni. Les fichiers d’une autre version ou les niveaux nécessitant des modifications du moteur ne sont pas garantis. La vitesse des niveaux très complexes reste dépendante de l’Old 3DS.

Au premier lancement de cette mise à jour, les fichiers de l’ancien dossier `3ds/MB64/Mario Builder 64 Levels/` sont recopiés dans `levels`. Les originaux restent en place et un fichier de même nom déjà présent dans `levels` n’est jamais écrasé. En cas de doublon à conserver, renommer puis copier l’ancien fichier manuellement. Le fichier caché `.legacy-imported` évite de réimporter les anciens niveaux à chaque lancement ; le laisser en place.

Le CIA conserve son identifiant et sa bannière 3D. Installer la mise à jour par-dessus la version précédente, sans effacer les dossiers de la carte SD. Les préférences restent dans `3ds/MB64/settings.bin`.

## Commandes

| 3DS | Fonction |
|---|---|
| Circle Pad | Déplacement de Mario, du curseur ou navigation dans les listes |
| A / B | Saut / attaque ; poser / supprimer dans l’éditeur ; valider / revenir dans les menus |
| L | Gâchette Z N64 : s’accroupir, attaque au sol, rotation d’un bloc |
| R | Gâchette R N64 : caméra ou emplacement suivant de la barre d’outils |
| X | Gâchette L N64 : emplacement précédent de la barre d’outils |
| Croix | Options des blocs et clavier virtuel |
| Y + croix | Boutons C N64 : caméra, hauteur du curseur |
| START | Pause ou boîte à outils ; confirmation du clavier |
| SELECT + START | Quitter l’application |

## Audio

Le moteur génère du PCM stéréo à 32 kHz. Pour la sortie sonore, libctru utilise le firmware DSP personnel de la console, à placer dans `/3ds/dspfirm.cdc`. Il n’est pas inclus dans le pack. Sans ce fichier, le jeu continue avec le message `Audio: DSP firmware unavailable` sur l’écran inférieur.

Le mixage a été vérifié sur un extrait généré à partir des ressources locales : 64 000 échantillons, signal non nul, sans saturation complète. La sortie DSP réelle n’a pas pu être testée, faute de firmware disponible dans l’environnement de test.

## Validation effectuée

- Version 0.2 : import depuis `levels`, chargement en jeu et sauvegarde native du fichier `.mb64` vérifiés dans Azahar ; copie des anciens niveaux, doublons et absence de réimport après suppression testés sur PC.
- Compilation et lien des 144 unités natives, puis génération de 3DSX, CIA et CXI.
- Démarrage du 3DSX et du contenu CXI du CIA dans Azahar 2125.1.2, option New 3DS désactivée.
- Création du profil, menus, création d’un niveau, placement de bloc, sélection de `Save & Test` et sauvegarde `.mb64`.
- Mario en mode jeu : déplacement, saut, chute et retour à l’état immobile sur le sol, confirmés par les positions et les états du moteur.
- Rechargement du niveau sauvegardé depuis `Play`.
- Chargement du parcours de démonstration avec 21 blocs et 9 objets.
- Remplacement des préférences sur la SD émulée ; tests PC du format N64, limites, fichiers tronqués, remplacement de fichiers et énumération des niveaux.

Les performances sur Old 3DS réelle, l’installation via le HOME Menu et l’ensemble des objets, boss, thèmes, niveaux volumineux et fonctionnalités avancées ne sont pas validés. La cible est 400 × 240 à 30 images/s ; ce n’est pas une mesure de performances sur console. L’affichage est monoscopique. Cette version n’est donc pas annoncée comme un portage entièrement terminé ou exempt de bugs.

## Bannière et fichiers

La bannière HOME contient un véritable modèle 3D CGFX, créé depuis le fichier 3D Studio `.3ds` fourni. Les coordonnées de texture et les normales ont été récupérées par correspondance exacte des triangles avec l’OBJ précédent. Le modèle a été réduit de 50 000 à 6 000 triangles, avec une texture 256 × 256, pour tenir dans la limite de 512 Kio du CGFX. La piste sonore est silencieuse. Le modèle est statique, sans animation personnalisée ; sa présentation dépend du HOME Menu. Le modèle OBJ original complet reste dans le pack séparé. L’intégration du CGFX au CIA a été vérifiée par extraction, mais son affichage sur le HOME Menu d’une console physique reste à tester.

Titre homebrew : `000400000FBD6400`. Les versions CIA et 3DSX partagent le même dossier de niveaux.

## Recompiler

L’archive de sources inclut les ressources natives déjà générées dans `build/native-assets`, sans ROM de base. Avec Python 3, devkitARM, libctru, Citro3D, picasso et 3dsxtool installés :

```powershell
python tools/build_native.py
python tools/package_native.py --makerom CHEMIN/makerom.exe --bannertool CHEMIN/bannertool.exe
```

`DEVKITPRO` permet de changer le chemin des outils ; le défaut Windows est `C:/devkitPro`. Les résultats sont dans `build/native/`.

`--incremental` réutilise les objets quand les dépendances et options sont inchangées. `--test-runtime` active uniquement les contrôles scriptés, journaux et captures de validation ; cette option est absente des binaires livrés. Les scripts `native_assets.py` et `native_audio_assets.py` servent à régénérer les données à partir des ressources locales, avec les outils de conversion du projet compilés et les dépendances Python de ces outils installées.

## Origine

Mod : Arthurtilly et Rovertronic, avec les crédits présents dans le jeu. Le rendu 3DS et le mixeur de référence s’appuient sur le code de `mkst/sm64-port`, commit `3f3c01eae67d6e9f3af89bc8073e37a5d153e00f` ; provenance et licence dans `src/pc/`.

Les images, sons et musiques proviennent uniquement du dossier et de la ROM fournis localement. Aucune ROM n’est incluse. Les fichiers d’origine dans Téléchargements n’ont pas été modifiés.
