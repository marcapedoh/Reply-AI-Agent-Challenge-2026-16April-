# SENTINELLE
### Système d'agents intelligents pour la détection de fraude bancaire et d'hameçonnage

<p align="center">
  <img src="assets/reply-logo.png" alt="Reply" height="48">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/hackerrank-logo.svg" alt="HackerRank" height="48">
</p>

<p align="center"><em>Prolongement des solutions soumises par notre équipe au Reply AI Agent Challenge et au HackerRank Orchestrate.</em></p>

> Projet présenté dans le cadre de la **Semaine du numérique 2026** (Libreville, 26 au 30 octobre 2026), organisée par le Ministère de l'Économie numérique, de la Digitalisation et de l'Innovation — ateliers d'acculturation à l'intelligence artificielle, Institut Africain d'Informatique (IAI).

---

## Sommaire

1. [Volet 1 — Présentation non technique](#volet-1--présentation-non-technique)
   - 1.1 Le problème
   - 1.2 Notre réponse
   - 1.3 Comment cela fonctionne, en clair
   - 1.4 Les niveaux d'alerte
   - 1.5 Qui en bénéficie
   - 1.6 Origine du projet
2. [Volet 2 — Présentation technique](#volet-2--présentation-technique)
   - 2.1 Vue d'ensemble de l'architecture
   - 2.2 Les agents
   - 2.3 Le modèle de décision
   - 2.4 Format de sortie
   - 2.5 Fonctionnalités de l'application mobile
   - 2.6 Fonctionnalités de la plateforme web
   - 2.7 Données
   - 2.8 Stack technique
   - 2.9 Évaluation
   - 2.10 Sécurité, confidentialité et conformité
   - 2.11 Contraintes connues
   - 2.12 Feuille de route
3. [Équipe](#3-équipe)

---

# Volet 1 — Présentation non technique

## 1.1 Le problème

Au Gabon, l'usage des services bancaires numériques progresse rapidement : applications mobiles des banques (BGFIBank, Ecobank, UBA, UGB, Orabank, etc.), cartes bancaires, virements en ligne et Mobile Money. Cette progression s'accompagne d'une hausse des tentatives de fraude, qui prennent principalement trois formes :

- **L'hameçonnage (phishing)** : un faux message (e-mail, SMS, WhatsApp) imite la banque pour obtenir un code, un mot de passe ou un clic sur un lien piégé.
- **La fraude au président / au changement de RIB** : un e-mail, en apparence envoyé par un dirigeant ou un fournisseur, demande au directeur financier d'exécuter un virement urgent ou de modifier les coordonnées bancaires d'un partenaire. C'est le cas le plus coûteux pour les entreprises.
- **L'usage frauduleux d'un compte** : opérations inhabituelles (montant, heure, lieu, bénéficiaire) qui signalent qu'un tiers utilise le compte du client.

Aujourd'hui, le client reçoit toutes ses notifications de la même manière : une alerte de débit légitime, une promotion et une tentative d'escroquerie font le même bruit. Les signaux importants se perdent dans le bruit, et la fraude est souvent découverte trop tard.

## 1.2 Notre réponse

**SENTINELLE** est un système d'intelligence artificielle composé de plusieurs « agents » spécialisés qui travaillent ensemble pour :

1. **Surveiller** les notifications bancaires et les messages reçus par le client sur son téléphone ;
2. **Comprendre** ce qu'elles contiennent (montant, solde, bénéficiaire, expéditeur, lien) ;
3. **Comparer** chaque événement aux habitudes du client ;
4. **Décider** du niveau de danger et de la manière d'avertir le client ;
5. **Informer la banque** lorsqu'une activité suspecte touche un compte, pour qu'elle puisse agir rapidement.

Le projet comporte deux applications :

| Application | Destinataire | Rôle |
|---|---|---|
| **Agent mobile** (Android) | Le client (particulier, directeur financier) | Lit les notifications, détecte les menaces, déclenche une alerte adaptée au niveau de danger |
| **Plateforme web** | La banque (équipes fraude, conformité, relation client) | Centralise les alertes, priorise les dossiers, explique les décisions, suit les tendances de fraude |

## 1.3 Comment cela fonctionne, en clair

Prenons trois situations :

- **Mme Nzé** reçoit à 14 h une notification « Débit de 25 000 FCFA — Supermarché, Libreville ». C'est conforme à ses habitudes. SENTINELLE ne fait rien de plus : la notification normale suffit.
- **M. Moussavou**, directeur financier, reçoit un e-mail « Urgent — nouveau RIB du fournisseur, merci de régler aujourd'hui » depuis une adresse qui ressemble à celle du fournisseur mais n'est pas la bonne. SENTINELLE déclenche une **alerte sonore distincte**, **allume l'écran** et affiche : « Demande de changement de RIB suspecte — vérifiez par téléphone avant tout paiement. »
- **M. Obiang** reçoit à 3 h du matin trois notifications de retrait successifs à Port-Gentil alors qu'il réside à Franceville. SENTINELLE déclenche l'**alerte maximale** et transmet le signal à la plateforme de sa banque, qui peut bloquer la carte.

L'idée centrale : **interrompre le client seulement quand cela compte vraiment**, et de manière proportionnée au danger.

## 1.4 Les niveaux d'alerte

| Niveau | Exemple | Ce que fait le téléphone |
|---|---|---|
| **Critique** | Retraits en rafale inhabituels, saisie de code demandée par un faux conseiller | Sonnerie d'alarme dédiée, écran allumé, alerte plein écran, signal transmis à la banque |
| **Élevé** | E-mail de changement de RIB suspect, lien imitant le site de la banque | Son distinct de la notification habituelle, écran allumé, message d'explication |
| **Modéré** | Opération légèrement inhabituelle, expéditeur inconnu sans lien suspect | Notification discrète, regroupée dans un récapitulatif |
| **Normal** | Opération habituelle, information de la banque | Aucune action supplémentaire, simple enregistrement dans l'historique |

## 1.5 Qui en bénéficie

- **Les clients** : protection en temps réel, alertes compréhensibles, moins de bruit.
- **Les entreprises** : réduction du risque de fraude au virement pour les directions financières.
- **Les banques** : détection plus précoce, moins de pertes, moins de blocages injustifiés, meilleure relation de confiance avec la clientèle.
- **L'écosystème numérique gabonais** : un exemple concret d'intelligence artificielle au service de la confiance numérique.

## 1.6 Origine du projet

SENTINELLE n'est pas parti d'une page blanche. Notre équipe a **participé à deux compétitions internationales d'intelligence artificielle** et y a soumis une solution. Les sujets nous ont paru à la fois pertinents et intéressants pour nos réalités locales ; nous avons donc décidé de **poursuivre et d'enrichir le travail réalisé** pendant ces compétitions plutôt que de le laisser s'arrêter à la soumission.

<p align="center">
  <img src="assets/reply-mirror.png" alt="Reply Mirror" width="420">
</p>

**Reply AI Agent Challenge — « Reply Mirror » (avril 2026)**

Le sujet : dans une métropole fictive, concevoir un système d'agents coopératifs capable de détecter des transactions frauduleuses dont les schémas évoluent dans le temps (horaires, montants, lieux, nouveaux canaux), en tenant compte du coût asymétrique des erreurs : bloquer un client honnête contre laisser passer une fraude.

Notre solution soumise reposait sur plusieurs agents : un agent Transaction (détection d'anomalies par Isolation Forest), un agent Géographique (distances entre opérations), un agent NLP de détection d'hameçonnage dans les e-mails et SMS, et un agent Mémoire qui ajustait dynamiquement le poids de chacun. Ces agents constituent le socle de SENTINELLE.

**HackerRank Orchestrate — « Message Notification Router »**

Le sujet : pour chaque message reçu sur WhatsApp (texte, image, note vocale), décider s'il faut interrompre l'utilisateur maintenant (`notify`), regrouper le message dans un récapitulatif (`digest`) ou le mettre en sourdine (`mute`), de manière personnalisée selon l'utilisateur, l'expéditeur et l'historique. Chaque décision devait être accompagnée d'un motif, de preuves issues de l'historique et d'un niveau de confiance.

Nous en reprenons la logique de **routage personnalisé des notifications** et le **format de décision explicable**.

**Ce que nous apportons avec SENTINELLE**

Nous réunissons la détection de fraude du premier challenge et le routage intelligent des notifications du second dans un produit concret, adapté aux banques présentes au Gabon, au franc CFA et aux usages locaux (Mobile Money, e-mails de directions financières), avec une application mobile et une plateforme web.

---

# Volet 2 — Présentation technique

Cette partie décrit les grandes lignes de réalisation. Elle ne constitue pas une spécification détaillée.

## 2.1 Vue d'ensemble de l'architecture

```
┌──────────────────────────────── TÉLÉPHONE DU CLIENT (Android) ───────────────────────────────┐
│                                                                                               │
│  Applications bancaires / Mail / SMS / WhatsApp                                               │
│               │ notifications                                                                 │
│               ▼                                                                               │
│  [Agent Collecteur] ──► [Agent Extraction] ──► [Pré-filtre local] ──► [Agent Alerte]          │
│   NotificationListener     montant, solde,        règles + modèle        son dédié,           │
│                            expéditeur, lien       léger embarqué         réveil écran         │
│               │                                                                               │
│  [Module Simulateur] (génère des transactions et notifications de démonstration)              │
└───────────────┬───────────────────────────────────────────────────────────────────────────────┘
                │ événement normalisé (HTTPS, données pseudonymisées)
                ▼
┌───────────────────────────────────── SERVEUR SENTINELLE ─────────────────────────────────────┐
│  API d'ingestion ──► File d'événements                                                        │
│                          │                                                                    │
│      ┌───────────────────┼────────────────────┬────────────────────┐                          │
│      ▼                   ▼                    ▼                    ▼                          │
│ [Agent Transaction] [Agent Comportement] [Agent Géographique] [Agent Hameçonnage]             │
│      └───────────────────┴─────────┬──────────┴────────────────────┘                          │
│                                    ▼                                                          │
│                         [Agent Mémoire]  pondération adaptative, historique                   │
│                                    ▼                                                          │
│                         [Agent Décision] score de risque, niveau, coût                        │
│                                    ▼                                                          │
│                         [Agent Explication] motif, preuves, confiance                         │
│                                    │                                                          │
│                 ┌──────────────────┴───────────────────┐                                      │
│                 ▼                                      ▼                                      │
│      Retour vers l'agent mobile                Plateforme web banque                          │
│      (push : niveau + message)                 (alertes, dossiers, tableaux de bord)          │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

Principe clé : un **premier filtrage s'effectue sur le téléphone** (rapidité, fonctionnement hors ligne, limitation des données envoyées), l'**analyse approfondie s'effectue côté serveur**.

## 2.2 Les agents

| Agent | Responsabilité | Approche |
|---|---|---|
| **Collecteur** (mobile) | Capter les notifications des applications ciblées (banques, mail, SMS, Mobile Money) | `NotificationListenerService` Android, liste blanche d'applications |
| **Extraction** (mobile + serveur) | Transformer le texte de la notification en données structurées : type d'opération, montant (FCFA), solde, contrepartie, lieu, expéditeur, liens | Expressions régulières par banque + LLM en secours pour les formats inconnus |
| **Transaction** | Détecter les opérations anormales (montant, heure, fréquence) | Isolation Forest (repris du challenge Reply), puis gradient boosting supervisé |
| **Comportement** | Comparer l'opération au profil du client : montants habituels, plages horaires, bénéficiaires connus | Profils glissants par client, écarts à la moyenne, séquences récentes |
| **Géographique** | Repérer les incohérences de lieu (déplacements impossibles, ville inhabituelle) | Distance de Haversine entre opérations, vitesse implicite, villes du Gabon |
| **Hameçonnage** | Analyser e-mails, SMS et messages : urgence, demande de code, changement de RIB, domaine imitant une banque | Règles (mots-clés FR, domaines sosies type `bgfibank-securite.com`) + TF-IDF + LLM classifieur |
| **Mémoire** | Conserver l'historique et ajuster dynamiquement le poids de chaque agent | Pondération adaptative (reprise du `MemoryAgent` Reply), retour des décisions confirmées |
| **Décision** | Produire le score final, le niveau d'alerte et l'action | Seuils optimisés sur un coût économique (faux positif vs faux négatif) |
| **Explication** | Rédiger un motif lisible, citer les événements passés utilisés comme preuves, calibrer la confiance | LLM contraint en sortie JSON, inspiré du format HackerRank Orchestrate |
| **Alerte** (mobile) | Déclencher la bonne réaction sur le téléphone selon le niveau | Canaux de notification distincts, son dédié, intention plein écran, réveil de l'écran |

## 2.3 Le modèle de décision

Le score final combine les signaux des agents :

```
score = Σ (poids_agent × score_agent)      avec poids ajustés par l'Agent Mémoire
```

Puis le niveau est attribué par seuils, réglés pour **minimiser un coût** plutôt qu'une simple erreur :

```
coût_total = (nb_faux_positifs × coût_blocage_injustifié) + Σ (montant des fraudes non détectées)
```

Correspondance avec les deux challenges d'origine :

| HackerRank Orchestrate | Reply Mirror | SENTINELLE |
|---|---|---|
| `notify` | fraude (1) | **Critique / Élevé** — interrompre maintenant |
| `digest` | — | **Modéré** — récapitulatif |
| `mute` | légitime (0) | **Normal** — pas d'interruption |

Adaptation importante : dans Orchestrate, une arnaque est mise en sourdine (`mute`). Dans SENTINELLE, l'objectif est inverse : **une tentative de fraude doit au contraire déclencher une alerte**, car le client doit savoir que son compte est visé.

## 2.4 Format de sortie

Chaque événement analysé produit un enregistrement :

| Champ | Description |
|---|---|
| `event_id` | Identifiant de l'événement (transaction ou message) |
| `client_id` | Identifiant pseudonymisé du client |
| `source` | `notification_bancaire`, `email`, `sms`, `whatsapp`, `mobile_money` |
| `severity` | `critique`, `eleve`, `modere`, `normal` |
| `threat_type` | `fraude_compte`, `phishing`, `changement_rib`, `faux_conseiller`, `promotion`, `legitime`, `inconnu` |
| `risk_score` | Score entre 0 et 1 |
| `confidence` | Confiance calibrée entre 0 et 1 |
| `reason` | Explication courte en français |
| `evidence_ids` | Identifiants des événements passés ayant servi de preuve (`none` si aucun) |
| `actions` | Actions déclenchées (`alarme`, `reveil_ecran`, `push`, `signal_banque`) |

Exemple :

```json
{
  "event_id": "evt_20261027_0412",
  "client_id": "cli_8f3a",
  "source": "email",
  "severity": "eleve",
  "threat_type": "changement_rib",
  "risk_score": 0.87,
  "confidence": 0.81,
  "reason": "Demande urgente de modification de RIB depuis un domaine différent du fournisseur habituel.",
  "evidence_ids": "evt_20260912_0098;evt_20261003_0211",
  "actions": ["alarme", "reveil_ecran", "push"]
}
```

## 2.5 Fonctionnalités de l'application mobile

L'application mobile a deux usages.

**Usage 1 — Simulateur (démonstration et génération de données)**

Comme nous n'avons pas accès aux applications des banques, le simulateur reproduit leur comportement :

- Génération de transactions réalistes en FCFA (achats, retraits, virements, Mobile Money) selon des profils de clients ;
- Injection de scénarios de fraude configurables (retraits en rafale, opération nocturne, ville incohérente, e-mail de changement de RIB, SMS de faux conseiller) ;
- Envoi de vraies notifications push imitant le format des banques, pour tester le collecteur de bout en bout ;
- Export des jeux de données générés pour l'entraînement des modèles.

**Usage 2 — Collecteur et protecteur**

- Activation guidée de l'accès aux notifications, avec explication claire des données lues ;
- Choix des applications surveillées (banques, messagerie, SMS, Mobile Money) ;
- Analyse de chaque notification et attribution d'un niveau d'alerte ;
- Alerte différenciée : son spécifique, vibration distincte, réveil de l'écran et affichage plein écran pour les niveaux élevés ;
- Écran d'explication de l'alerte et conseils d'action (« appelez votre agence », « ne cliquez pas sur le lien ») ;
- Bouton d'appel direct vers le service client de la banque ;
- Bouton « C'est bien moi » / « Ce n'est pas moi » pour confirmer ou infirmer, ce qui alimente l'Agent Mémoire ;
- Historique des alertes et récapitulatif des événements de niveau modéré ;
- Mode « Directeur financier » renforcé sur les e-mails de virement et de changement de RIB ;
- Fonctionnement dégradé hors ligne grâce au pré-filtre embarqué.

## 2.6 Fonctionnalités de la plateforme web

**Espace banque**

- Tableau de bord temps réel : volume d'événements, alertes par niveau, montants exposés ;
- File de traitement des alertes, triée par niveau et par montant en jeu ;
- Fiche client 360° : historique d'opérations, profil comportemental, alertes passées ;
- Gestion de dossiers : assignation à un analyste, statut, commentaires, décision (fraude confirmée, faux positif) ;
- Explication de chaque décision : contribution de chaque agent, motif, preuves citées ;
- Paramétrage des seuils avec simulateur de coût (impact sur faux positifs et pertes évitées) ;
- Veille hameçonnage : domaines et numéros frauduleux détectés, campagnes en cours ;
- Statistiques et tendances : types de fraude, zones, horaires, canaux ;
- Exports et rapports pour la conformité interne ;
- Gestion des utilisateurs et des rôles (analyste, superviseur, administrateur), journal d'audit.

**Espace client (optionnel)**

- Consultation de ses alertes et de leur statut ;
- Déclaration d'une fraude ou d'un message suspect ;
- Gestion des appareils et des applications surveillées.

## 2.7 Données

| Source | Contenu | Origine dans le prototype |
|---|---|---|
| Transactions | Type, montant, solde, horodatage, lieu, canal | Simulateur mobile + jeu synthétique |
| Notifications | Texte brut des notifications bancaires | Simulateur + captures réelles anonymisées |
| Messages | E-mails, SMS, WhatsApp légitimes et frauduleux | Corpus construit et annoté par l'équipe |
| Profils clients | Ville de résidence, habitudes, bénéficiaires connus | Synthétique |
| Retours | Confirmations « c'est moi / ce n'est pas moi » | Application mobile |

Le jeu synthétique reprend la logique des niveaux du challenge Reply : plusieurs jeux de difficulté croissante, avec des schémas de fraude qui **changent dans le temps** pour tester l'adaptation du système.

## 2.8 Stack technique

| Couche | Technologies envisagées |
|---|---|
| Mobile | Kotlin (Android natif, nécessaire pour `NotificationListenerService` et les alertes plein écran) |
| Modèle embarqué | TensorFlow Lite ou règles + régression logistique exportée |
| API et agents | Python 3.11, FastAPI, Pydantic, typage strict |
| Apprentissage | scikit-learn (Isolation Forest), LightGBM, pandas |
| NLP / LLM | TF-IDF + modèle de langage (API ou modèle open source auto-hébergé) avec sortie JSON contrainte |
| File d'événements | Redis Streams |
| Base de données | PostgreSQL |
| Notifications push | Firebase Cloud Messaging |
| Web | Next.js / React, TypeScript strict |
| Déploiement | Docker, Docker Compose, CI/CD GitHub Actions |

## 2.9 Évaluation

| Axe | Indicateurs |
|---|---|
| Qualité de détection | Précision, rappel, F1, par type de menace |
| Impact économique | Coût total en FCFA (pertes évitées vs blocages injustifiés) |
| Qualité des alertes | Taux d'alertes critiques justifiées, part des notifications non interrompues |
| Explicabilité | Pertinence du motif et des preuves citées |
| Calibration | Écart entre confiance annoncée et taux de réussite réel |
| Performance | Latence entre la notification et l'alerte (< 2 s visé), coût par événement |
| Adaptation | Stabilité des scores lorsque les schémas de fraude évoluent |

## 2.10 Sécurité, confidentialité et conformité

- Consentement explicite du client avant toute lecture de notifications ; possibilité de désactiver à tout moment ;
- Lecture limitée aux applications choisies par le client ;
- Pseudonymisation des identifiants avant envoi au serveur, chiffrement en transit (TLS) et au repos ;
- Aucun mot de passe ni code n'est jamais stocké : un message contenant un code est analysé puis le code est masqué ;
- Journal d'audit des consultations côté banque ;
- Prise en compte du cadre gabonais de protection des données personnelles et des exigences prudentielles applicables aux établissements de crédit de la zone CEMAC (COBAC), à valider avec les partenaires bancaires avant tout déploiement réel.

## 2.11 Contraintes connues

- **Android uniquement** : iOS ne permet pas à une application de lire les notifications des autres applications.
- **Contenu partiel des e-mails** : une notification d'e-mail ne contient que l'expéditeur, l'objet et un extrait. Pour les directeurs financiers, une connexion optionnelle à la messagerie (API Gmail ou Microsoft Graph) permettra une analyse complète.
- **Alertes plein écran** : depuis Android 14, l'autorisation d'affichage plein écran doit être accordée explicitement par l'utilisateur ; l'application le guide lors de l'installation.
- **Économie de batterie** : certains constructeurs arrêtent les services en arrière-plan ; un guide d'exclusion de l'optimisation batterie est prévu.
- **Formats des banques** : chaque banque formule ses notifications différemment ; l'Agent Extraction doit être enrichi banque par banque.

## 2.12 Feuille de route

| Phase | Contenu | Livrable |
|---|---|---|
| **1. Socle** | Reprise et nettoyage des agents du challenge Reply, générateur de données synthétiques gabonaises | Notebook + jeu de données |
| **2. Agents serveur** | API FastAPI, agents Transaction, Comportement, Géographique, Hameçonnage, Mémoire, Décision, Explication | API documentée |
| **3. Agent mobile** | Simulateur, collecteur, alertes différenciées, retour client | APK de démonstration |
| **4. Plateforme web** | Tableau de bord, file d'alertes, fiche client, paramétrage des seuils | Application web |
| **5. Démonstration** | Scénarios en direct pour la Semaine du numérique : client, directeur financier, analyste banque | Démo de bout en bout |
| **6. Pilote** | Échanges avec une banque partenaire, adaptation aux formats réels de notification | Proposition de pilote |

---

## 3. Équipe

Projet porté par une équipe d'étudiants de l'Institut Africain d'Informatique (IAI), Libreville.

| Nom | Rôle |
|---|---|


---

## Crédits

Les logos Reply et HackerRank sont la propriété de leurs détenteurs respectifs. Ils sont utilisés uniquement pour mentionner les compétitions auxquelles l'équipe a participé ; ce projet n'est ni affilié, ni approuvé par ces organisations.

---

*SENTINELLE — L'intelligence artificielle au service de la confiance numérique.*