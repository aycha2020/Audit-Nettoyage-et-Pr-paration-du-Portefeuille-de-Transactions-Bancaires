#  FinanceCore Data Cleaning Project

##  Objectif

Ce projet a pour objectif de nettoyer, transformer et enrichir un dataset de transactions financières afin de le rendre exploitable pour l’analyse et la prise de décision.

---

##  Dataset

Le dataset contient des informations sur :

* Transactions clients
* Montants et devises
* Scores de crédit
* Produits bancaires
* Agences

---

##  Étapes de nettoyage

### 1. Nettoyage des formats

* Conversion de `montant` (virgule → point)
* Suppression du suffixe `"EUR"` dans `solde_avant`
* Standardisation des textes (`devise`, `segment_client`, `agence`)

### 2. Conversion des types

* Dates → `datetime`
* Montants → `float`
* IDs → `string`

### 3. Gestion des valeurs manquantes

* `score_credit_client` → médiane
* `segment_client`, `agence` → mode

### 4. Suppression des doublons

* Nettoyage des lignes dupliquées

---

##  Détection des anomalies

* Méthode utilisée : **IQR**
* `anomaly_montant` → détection des montants aberrants
* `anomaly_score` → score < 300 ou > 850
* `is_anomaly` → indicateur global

🔹 Les anomalies sont conservées avec un flag pour analyse.

---

##  Enrichissement des données

Création de nouvelles variables :

* `solde_net` → somme des montants par client
* `nb_transactions` → nombre de transactions
* `montant_moyen` → moyenne des montants
* `nb_produits` → diversité des produits
* `is_rejected` → transactions rejetées

---

##  Vérification de cohérence

* Aucune valeur manquante critique
* Types de données corrigés
* Dataset prêt pour analyse

---

##  Output

* 📄 Dataset final : `financecore_clean.csv`
* 📄 Documentation : `DECISIONS.md`

---

##  Technologies utilisées

* Python
* Pandas
* SQL
* Visual Studio Code

---

##  Conclusion

Le dataset a été :

* Nettoyé
* Structuré
* Enrichi

Il est maintenant prêt pour :

* Analyse exploratoire
* Machine Learning
* Reporting

---


