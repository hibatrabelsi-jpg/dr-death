# 🔍 Dr Death — Analyse des meurtres de Harold Shipman avec Power BI

## 📌 Contexte du projet

Harold Shipman était un médecin généraliste exerçant à Hyde, dans le Grand Manchester (Angleterre). Derrière une façade de praticien respecté se cachait l'un des tueurs en série les plus prolifiques de l'histoire. Entre 1975 et 1998, il a assassiné au moins **215 patients**, majoritairement des personnes âgées, en leur injectant des surdoses massives d'opiacés.

Les soupçons ont émergé lorsqu'il a commis l'erreur de falsifier le testament d'une de ses victimes. Une analyse de son ordinateur a révélé qu'il modifiait rétrospectivement les dossiers médicaux pour faire paraître ses victimes plus malades qu'elles ne l'étaient réellement — sans savoir que chaque modification était horodatée. Jugé en 1999, il a été déclaré coupable de 15 meurtres et condamné à la prison à vie. L'enquête publique qui a suivi a confirmé 215 victimes au total.

### ❓ Problématique

> **Quels types de personnes Harold Shipman a-t-il assassinées, et quand sont-elles mortes ?**

Pour répondre à cette question, ce projet s'appuie sur deux datasets et un Dashboard interactif réalisé avec Microsoft Power BI.

---

## 📊 Veille sur Microsoft Power BI

### Qu'est-ce que Power BI ?

Power BI est une suite d'outils de **Business Intelligence (BI)** développée par Microsoft, lancée en 2013. Elle permet de se connecter à des sources de données variées, de les transformer, de les modéliser et de les visualiser sous forme de rapports et dashboards interactifs.

Power BI s'adresse aussi bien aux analystes de données qu'aux décideurs métier, avec une interface no-code/low-code accessible aux non-développeurs.

L'écosystème Power BI comprend trois composants principaux :

| Composant | Description |
|-----------|-------------|
| **Power BI Desktop** | Application Windows pour créer des rapports et modèles de données |
| **Power BI Service** | Version cloud (app.powerbi.com) pour partager et collaborer |
| **Power BI Mobile** | Application iOS/Android pour consulter les rapports en mobilité |

---

### Qu'est-ce qu'un Dashboard ?

Un **Dashboard** (ou tableau de bord) est une page unique regroupant plusieurs visualisations (graphiques, cartes, KPIs, tableaux) qui permettent de suivre des indicateurs clés en un seul coup d'œil.

Contrairement à un rapport (qui peut contenir plusieurs pages détaillées), le dashboard est conçu pour :
- Offrir une vue synthétique et immédiate des données
- Permettre l'interactivité (filtres, segments, drill-down)
- Être accessible à des profils non techniques

---

### ✅ Avantages de Power BI

- **Connectivité étendue** : compatible avec des centaines de sources de données (Excel, SQL, APIs, cloud, etc.)
- **Interface intuitive** : prise en main rapide grâce au glisser-déposer
- **Mise à jour automatique** : les données peuvent se rafraîchir en temps réel ou selon un planning
- **Intégration Microsoft** : s'intègre nativement avec Excel, Teams, Azure, SharePoint
- **Puissance analytique** : langage DAX pour des calculs avancés, Power Query pour la transformation des données
- **Collaboration** : partage facile via Power BI Service
- **Tarification** : version gratuite disponible (Power BI Desktop)

---

### ❌ Inconvénients de Power BI

- **Windows uniquement** : Power BI Desktop ne fonctionne pas nativement sur macOS
- **Courbe d'apprentissage** : le langage DAX et Power Query demandent du temps pour être maîtrisés
- **Coût** : la version Pro (partage avancé) coûte environ 9,99 €/mois par utilisateur
- **Performances** : peut être lent sur de très grands volumes de données sans optimisation
- **Dépendance Microsoft** : peu adapté aux environnements non-Microsoft
- **Limites du Service gratuit** : partage restreint sans licence Pro ou Premium

---

### ⚙️ Fonctionnalités principales

| Fonctionnalité | Description |
|----------------|-------------|
| **Power Query** | Outil d'import et de transformation des données (ETL) |
| **Modélisation de données** | Création de relations entre tables, gestion du modèle en étoile |
| **DAX** | Langage de formules pour créer des mesures et colonnes calculées |
| **Visualisations** | Large bibliothèque de graphiques natifs + visuels personnalisés |
| **Segments (Slicers)** | Filtres interactifs pour explorer les données |
| **Drill-down** | Navigation dans les données du plus général au plus détaillé |
| **Q&A** | Interrogation des données en langage naturel |
| **Actualisation planifiée** | Mise à jour automatique des données dans le Service |
| **RLS** | Row-Level Security : contrôle d'accès aux données par utilisateur |

