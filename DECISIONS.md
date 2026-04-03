#  DECISIONS DE NETTOYAGE - FINANCECORE

## 1. Objectif

Nettoyer et préparer le dataset pour garantir la qualité des analyses et éviter les erreurs.

---

## 2.  Colonnes critiques

Les colonnes suivantes sont essentielles :

* `transaction_id`
* `client_id`
* `date_transaction`
* `montant_eur`

🔹 Décision :

* Suppression des lignes contenant des valeurs manquantes dans ces colonnes.

---

## 3. Conversion des types

🔹 Décisions prises :

* `transaction_id`, `client_id` → convertis en **string**
* `date_transaction` → convertie en **datetime (AAAA-MM-JJ HH:MM:SS)**
* `montant`, `montant_eur`, `solde_avant` → convertis en **float**

🔹 Raison :
Assurer la cohérence et permettre les calculs et analyses.

---

## 4. Nettoyage des données

### Montant

* Remplacement des virgules `,` par `.`
* Conversion en float

###  solde_avant

* Suppression du suffixe `"EUR"`
* Conversion en float

###  Texte

* `devise` → mise en majuscule
* `segment_client` → format standard (capitalize)
* `agence` → suppression des espaces inutiles

---

## 5.  Gestion des valeurs manquantes

* `score_credit_client` → remplacé par la médiane
* `segment_client` → remplacé par le mode
* `agence` → remplacé par le mode

🔹 Raison :
Préserver les données sans perdre trop d’informations.

---

## 6. Détection des anomalies

* `anomaly_montant` → détectée avec la méthode **IQR**
* `anomaly_score` → scores < 300 ou > 850
* `is_anomaly` → combinaison des anomalies

🔹 Décision :

* Les anomalies sont **conservées avec un flag**, pas supprimées.

---

## 7.  Enrichissement des données

* `solde_net` → somme des montants par client
* `nb_transactions` → nombre de transactions
* `montant_moyen` → moyenne des montants
* `nb_produits` → nombre de produits différents

---

## 8.  Gestion des doublons

🔹 Décision :

* Suppression des lignes dupliquées pour éviter les biais.

---

## 9.  Vérification finale

* Aucune valeur manquante dans les colonnes critiques
* Types de données corrects
* Dataset cohérent et exploitable

---

## 10.Export

Le dataset final a été exporté sous :
 `financecore_clean.csv`

---

## Conclusion

Le dataset est maintenant :

* Propre
* Cohérent
* Prêt pour analyse ou modélisation
