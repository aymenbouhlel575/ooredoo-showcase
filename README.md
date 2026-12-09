![Copilote IA pour les offres télécoms chez Ooredoo Tunisie](docs/images/banniere.png)

# Configuration intelligente des offres et services

<img src="docs/images/ooredoo.webp" width="145" alt="Ooredoo Tunisie">

**Stage ingénieur de deuxième année · Ooredoo Tunisie · ENSICAEN · 2026**

Comment transformer une demande commerciale en configuration technique sans perdre un service, modifier un tarif ou recopier une règle inadaptée ?

Pendant mon stage, j’ai conçu un copilote qui recherche une offre de référence, retrouve ses dépendances et prépare une configuration ainsi qu’un script BSCS. L’expert peut comparer ces deux documents à la demande initiale, examiner les réserves et décider de la publication.

J’ai également mis en place des contrôles pour vérifier les propositions du copilote. Sur le scénario **Nova 5G Plus**, la configuration couvre **9 services sur 9** et passe **13 contrôles sur 13**. Le score de validation de **79/100** indique qu’une revue métier reste nécessaire.

[Architecture](#architecture) · [Résultats](#résultats) · [Contact](#contact)

## Ooredoo Tunisie et le contexte du stage

Filiale du groupe Ooredoo, l’opérateur a lancé ses activités commerciales en Tunisie en 2002 sous la marque Tunisiana, puis a adopté le nom Ooredoo en 2014. Il propose des services mobiles, fixes et Internet aux particuliers ainsi que des solutions de connectivité, de cloud et d’hébergement aux entreprises.

J’ai réalisé ce projet au sein de la Direction des systèmes d’information (DSI). Pour préparer une offre, un expert doit rapprocher les conditions commerciales, les services du catalogue et les contraintes de facturation. Une offre existante peut servir de référence, mais certaines de ses règles ne s’appliquent pas à la nouvelle demande.

Sources institutionnelles · [Histoire d’Ooredoo Tunisie](https://www.ooredoo.tn/Personal/fr/content/4-qui-sommes-nous-) · [Activités et services](https://www.ooredoo.tn/Business/fr/content/239-a-propos-de-nous)

## Un exemple concret

![Nova 5G Plus, neuf services restitués, revue requise](docs/images/exemple.png)

**Nova 5G Plus est un scénario de test.** La demande combine Internet mobile, voix, SMS, itinérance et services numériques. Les neuf services sont présents dans la proposition. Certains codes techniques et tarifs hors forfait restent à confirmer. Le statut `REVIEW_REQUIRED` indique à l’expert pourquoi son intervention est nécessaire.

## Architecture

![Parcours en six étapes de la demande à la décision humaine](docs/images/architecture.png)

1. **Normaliser la demande.** Le système extrait le prix, la périodicité, la cible, les technologies et les services. Ces champs servent de référence pour les contrôles suivants.
2. **Chercher une offre proche.** Milvus compare les représentations vectorielles des descriptions pour retrouver une référence, même si la formulation diffère.
3. **Retrouver les relations métier.** Neo4j fournit les services, règles et dépendances associés à cette référence. Le système rassemble ces informations avec la demande et les exemples historiques utiles.
4. **Générer la configuration et le script BSCS.** La séparation des deux étapes permet de vérifier qu’un service prévu dans la configuration apparaît bien dans sa traduction technique.
5. **Évaluer la proposition.** Des contrôles déterministes vérifient les contraintes explicites. Telecom Judge examine la cohérence métier. RAGAS mesure notamment la fidélité aux sources et la pertinence.
6. **Soumettre à l’expert.** La décision et les commentaires sont enregistrés. La publication de nouvelles connaissances dans le graphe nécessite une validation explicite.

## Pourquoi associer RAG et GraphRAG ?

Le RAG fournit au modèle des informations retrouvées dans le catalogue. Le GraphRAG complète cette recherche en suivant les relations documentées entre les objets métier.

![Exemple simplifié de deux offres partageant un service mais dont les durées ne sont pas toutes connues](docs/images/graphe.png)

Dans cet exemple pédagogique, les offres A et B donnent toutes les deux accès à Internet. Le graphe documente une durée pour A. Rien ne permet de l’attribuer à B. Le copilote doit donc signaler cette information comme manquante.

## Mon travail d’ingénierie

J’ai organisé le développement par étapes testables, en adaptant la méthode TDSP au projet. Un format de données commun permet de suivre une même exigence depuis la demande jusqu’au script.

| Composant | Réalisation |
|---|---|
| Python et Flask | Orchestration des étapes, état partagé et API de consultation et de revue |
| Milvus et Neo4j | Recherche sémantique puis récupération du sous-graphe de l’offre retenue |
| PostgreSQL et JSONB | Conservation des données structurées, résultats et décisions |
| React et Vite | Consultation des références, de la configuration, du script et des évaluations |
| RAGAS et Telecom Judge | Évaluation du contexte, de la réponse et de la cohérence métier |
| Langfuse | Suivi des étapes, des appels aux modèles, des durées et des erreurs |

La stratégie de test couvre la normalisation, les échanges avec les bases, les scénarios complets via l’API et le comportement des étapes facultatives lorsqu’elles sont désactivées.

## Résultats

### Deux scénarios distincts

| Mesure | Résultat observé |
|---|---|
| Nova 5G Plus · couverture des services | 9 sur 9 |
| Nova 5G Plus · contrôles déterministes | 13 réussis, aucun échec |
| Nova 5G Plus · validation | 79/100, revue requise |
| Second scénario · validation et Telecom Judge | 87/100 et 85/100 |
| Second scénario · score RAGAS global | 0,6379 |
| Second scénario · fidélité, pertinence de la réponse et précision du contexte | 0,7614 · 0,5229 · 0,5657 |
| Second scénario · couverture du graphe | 0,5000 |

La fidélité dépasse la pertinence sur le second essai. Une réponse peut reprendre correctement les documents fournis tout en répondant imparfaitement au besoin. Ce constat motive un travail sur la sélection des références et la couverture du graphe.

### Où passe le temps ?

![Durées observées par étape sur une exécution de 362,4 secondes](docs/images/latence.png)

Sur cette exécution, RAGAS, la recherche et la génération du visuel marketing représentent environ **78 % du temps total**. La catégorie « Autres étapes » correspond au temps restant.

Un autre essai sans RAGAS ni image a duré environ **80,2 secondes**. Ces mesures ponctuelles portent sur des configurations différentes. Elles ne permettent pas de déduire un gain moyen.

### Limites et perspectives

- Enrichir les relations du graphe et mesurer la pertinence sur davantage de scénarios annotés par des experts.
- Tester une évaluation différée et générer le visuel marketing à la demande.
- Renforcer la gestion des droits et l’audit avant un éventuel pilote opérationnel.

## Périmètre de cette vitrine

Cette présentation personnelle synthétise mon rapport de stage *Configuration intelligente des offres et services*, notamment les chapitres 6 à 9 et l’annexe D. Les schémas ont été redessinés pour cette synthèse. Les résultats concernent le démonstrateur étudié pendant le stage. 

## Confidentialité

Cette vitrine présente la démarche, l’architecture générale et les résultats du prototype. Pour des raisons de sécurité et de confidentialité, elle ne contient ni code source, ni scripts de configuration, ni données internes. Certains détails d’implémentation sont volontairement omis. Le rapport complet de stage est exclu de cette présentation publique.

## Contact

**Aymen Bouhlel** · Élève-ingénieur en informatique à l’ENSICAEN

[LinkedIn](https://www.linkedin.com/in/aymen-bouhlel-8038bb345/) · [GitHub](https://github.com/aymenbouhlel575) · [Mon projet personnel MASE](https://github.com/aymenbouhlel575/mase-showcase)
