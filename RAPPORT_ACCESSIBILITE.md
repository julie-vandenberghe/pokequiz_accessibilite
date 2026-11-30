# Rapport d'accessibilité – PokéQuiz (partie Android)

**Projet :** PokéQuiz (Kotlin Multiplatform / Compose) – partie Android uniquement
**Auteurs :** Clément Szewczyk, Julie Vandenberghe
**Outils :** Android Studio, émulateur Pixel (API 36.1, Google Play), Samsung Galaxy A26, application Accessibility Scanner

---

## 1. Contexte et méthode

Objectif : tester l'application avec les outils d'accessibilité d'Android, puis corriger les problèmes trouvés.

Démarche :
1. Scan de chaque écran (Accueil, Quiz, Pokédex, Fiche, Classement) avec **Accessibility Scanner**.
2. Corrections dans le code.
3. Nouveau scan pour vérifier que plus aucune anomalie n'est détectée sur l'écran.

Les captures Accessibility Scanner (thèmes clair et sombre) sont dans le dossier `captures/` et présentées en section 3.

---

## 2. Problèmes trouvés et corrections

### 2.1 Images (contentDescription)

| Problème | Écran | Correction |
|---|---|---|
| La description de l'image était `img_artwork_png` (nom de fichier) ou **l'URL** de l'image | Tous | Chaque image reçoit une vraie description : « Illustration de Pikachu » |
| Image du quiz non décrite (le nom du Pokémon ne doit pas être révélé) | Quiz | Description : « Silhouette d'un Pokémon mystère » |
| Image redondante avec le texte de la carte | Pokédex | `contentDescription = null` : image **décorative**, ignorée par TalkBack |
| Chaque image avait un `clickable {}` vide (« cliquable » annoncé pour rien) | Tous | Suppression du `clickable` |

```kotlin
// Avant
contentDescription = if (grayscale) url else stringResource(Res.string.pokemon_artwork)
// Après : la description est fournie par l'écran (null = décorative)
contentDescription = contentDescription
```

### 2.2 Titres (heading)

Ajout des Heading (`Modifier.semantics { heading() }`) sur les titres pour permettre la navigation par titres avec TalkBack :
- « Quel est ce Pokémon ? » (Quiz)
- « Bonne réponse ! / Mauvaise réponse » (Résultat)
- « Types » (Fiche Pokémon)

Doublon sur le titre « PokéQuiz » sur l'accueil : apparaissait dans la barre du haut (`TopAppBar`, déjà marquée comme titre par Compose) et dans le grand titre de l'écran. Le Scanner signalait plusieurs éléments avec la même description. Le doublon est marqué décoratif pour que TalkBack ne lise le titre qu'une fois :

```kotlin
Text(
    text = stringResource(Res.string.app_name),
    style = MaterialTheme.typography.displayMedium,
    modifier = Modifier.clearAndSetSemantics {}, // déjà annoncé par la TopAppBar
)
```

### 2.3 Textes lus de façon incorrecte (équivalent de « 24h/24 → 24 heures sur 24 »)

TalkBack lisait mal certains textes. On fournit une version « parlée » avec `semantics { contentDescription = ... }` :

| Texte affiché | Lu par TalkBack |
|---|---|
| `Question 3 / 10` | « Question 3 sur 10 » |
| `N° 25` | « Numéro 25 » |
| `#1` (Classement) | « Rang 1 » |

**Cas du chronomètre :** la première correction donnait au texte « Temps : 1:05 » le libellé « Temps écoulé : 1 min 5 s ». Le Scanner a signalé « texte visible manquant » : le libellé d'accessibilité doit **contenir le texte affiché**, sinon les utilisateurs de commande vocale (qui disent ce qu'ils voient à l'écran) ne peuvent pas cibler l'élément. Le libellé personnalisé a donc été **supprimé** : TalkBack lit directement le texte affiché.

