# Pocket Network : version française

> Traduction française communautaire de la ressource **[À propos de Pocket Network](https://docs.pocket.network/get-started/about-pocket/)**.
>
> Cette traduction vise à rendre la documentation accessible aux lecteurs francophones. Pour les informations les plus récentes et les références techniques faisant autorité, consultez la documentation officielle de Pocket Network.

## Table des matières

1. [À propos de Pocket Network](#1-à-propos-de-pocket-network)
2. [Le problème](#2-le-problème)
3. [Comment Pocket résout le problème](#3-comment-pocket-résout-le-problème)
4. [Pourquoi c'est important](#4-pourquoi-cest-important)
5. [Les quatre acteurs](#5-les-quatre-acteurs)
6. [Le cycle de vie d'un Relay](#6-le-cycle-de-vie-dun-relay)
7. [La boucle économique](#7-la-boucle-économique)
8. [Les unités de calcul : comment le travail est tarifé](#8-les-unités-de-calcul--comment-le-travail-est-tarifé)
9. [Les concepts clés](#9-les-concepts-clés)
10. [Le protocole Shannon](#10-le-protocole-shannon)
11. [Prochaines étapes](#11-prochaines-étapes)

---

## 1. À propos de Pocket Network

Pocket Network est un réseau ouvert et décentralisé de services de données. Les développeurs publient une API sous forme de service, des opérateurs indépendants l'exploitent, et les agents d'intelligence artificielle, les clients MCP et les applications paient chaque requête qu'ils effectuent. Le réseau mesure chaque requête et la règle sur la blockchain.

Un service peut être tout ce qui répond à une requête HTTP par du JSON : un flux de données de marché, une recherche dans des registres publics, un outil de recherche documentaire, de l'inférence de modèles de langage (LLM), un serveur MCP ou le RPC d'une blockchain. Le RPC blockchain est le point de départ de Pocket. Il reste accessible gratuitement via les points d'accès publics de la Fondation, mais n'est plus qu'un type de service parmi d'autres.

Le protocole n'a aucun gardien d'accès : tout le monde peut publier un service, en exploiter un ou en utiliser un.

## 2. Le problème

Les données dont les logiciels ont besoin se trouvent généralement chez un seul fournisseur. Chaque source implique un compte, une clé API et une relation de facturation supplémentaires, et chacune constitue un point de défaillance : lorsqu'un fournisseur tombe en panne, tout ce qui en dépend tombe aussi.

Les agents d'IA aggravent le problème. Un agent ne peut pas remplir un formulaire d'inscription ni gérer un abonnement, et connecter chaque source de données à la main ne passe pas à l'échelle. Quant aux développeurs qui créent des services de données utiles, ils n'ont aucun moyen simple d'être rémunérés sans construire eux-mêmes la facturation, les clés et la gestion des clients.

## 3. Comment Pocket résout le problème

Pocket Network est une place de marché qui met en relation des Applications (qui ont besoin de données) et des Suppliers, ou fournisseurs (qui exploitent les services). Une couche de Gateways, ou passerelles, achemine automatiquement chaque requête vers un bon Supplier. Des portails comme l'Agentic Portal, vitrines qui présentent les services à leurs utilisateurs, mettent ces services à la disposition d'agents qui paient à chaque appel.

Voici ce qui se passe lorsqu'une requête transite par Pocket :

1. La requête arrive à une Gateway, directement ou via un portail.
2. La Gateway recherche quels Suppliers servent ce service pendant la session en cours.
3. Son système de qualité de service choisit un Supplier selon la latence, la fiabilité et l'exactitude des réponses.
4. La requête est transmise au service du Supplier.
5. La réponse revient par le même chemin.
6. En coulisses, le Supplier et le propriétaire du service sont rémunérés pour le travail effectué.

Tout cela se déroule de façon transparente. Du point de vue de l'appelant, c'est un simple point d'accès API.

## 4. Pourquoi c'est important

- **Créer une fois, gagner à chaque requête.** Celui qui enregistre un service fixe son prix en unités de calcul et reçoit une part de chaque requête réglée sur ce service, quel que soit le Supplier qui l'a servie. Il n'y a ni système de facturation à construire ni client à facturer.
- **Ni compte ni clé API pour les agents.** Sur l'Agentic Portal, le paiement tient lieu d'identifiant : les agents paient à chaque appel et ne s'inscrivent jamais nulle part.
- **Aucun point de défaillance unique.** De nombreux opérateurs indépendants peuvent servir le même service, et les Gateways contournent ceux qui tombent en panne ou répondent mal. Le réseau se répare lui-même : quand des serveurs tombent, les requêtes passent ailleurs.
- **Entièrement sans permission.** N'importe qui peut enregistrer un service sur la blockchain et exploiter un Supplier, sans liste d'autorisation ni processus d'approbation au niveau du protocole. Les portails choisissent ce qu'ils référencent ; le réseau, lui, ne filtre rien.
- **Respect de la vie privée.** Pocket Network ne stocke aucune information personnelle identifiable. Seules l'origine et la destination des requêtes sont enregistrées.
- **Un protocole entièrement sur la blockchain.** Chaque Relay est mesuré sur la blockchain, chaque règlement est public et chaque paramètre économique est une valeur de gouvernance que chacun peut consulter. L'offre de POKT est déflationniste, ce qui se vérifie aussi sur la blockchain.
- **Des prix stables.** Une unité de calcul a une valeur fixe en dollars : le prix d'un service reste donc stable en dollars même lorsque le cours du POKT varie.

## 5. Les quatre acteurs

| Acteur | Rôle | Analogie |
|---|---|---|
| **Application** | Paie l'accès aux données en mettant du POKT en jeu (staking) et en consommant des Relays. | Un client qui passe une commande. |
| **Gateway (passerelle)** | Achemine les requêtes des Applications vers les Suppliers grâce à la couche de qualité de service (QoS). | Un répartiteur qui met les clients en relation avec les prestataires. |
| **Supplier (fournisseur)** | Exploite les services en arrière-plan (API, serveurs de modèles, nœuds blockchain) et répond aux requêtes. | Un prestataire qui exécute la commande. |
| **Validator (validateur)** | Produit les blocs et valide la blockchain. | Un notaire qui enregistre tout. |

Une Application peut aussi déléguer l'accès à ses services à une ou plusieurs Gateways pour simplifier la gestion des requêtes. Les Validators participent au consensus CometBFT, qui permet au réseau de s'accorder sur l'ordre des transactions et sur l'état de la blockchain.

## 6. Le cycle de vie d'un Relay

Chaque donnée servie par Pocket Network suit le même cycle, de la requête au paiement vérifié, sans faire confiance à une partie unique. Un Relay est une requête de données servie à travers le protocole.

### 6.1 Attribution des sessions

Le protocole attribue des Suppliers aux Applications pendant des fenêtres de temps appelées sessions. Pour une Application, un service (comme `eth`) et une hauteur de bloc donnés, chaque nœud du réseau calcule indépendamment exactement la même attribution. Il n'y a aucun planificateur central : le calcul est déterministe et résistant à la manipulation.

### 6.2 Service des Relays

Pendant une session, l'Application envoie ses requêtes (les Relays) via une Gateway, qui les dirige vers les Suppliers assignés. Un Relay peut être un appel à une API de données, une requête d'inférence à un LLM ou une requête blockchain (« Quel est le solde de ce portefeuille ? »), selon ce que propose le service enregistré sur la blockchain. Le RelayMiner du Supplier interroge son service en arrière-plan et renvoie la réponse.

### 6.3 Soumission des Claims

Une fois la fenêtre de session close, chaque Supplier soumet un Claim : une déclaration enregistrée sur la blockchain qui indique combien de Relays il a servis. C'est comme une feuille de temps : « J'ai servi 50 000 Relays pour `eth` pendant la session n° 12345. »

### 6.4 Vérification des Proofs

Le protocole ne prend pas les déclarations pour argent comptant. Il exige de chaque Supplier un Proof, une preuve cryptographique que le travail a bien eu lieu. Pocket utilise une technique appelée preuves probabilistes : le protocole sélectionne au hasard certains Relays de la session, et le Supplier doit prouver que ces Relays précis ont été servis correctement. Si l'échantillon est valide, le Claim est accepté en entier.

Les preuves probabilistes ressemblent à un contrôle fiscal. L'inspecteur ne vérifie pas chaque reçu : il contrôle un échantillon au hasard. Si l'échantillon est propre, la déclaration entière est acceptée ; sinon, des vérifications supplémentaires suivent. Cela garde les coûts de vérification bas tout en rendant la triche mathématiquement impraticable.

### 6.5 Règlement

Une fois la preuve validée, le protocole règle le Claim :

- **Burn (destruction) :** du POKT est détruit à partir de la mise de l'Application, proportionnellement aux unités de calcul consommées.
- **Mint (émission) :** de nouveaux POKT sont émis. Le ratio d'émission, actuellement de 0,975, fixe la part des POKT détruits qui est réémise ; le reste est définitivement retiré de la circulation (déflation PIP-41).
- **Distribution :** les POKT émis sont répartis entre les participants :

| Bénéficiaire | Part |
|---|---:|
| Supplier | 79 % |
| Validators | 14 % |
| Trésorerie de la DAO | 4,5 % |
| Propriétaire du service | 2,5 % |

## 7. La boucle économique

Cela crée un cycle qui s'auto-entretient :

**Les Applications détruisent du POKT → les Suppliers gagnent du POKT → davantage de Suppliers rejoignent le réseau → meilleur service → plus d'Applications utilisent le réseau → plus de POKT détruit.**

En détail :

1. Les Applications utilisent du POKT pour accéder aux services.
2. Les Relays traités consomment des unités de calcul.
3. Le protocole vérifie le travail déclaré par les Suppliers.
4. Les récompenses sont distribuées lorsque les conditions de règlement sont remplies.
5. Les Suppliers sont incités à continuer de proposer leurs services.
6. Une hausse de l'usage peut encourager la création de nouveaux services et l'arrivée de nouveaux participants.

Plus le réseau est utilisé, plus il y a de POKT détruit. Avec la déflation PIP-41, l'offre totale diminue au fil du temps à mesure que l'usage progresse, ce qui aligne les intérêts de chacun sur l'adoption du réseau.

## 8. Les unités de calcul : comment le travail est tarifé

Tous les Relays ne se valent pas : une simple recherche coûte moins cher qu'une complétion de LLM. Pocket utilise des unités de calcul (Compute Units, CU) pour mesurer le travail, et un taux de change contrôlé par la gouvernance convertit les CU en POKT.

**La chaîne :** Relays servis → unités de calcul consommées → uPOKT détruits ou émis (l'uPOKT est la plus petite subdivision du POKT) → POKT distribués.

Le propriétaire de chaque service fixe son prix en CU par Relay lors de l'enregistrement, conformément aux règles du protocole. Une unité de calcul a une valeur fixe en dollars, ce qui garde les prix stables en dollars.

## 9. Les concepts clés

- **Relay :** une requête et sa réponse, servies à travers le protocole, pour n'importe quel service du réseau.
- **POKT :** le jeton natif. Les Applications le détruisent pour consommer des Relays, les Suppliers le gagnent en les servant, et il est légèrement déflationniste au fil du temps. Il intervient aussi dans le staking.
- **Session :** la fenêtre de temps qui attribue un ensemble de Suppliers à une Application donnée, calculée de façon déterministe à partir de l'état de la blockchain plutôt que stockée.
- **Claims et Proofs :** le mécanisme par lequel les Suppliers prouvent le travail réalisé avant que le protocole ne règle le paiement.
- **Supplier :** un participant qui fournit les ressources techniques nécessaires au fonctionnement d'un service.
- **Gateway :** une couche intermédiaire qui achemine les requêtes entre les Applications et les Suppliers.
- **Compute Unit (CU) :** une unité qui mesure le travail nécessaire pour traiter une requête.
- **RelayMiner :** le logiciel des Suppliers qui reçoit et traite les requêtes, communique avec les services en arrière-plan et participe à la soumission des Claims et des Proofs.

## 10. Le protocole Shannon

Shannon est le protocole actuel de Pocket, nommé d'après Claude Shannon, le père de la théorie de l'information. Il a remplacé le protocole d'origine, Morse, et a introduit le relay mining, les Token Logic Modules et une architecture modulaire conçue pour passer à l'échelle. Il est construit à partir du Cosmos SDK et du moteur de consensus CometBFT.

Pour l'architecture technique, voir **Shannon Architecture**. Pour l'historique de la migration de Morse vers Shannon, voir **Shannon Upgrade**.

## 11. Prochaines étapes

- **Développeurs de services :** Services, pour publier votre API et être payé à chaque requête.
- **Développeurs d'agents :** Agent Services, pour appeler des services à la requête, sans compte ni clé.
- **RPC blockchain :** Developers, avec des points d'accès publics gratuits, en 30 secondes.
- **Détenteurs de POKT :** Token & Staking, pour comprendre le POKT et les options de staking.
- **Opérateurs de nœuds :** Node Operators, pour exploiter l'infrastructure et gagner du POKT.
- **Aller plus loin :** Sessions, Claims & Proofs, le détail technique du cycle de vie d'un Relay.
- **Tokenomics :** POKT Tokenomics, le modèle économique complet.
- **Contributeurs techniques :** la documentation du protocole Shannon, pour comprendre son architecture et les possibilités de contribution.

Pocket Network repose sur la collaboration entre développeurs, opérateurs et autres participants. En comprenant le rôle de chacun, il devient plus facile de découvrir comment contribuer à cet écosystème décentralisé.

---

**Ressource originale :** [About Pocket Network](https://docs.pocket.network/get-started/about-pocket/)

**Statut :** traduction communautaire. Consultez la ressource originale pour les mises à jour et vérifiez les données techniques sensibles avant publication.
