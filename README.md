# read_me_gemini

# Guide d'Utilisation - Générateur de Fiches Produit

## 1. Introduction
Cet outil, intégré à Google Sheets, automatise la rédaction de fiches produit en utilisant l'intelligence artificielle de Google (Gemini). Il lit les données techniques depuis un onglet "INPUT", génère le contenu marketing, le valide, et l'écrit dans un onglet "OUTPUT".

---

## 2. Prérequis INDISPENSABLE : La Clé API
Pour que le script fonctionne, il doit connaître votre clé d'accès à l'API Gemini.

1.  Dans le menu de Google Sheets, allez dans **Extensions > Apps Script**.
2.  Dans l'éditeur de script, cliquez sur l'icône **Paramètres du projet** (⚙️) sur la gauche.
3.  Faites défiler vers le bas jusqu'à la section **Propriétés du script**.
4.  Cliquez sur **Ajouter une propriété de script**.
    * Dans le champ **Propriété**, entrez `GEMINI_API_KEY`.
    * Dans le champ **Valeur**, collez votre clé API.
5.  Cliquez sur **Enregistrer les propriétés du script**.

---

## 3. Guide d'Utilisation Pas à Pas

### Étape 1 : Préparer l'onglet "INPUT"
Remplissez l'onglet `INPUT` avec toutes les données sources de vos produits, une ligne par produit.

### Étape 2 : Créer l'onglet de travail "OUTPUT"
Dans le menu de la feuille de calcul, allez dans **🤖 Générateur Fiches Produit > 1. Préparer l'onglet OUTPUT**.
Cela va créer une copie de votre onglet `INPUT` nommée `OUTPUT_` suivie de la date et de l'heure. C'est sur cet onglet que les modifications seront écrites.

### Étape 3 : Lancer la Génération
Vous avez deux options :
* **Pour tester une seule ligne** : Sélectionnez une cellule dans la ligne que vous voulez tester (ex: A5), puis cliquez sur **🤖 > 2. Générer (ligne active)**.
* **Pour traiter plusieurs lignes** : Sélectionnez une cellule dans la première ligne à traiter (ex: A5), puis cliquez sur **🤖 > 3. Lancer la génération de tout l'onglet...**. Le processus se lancera en arrière-plan et traitera toutes les lignes jusqu'à la fin, avec une pause de quelques minutes entre chaque ligne.

### Étape 4 : Suivre et Arrêter le processus
* **Suivi** : L'onglet **LOGS** est créé automatiquement. Il vous permet de suivre en direct chaque étape du processus pour chaque ligne.
* **Arrêt** : Pour stopper un traitement en masse, cliquez sur **🤖 > 🛑 Arrêter le processus de génération en cours**. Le script terminera la ligne actuelle puis s'arrêtera.

---

## 4. Personnalisation du Script (Pour les utilisateurs avancés)

Vous pouvez facilement ajuster certains paramètres du script sans toucher au code complexe. Allez dans **Extensions > Apps Script** pour ouvrir l'éditeur.

⚠️ **Attention** : Ne modifiez que les sections explicitement marquées comme "CONFIGURATION".

### A. Modifier les Instructions de l'IA
La variable `DIGEST_INSTRUCTIONS` (tout en haut du script) est le "cerveau" de l'IA. C'est ici que vous pouvez modifier le style d'écriture, les règles, le ton, etc.

Bien sûr, voici cette section du `README.md` avec une mise en forme Markdown propre et claire.

-----

### B. Modifier les Limites de Caractères

Pour ajuster les longueurs maximales autorisées pour chaque champ (en nombre de caractères, espaces inclus), modifiez l'objet **`this.rules`** qui se trouve dans la classe `ValidationAndRetryService`.

```javascript
// Dans la classe ValidationAndRetryService...
this.rules = {
  'libelle_web': 80,
  'concu_pour': 160,
  'accroche_web': 200,
  'avantage_description': 80,
  'info_technique_paragraphe': 500,
};
```

-----

### C. Modifier les Colonnes à Ignorer

Pour contrôler quelles colonnes de votre onglet `INPUT` sont ignorées et ne sont **pas** envoyées à l'IA, modifiez la liste **`headersToExclude`** dans la classe `ProductData`.

*Assurez-vous que le nom de la colonne dans cette liste est exactement le même que dans l'en-tête de votre Google Sheet.*

```javascript
// Dans la classe ProductData...
const headersToExclude = [
  "Super model",
  "Code model",
  "30",
  "50",
  "Autres couleurs\n( Sélection multiple OK)"
  // ... etc.
];
```