```kotlin
// Avant (première correction)
Text(text = "Temps : 1:05", modifier = Modifier.semantics { contentDescription = elapsedSpoken })
// Après : plus de contentDescription, le texte visible suffit
Text(text = "Temps : 1:05")
```

### 2.4 Feedback non accessible

- **Problème :** le message « Bonne réponse ! » / « Mauvaise réponse » avait `clearAndSetSemantics {}` : TalkBack ne le lisait pas du tout. Un utilisateur aveugle ne savait pas s'il avait trouvé.
- **Correction :** suppression de `clearAndSetSemantics`, ajout de `heading()` et d'une `liveRegion = Polite` pour que le résultat soit annoncé automatiquement.

### 2.5 Formulaires (label + placeholder)

| Champ | Problème | Correction |
|---|---|---|
| Réponse du quiz | Seulement un `placeholder` (disparaît dès qu'on tape, pas de label) | `label` « Nom français » **+** `placeholder` « Ex. : Pikachu » |
| Pseudo | Pas de placeholder, et `supportingText = null` : le message d'erreur n'était **jamais affiché** | Ajout du placeholder et affichage de l'erreur dans `supportingText` |
| Recherche Pokédex | Label déjà présent | Aucun changement |

### 2.6 Zones tactiles trop petites (minimum 48 dp)

| Élément | Problème | Correction |
|---|---|---|
| Switch « Mode expert » | Forcé à 26×16 dp, et le texte à côté n'était pas cliquable | `Row` avec `toggleable(role = Role.Switch)` : toute la ligne est cliquable, Switch en taille normale |
| Lien « Classement » (Accueil) | `Text` cliquable en petite police, padding 2 dp | `TextButton` |
| « Indice » (Quiz) | `Text` cliquable, padding 4 dp | `OutlinedButton` |
| Retour « < » (Fiche, Classement) | Texte « < » lu comme « inférieur à » | Texte « Retour » |
| Flèche « ← » de la barre du haut | Zone de 20 dp, sans description | `IconButton` (48 dp) avec `contentDescription = « Retour »` |

### 2.7 Contrastes (minimum 4,5:1 pour du texte)

| Élément | Avant | Après |
|---|---|---|
| Texte secondaire (`onSurfaceVariant`, thème clair) : `#C9B8BA` sur fond clair | **1,9:1** ❌ | `#4F4446` → **9,1:1** ✅ |
| Message « Bonus +1 » (jaune `#FFCB05` sur blanc) | **1,5:1** ❌ | Couleur du texte standard (`onSurface`) |
| Bandeau « Bonne réponse » (blanc sur vert clair `#8BD48F`) | **1,8:1** ❌ | Vert foncé `#2E7D32` → **5,1:1** ✅ |
| Points gagnés (texte vert clair sur fond clair) | **1,7:1** ❌ | Couleur `onSurface` |
| Bouton « Valider » **désactivé** (champ vide) : couleurs par défaut très pâles | **2,52:1** ❌ (Scanner) | Couleurs désactivées explicites : `disabledContainerColor = surfaceVariant`, `disabledContentColor = onSurfaceVariant` (≈ 9:1 en thème clair) |
| Types Pokémon (électrique, sol, glace…) : texte **blanc** sur couleurs claires (ex. blanc sur électrique **1,5:1**) | ❌ | Texte noir quand la couleur est claire (électrique : **14:1**) |

### 2.8 Autres améliorations

- **Indicateur de chargement** : ajout d'une description « Chargement… » (il n'était pas annoncé).
- **Barres de progression** décoratives (déjà dites par le texte « Question 3 sur 10 ») : ignorées par TalkBack pour éviter le bruit.
- **Cartes du Pokédex** : le texte `carte` écrasait tout le contenu ; maintenant la carte est lue en un bloc : « Numéro 25, Pikachu ».
- **Lignes du classement** : fusionnées en un seul élément lu (rang, pseudo, série, points, temps).
- **Taille de police** : l'en-tête du Pokédex était forcé à `8.sp` ; remplacé par un style du thème (redimensionnable).

