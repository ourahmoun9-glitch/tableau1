# 📊 Analyse des ventes & satisfaction client – Tableau

## 📌 Contexte du projet
Les entreprises accumulent de grandes quantités de données commerciales : ventes, retours, clients, produits et satisfaction client.  
Ce projet vise à exploiter ces données afin de fournir une analyse claire et interactive à l’aide de **Tableau Desktop**.

---

## 🎯 Objectifs
- Importer et connecter plusieurs sources de données
- Nettoyer et préparer les données pour l’analyse
- Créer des hiérarchies et regroupements pertinents
- Produire des visualisations interactives variées
- Construire un dashboard final avec filtres et paramètres
- Utiliser des champs calculés et paramètres dynamiques

---

## 🗂️ Sources de données
- **Achats** : informations sur les commandes et ventes  
- **Personnes** : données clients  
- **Retours** : produits retournés  
- **Évaluations** : satisfaction client par commande  

---

## 🔗 Modélisation des données
- LEFT JOIN : Achats ↔ Évaluations  
- LEFT JOIN : Achats ↔ Retours  
- INNER JOIN : Achats ↔ Personnes  
- Relation logique entre **Achats** et **Évaluations** pour préserver la granularité au niveau commande

Formats par défaut :
- Montant des ventes : monétaire (€)
- Quantité : entier
- Profit : monétaire (€)
- Satisfaction : pourcentage / entier

---

## 🧱 Hiérarchies & regroupements
- **Hiérarchie Produit** : Catégorie → Sous-catégorie → Nom du produit  
- **Hiérarchie Géographique** : Pays → Région → Ville  
- Regroupement des sous-catégories similaires

---

## 📈 Visualisations réalisées
- Carte : ventes par pays / région
- Graphique à bulles : ventes par segment
- Bar chart : ventes par sous-catégorie
- Quantité par hiérarchie produit
- Satisfaction client par commande
- Matrice de graphiques (Segment × Région × Sous-catégorie)
- Graphique miroir (Montant des ventes vs Quantité)
- Graphique à axe double (Ventes vs Quantité)
- Lignes de référence par volet (objectifs)

---

## 🧮 Calculs & paramètres
### Champ calculé simple
- **Taux de profit** = Profit / Montant des ventes

### Champ calculé conditionnel
- Éco-taxe de 5 % appliquée uniquement aux produits technologiques
- Exclusion des produits recyclés (identifiés par leur nom)

### Mesure discrète
- Flag (Vrai/Faux) pour identifier les ventes < 1000 €

### Paramètre dynamique
- Paramètre : **% accroissement profit**
- Calcul du profit ajusté basé sur ce paramètre

---

## 📊 Dashboard final
- Sélection des visualisations les plus pertinentes
- Filtres globaux : Pays, Date, Segment, Quantité
- Paramètres interactifs
- Mise en forme cohérente (titres, couleurs, lisibilité)

---

## 📁 Fichier du projet
- `dashboard-analyse-ventes.twbx`

---

## 🛠️ Outils utilisés
- Tableau Desktop Public
- GitHub (versioning)
- Jira (gestion des tâches)