---

### 🔌 Sources de données compatibles

Power BI peut se connecter à une très grande variété de sources :

**Fichiers locaux**
- Excel (.xlsx), CSV, XML, JSON, PDF

**Bases de données**
- SQL Server, MySQL, PostgreSQL, Oracle, SAP HANA

**Services cloud**
- Azure (Data Lake, SQL, Blob Storage), Google Analytics, Salesforce, SharePoint

**APIs et web**
- Connecteurs web, OData, REST APIs

**Autres**
- Hadoop, Spark, R/Python scripts, connecteurs certifiés tiers (plus de 200 disponibles)

---

### 📈 Types de visualisations disponibles

| Catégorie | Exemples |
|-----------|----------|
| **Comparaison** | Histogramme, graphique en barres groupées |
| **Évolution temporelle** | Courbe, graphique en aires |
| **Proportion** | Camembert (pie chart), anneau (donut) |
| **Distribution** | Nuage de points (scatter plot), boîte à moustaches |
| **Géographie** | Carte choroplèthe, carte à bulles |
| **Hiérarchie** | Treemap, graphique en entonnoir |
| **Synthèse** | Carte KPI, jauge (gauge) |
| **Tableau** | Table, matrice (tableau croisé) |
| **Avancé** | Graphique en cascade (waterfall), ruban (ribbon chart) |

---

## 📂 Données utilisées

### 1. `shipman-confirmed-victims.csv`
Données des victimes confirmées de Harold Shipman :
- Nom de la victime
- Date de décès
- Âge au moment du décès
- Genre
- Lieu du décès

### 2. `shipman-times-comparison.csv`
Données comparatives des horaires de décès :
- Heure à laquelle les patients de Shipman sont décédés
- Heure à laquelle les patients d'autres médecins généralistes locaux sont décédés

---

## 🧹 Nettoyage des données (Power Query)

Étapes réalisées dans Power Query :
1. Vérification du format de chaque colonne (dates, âges, texte)
2. Identification et suppression des valeurs manquantes (null/vide)
3. Vérification des doublons éventuels
4. Validation des types de données détectés automatiquement par Power BI
5. Sauvegarde des modifications avant retour à la vue Rapport

---

## 📊 Analyse et visualisations

Le Dashboard Power BI créé pour ce projet répond à la problématique en s'appuyant sur 5 visualisations complémentaires.

![Dashboard Dr Death](screen_dashboard.png)

### 1. Répartition par genre des victimes
82,79% des victimes étaient des femmes (178 sur 215), contre seulement 17,21% d'hommes (37). Shipman ciblait massivement les femmes âgées, perçues comme plus vulnérables et moins susceptibles d'éveiller des soupçons.

### 2. Évolution des meurtres par année
Le graphique montre une augmentation progressive à partir de 1993, avec un pic en 1997-1998 juste avant son arrestation. Shipman se sentait de plus en plus à l'abri des soupçons.

### 3. Distribution des âges des victimes
Les victimes appartenaient presque exclusivement aux tranches 75-84 ans. Ces personnes âgées dont le décès semblait naturel facilitaient l'impunité du médecin.

### 4. Horaires des décès : Shipman vs autres médecins
La courbe de Shipman présente un pic massif entre 13h et 16h, correspondant à ses visites à domicile. Les autres médecins ont des décès répartis uniformément. Cette anomalie aurait pu alerter les autorités bien plus tôt.

### 5. Lieu des décès des victimes
94,88% des victimes (204 sur 215) sont décédées à leur domicile. Shipman profitait de ses visites médicales pour agir sans témoins.


## ✅ Conclusion

L'analyse des données met en évidence un profil de ciblage clair : des femmes âgées de 75 à 84 ans, tuées à domicile en après-midi lors des visites médicales.

Ces patterns auraient pu être détectés statistiquement bien avant 1998. La concentration des décès en après-midi, le taux de mortalité anormalement élevé et la surreprésentation des femmes âgées constituent des signaux qui auraient dû alerter le système de santé britannique.

Ce projet illustre la puissance de l'analyse de données : des chiffres bien visualisés peuvent révéler des vérités que l'œil humain ne perçoit pas, et potentiellement sauver des vies.


## 📚 Sources et ressources

- [NewScientist — Statistics could have spotted mass murderer](https://www.newscientist.com)
- [Microsoft Learn — Documentation Power BI](https://learn.microsoft.com/fr-fr/power-bi/)
- [How to use Microsoft Power BI — Tutorial for Beginners](https://www.youtube.com)
- [Alexandre STEVENS — Passionné de Power BI](https://www.youtube.com)