---

## 3. Résultats

Nombre de suggestions affichées par Accessibility Scanner pour chaque écran, avant et après les corrections.

| Écran | Avant (thème clair) | Avant (thème sombre) | Après |
|---|---|---|---|
| Accueil | 2 | 1 | 0 |
| Quiz (question) | 4 | – | 0 |
| Quiz (réponse) | 1 | – | 0 |
| Choisir un pseudo | 1 | 1 | 0 |
| Pokédex | 11 | 9 | 0 (2 faux positifs, voir 3.1) |
| Fiche Pokémon | 3 | 1 | 0 |

### Captures avant corrections

**Accueil** (clair puis sombre) : titre en doublon, libellé « 10 questions » à faible contraste.

<img src="captures/accueil_claire.jpg" alt="Accueil clair" width="300">
<img src="captures/accueil_sombre.jpg" alt="Accueil sombre" width="300">

**Quiz – question** : « Temps » sans texte visible dans le libellé, contraste du bouton « Valider », texte jaune « Bonus +1 », libellé du champ.

<img src="captures/question_claire.jpg" alt="Quiz question" width="300">

**Quiz – réponse** : texte « Votre réponse » peu contrasté.

<img src="captures/reponse_claire.jpg" alt="Quiz réponse" width="300">

**Choisir un pseudo** (clair puis sombre) : contraste du bouton « Enregistrer » désactivé.

<img src="captures/resultat_claire.jpg" alt="Pseudo clair" width="300">
<img src="captures/resultat_sombre.jpg" alt="Pseudo sombre" width="300">

**Pokédex** (clair puis sombre) : cartes, champ de recherche et compteur peu contrastés.

<img src="captures/liste_pokemon_claire.jpg" alt="Pokédex clair" width="300">
<img src="captures/liste_pokemon_sombre.jpg" alt="Pokédex sombre" width="300">

**Fiche Pokémon** (clair puis sombre) : numéro et nom anglais peu contrastés, texte blanc sur le type « Grass ».

<img src="captures/detail_pokemon_claire.jpg" alt="Fiche clair" width="300">
<img src="captures/detail_pokemon_sombre.jpg" alt="Fiche sombre" width="300">

### 3.1 Faux positif (Pokédex)

Après corrections, le Scanner signale encore **2 suggestions** sur l'écran Pokédex : il indique que le libellé des deux cartes du bas (encadrées en orange) n'est **pas entièrement visible**. C'est un **faux positif** : ces cartes sont simplement **coupées par le bord de l'écran**, car elles se trouvent dans une liste défilante (`LazyVerticalGrid`) et dépassent de la zone visible. Elles s'affichent en entier dès qu'on fait défiler, et leur libellé est correct (« Numéro 7, Squirtle » par exemple). Il n'y a donc rien à corriger dans le code.

<img src="captures/faux-positif.png" alt="Faux positif Scanner sur le Pokédex" width="300">

---

## 4. Limites et pistes d'amélioration

- Les corrections sont dans le code partagé (`commonMain`) : elles bénéficient aussi à iOS, mais seule la partie Android a été testée ici.
- Le test avec TalkBack reste manuel ; on pourrait ajouter des tests Compose sur les `semantics`.
- Vérifier le rendu avec une taille de police système agrandie.

---

## 5. Conclusion

L'application avait plusieurs défauts d'accessibilité : descriptions d'images inutilisables, résultat du quiz invisible pour TalkBack, zones tactiles trop petites et contrastes insuffisants. Les corrections rendent l'application utilisable avec un lecteur d'écran et plus lisible pour les personnes malvoyantes.
Une repasse sur tous les écrans avec l'application Accessibility Scanner ne détecte plus aucune anomalie hormis le faux positif du Pokédex décrit en 3.1.