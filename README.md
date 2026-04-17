🧠 README — Reply AI Challenge (Fraud Detection)
📌 1. Contexte du sujet

Dans l’univers futuriste de Reply Mirror, les institutions financières comme MirrorPay gèrent des volumes massifs de transactions en temps réel. Dans cet environnement ultra-connecté, la fraude ne disparaît pas — elle devient plus subtile, adaptative et difficile à détecter.

Les fraudeurs (Mirror Hackers) utilisent des stratégies évolutives :

changement de comportements temporels (jour/nuit),
variation des montants,
adaptation géographique,
imitation de comportements légitimes,
exploitation de nouveaux canaux (e-commerce, mobile, etc.).

👉 Le défi consiste à concevoir un système intelligent capable de détecter la fraude malgré ces évolutions constantes.

🎯 2. Objectif du challenge

Pour chaque transaction, déterminer si elle est :

0 → légitime
1 → frauduleuse

Puis produire un fichier contenant uniquement les Transaction ID suspectes.

⚠️ Contraintes importantes
Les modèles statiques sont insuffisants
Les patterns de fraude évoluent dans le temps
Il faut minimiser :
les faux positifs (bloquer des clients légitimes)
les faux négatifs (laisser passer une fraude)
🧠 3. Notions théoriques mises en jeu
📊 3.1 Machine Learning supervisé
Classification binaire
Apprentissage à partir de données historiques
Généralisation sur des données nouvelles
⏱ 3.2 Séries temporelles (Time Series)
Les comportements évoluent dans le temps
Importance de :
séquences d’actions
dépendances temporelles
dérive des données (concept drift)
🔍 3.3 Détection d’anomalies
Identifier des comportements inhabituels
Comparer un individu à son historique
Détecter des écarts par rapport à la norme
🌍 3.4 Données multimodales

Le problème combine plusieurs types de données :

numériques (montant, balance)
catégorielles (type de transaction, méthode)
temporelles (timestamp)
géographiques (localisation GPS)
textuelles (messages, emails)
🔄 3.5 Adaptation et robustesse
Le modèle doit rester performant malgré :
changement de distribution
nouveaux comportements
nouveaux contextes
🤖 3.6 Systèmes multi-agents

Le système doit être structuré comme un ensemble d’agents coopératifs :

analyse des données
extraction de features
détection de patterns
prise de décision
🧩 4. Approche de résolution
🟢 Étape 1 : Compréhension et préparation des données
Nettoyage des données
Gestion des valeurs manquantes
Encodage des variables catégorielles
Transformation des timestamps
🟡 Étape 2 : Feature Engineering (clé du succès)

Création de variables pertinentes :

📊 Transactionnelles
montant
type de transaction
méthode de paiement
⏱ Temporelles
heure de la journée
jour de la semaine
fréquence des transactions
🌍 Géographiques
distance entre deux transactions
changement de zone
👤 Comportementales
moyenne des montants par utilisateur
écart par rapport aux habitudes
fréquence d’activité
🔵 Étape 3 : Modélisation

Plusieurs approches possibles :

✔ Modèles tabulaires
Gradient Boosting (robuste et rapide)
✔ Modèles séquentiels
GRU / LSTM (capturer les comportements dans le temps)
✔ Approches hybrides
combinaison features + séquences
🧠 Étape 4 : Système agent-based

Structuration du pipeline en agents :

Feature Agent → extraction des variables
Behavior Agent → analyse des habitudes
Risk Agent → calcul du score de fraude
Decision Agent → classification finale
⚖️ Étape 5 : Optimisation des décisions
Ajustement du seuil de décision
Équilibre entre précision et rappel
Minimisation des erreurs critiques
📤 Étape 6 : Génération de la sortie
sélection des transactions frauduleuses
création du fichier submission.txt
📊 5. Évaluation des performances

Le challenge repose sur trois axes principaux :

🧠 5.1 Agentic Performance
🎯 Objectif :

Mesurer la qualité de l’architecture multi-agent

✔ Comment évaluer :
modularité du système
séparation claire des responsabilités
capacité d’adaptation
traçabilité des décisions
✔ Indicateurs :
structure du pipeline
logique d’interaction entre agents
capacité à évoluer
🔍 5.2 Detection Quality
🎯 Objectif :

Évaluer la qualité de détection de la fraude

✔ Métriques classiques :
précision (Precision)
rappel (Recall)
F1-score
✔ Analyse :
capacité à détecter les fraudes
limitation des faux positifs
💰 5.3 Economic Impact
🎯 Objectif :

Mesurer l’impact économique des décisions

✔ À considérer :
coût des faux positifs :
perte de confiance client
blocage injustifié
coût des faux négatifs :
pertes financières directes
✔ Évaluation :
pondération des erreurs
analyse du trade-off coût / performance
🏆 6. Conclusion

Ce challenge ne demande pas seulement un bon modèle de classification, mais :

une compréhension du comportement humain
une capacité à gérer des données complexes et évolutives
une architecture agent-based robuste
une optimisation orientée impact réel

👉 Le succès repose sur l’équilibre entre :

performance prédictive
adaptabilité
efficacité économique
