# Guide d'utilisation — MatériauxCost BOM

**MatériauxCost BOM** est un calculateur de coûts et de nomenclature (BOM) conçu pour chiffrer rapidement vos projets de menuiserie et d'ébénisterie (bois massif, panneaux, quincaillerie et autres matériaux).

---

## 1. Démarrage rapide

1. Ouvrez le fichier HTML **`mat_riauxcost_bom_ui_stable_import_pdf-v9.html`** dans votre navigateur (Chrome, Edge, Firefox, Safari).
2. Aucune installation ni connexion serveur n'est nécessaire : toutes vos données (catalogue, liste de débit, paramètres et paliers bois brut) sont **sauvegardées automatiquement** dans le navigateur (`localStorage`).

---

## 2. Barre supérieure & Onglets

* **Bois brut** : ouvre la table de conversion **Épaisseur finie → Épaisseur brute** pour le bois massif.
* **Importer PDF / Texte** : permet d'importer automatiquement une nomenclature depuis un fichier PDF ou par copier-coller.
* **Imprimer / PDF** : génère une mise en page épurée prête à être imprimée ou enregistrée en PDF.
* **Onglet `Liste & Calcul`** : espace principal pour gérer le devis, les pièces et le récapitulatif financier.
* **Onglet `Catalogue de matériaux`** : base de données de vos matériaux, prix unitaires HT, unités et pourcentages de perte.

---

## 3. Ajouter et modifier des lignes dans la liste

### Ajouter une ligne manuellement

Dans la section **« + Ajouter une ligne à la liste »** :

1. Saisissez le **Nom de la pièce** (ex. `montant gauche`).
2. Choisissez le **Matériau** dans la liste déroulante.
3. Renseignez la **Quantité** et le **% Perte** (pré-rempli selon le catalogue).
4. Selon la catégorie du matériau :
   * **Bois massif** : saisissez Longueur, Largeur et **Ép. finie (mm)**. L'**Ép. brute (mm)** est sélectionnée automatiquement (et reste modifiable) pour calculer le volume en $\text{m}^3$.
   * **Panneau** : saisissez Longueur et Largeur (mm) pour calculer la surface en $\text{m}^2$.
   * **Quincaillerie / Autre** : le calcul se fait à l'unité (`pièce`, `ml`, `kg`, etc.).
5. Cliquez sur **« + Ajouter une ligne »**.

> **Fusion automatique** : si vous ajoutez un matériau déjà présent dans la liste avec le même **% Perte**, les quantités sont additionnées et les descriptions des pièces sont concaténées (`|`).

### Modifier une ligne existante

Dans le tableau **« Lignes de la liste »** :

* **Changer de matériau** : utilisez directement la liste déroulante sur la ligne. Le prix unitaire HT, l'unité et le % de perte sont mis à jour instantanément.
* **Éditer le matériau** : cliquez sur le bouton **`Éditer`** à droite du menu déroulant pour ouvrir directement ce matériau dans l'onglet **Catalogue de matériaux** (prix, nom, unité, perte).
* **Ajuster la quantité ou la perte** : modifiez les champs **Qté nette** ou **% Perte** directement dans le tableau.
* **Supprimer une ligne** : cliquez sur **`✕`**.

---

## 4. Table Bois brut (Fini → Brut)

Pour le **bois massif**, l'application convertit automatiquement l'épaisseur finie (en mm) vers l'épaisseur brute d'achat (en mm) selon les paliers standards suivants :

| Épaisseur brute | Épaisseur finie correspondante |
| :--- | :--- |
| **18 mm** | $\le 14\text{ mm}$ (\~14 mm fini) |
| **27 mm** | $\le 24\text{ mm}$ (\~22–24 mm fini) |
| **34 mm** | $\le 32\text{ mm}$ (\~32 mm fini) |
| **41 mm** | $\le 37\text{ mm}$ (\~37 mm fini) |
| **54 mm** | $\le 50\text{ mm}$ (\~50 mm fini) |
| **65 mm** | $\le 60\text{ mm}$ (\~60 mm fini) |
| **80 mm** | $> 60\text{ mm}$ (\~75 mm fini) |

Vous pouvez ajouter, modifier ou réinitialiser ces paliers à tout moment via le bouton **Bois brut**.

---

## 5. Importer une nomenclature (PDF ou Texte)

Cliquez sur **« Imprimer / PDF »** → non, sur **« Importer PDF / Texte »** :

1. **Choisir un fichier PDF** : extrait le texte de votre plan ou fiche de débit.
2. **Voir / Coller le texte brut** : collez directement un tableau ou des lignes copiées depuis Excel / CAO, puis cliquez sur **Analyser le texte**.
3. **Exemple Table de chevet** : charge un exemple prêt à l'emploi pour tester l'import.

### Règles de détection automatique

* Détecte `NOM`, `QTÉ`, `LONGUEUR`, `LARGEUR`, `ÉPAISSEUR`, `MATIÈRE`.
* Ignore automatiquement les informations de **cartouche** et de **repères** (page, auteur, date, A3, etc.).
* **Domino** : utilise le **nom de la pièce** comme matière.
* **Biscuit / Lamello** : regroupés automatiquement sous la matière **`Lamello`**.
* Dans l'aperçu, vous pouvez corriger chaque ligne, changer de catégorie ou créer un nouveau matériau à la volée (`+ Nouveau matériau…`) avant de cliquer sur **« Valider et intégrer au devis »**.

---

## 6. Récapitulatif financier

Dans le panneau de droite :

* **Coût net** : total des matériaux avant pertes/chutes.
* **Pertes / chutes** : surcoût calculé selon le `% Perte` de chaque ligne.
* **Matériaux HT** : coût net + pertes.
* **Main-d'œuvre (HT)** : montant forfaitaire à saisir.
* **Marge (%)** : appliquée sur `Matériaux HT + Main-d'œuvre HT`.
* **TVA (%)** : appliquée sur le `Total HT` (20 % par défaut).
* **Total TTC** : montant final du devis.

---

## 7. Gérer le Catalogue de matériaux

Dans l'onglet **Catalogue de matériaux** :

* **Ajouter / Modifier** : renseignez le nom, la catégorie, l'unité, le prix HT et le % de perte par défaut.
* **Rechercher / Filtrer** : filtrez par nom ou par catégorie (`Bois massif`, `Panneau`, `Quincaillerie`, `Autre`).
* **Exporter CSV** : télécharge le catalogue au format tableur (`;`, UTF-8).
* **Exporter JSON / Importer JSON** : sauvegardez votre catalogue sur votre ordinateur ou transférez-le vers un autre navigateur.
* **Réinitialiser** : restaure le catalogue par défaut.

---

## 8. Conseils & Bonnes pratiques

* Pensez à **exporter votre catalogue en JSON** régulièrement si vous personnalisez beaucoup vos prix, afin de garder une sauvegarde hors navigateur.
* Pour un export PDF propre de votre devis, renseignez d'abord le **Nom du projet / devis**, puis cliquez sur **Imprimer / PDF** et choisissez *Enregistrer au format PDF*.
