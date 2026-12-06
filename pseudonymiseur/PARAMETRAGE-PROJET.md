# Paramétrage du projet Claude Code (bêta) : Pseudonymiseur TAC

Source : documentation Claude Code, « Claude Projects », https://code.claude.com/docs/en/claude-projects.md (consultée le 06/12/2026, fonction en bêta : les libellés peuvent changer).

## 0. La branche (décision du 06/12/2026 : on reste sur `ccr-1bce9a94-irz93n`, la fusion dans `main` sera traitée dans le projet)

Les fichiers de reprise sont sur la branche `ccr-1bce9a94-irz93n` de `hwj69/test`, **pas sur `main`**. Un nouveau fil part a priori de la branche par défaut (`main`). Ce comportement est déduit du fonctionnement des sessions cloud, sans confirmation dans la documentation des projets. Dans ce cas, le fil ne verrait ni `pseudonymiseur/` ni `analyse-anonymiseur/`.

| Option | Comment | Avantages | Inconvénients |
|---|---|---|---|
| B. Fusionner la branche dans `main` (à décider dans le projet) | Pull request de `ccr-1bce9a94-irz93n` vers `main`, relue puis fusionnée par vous | Chaque fil trouve tout, sans manipulation | Une fusion à faire une fois |
| **C. Rester sur la branche (retenu)** | Les consignes du projet (§3) disent aux fils de récupérer la branche | Aucune action Git | Fragile : un fil qui saute la consigne travaille sur `main` sans le dossier |
| A. Dépôt dédié (facultatif, plus tard) | Nouveau dépôt avec `pseudonymiseur/` et `analyse-anonymiseur/` | Séparé de l'application Vue de `hwj69/test` | Pas nécessaire pour continuer |

Les consignes du §3 fonctionnent dans les trois cas.

## 1. Prérequis

- Offre Pro, Max, Ultra, Team ou Enterprise. En Team / Enterprise, un Owner doit activer « Cloud sessions », « Chat and Cowork unified » et « Project coordinator ».
- App GitHub Claude installée sur le dépôt, avec droit de push (https://github.com/apps/claude/installations/select_target).
- Un projet **ne se partage pas** : il est personnel.
- Les fils cloud ne chargent ni `.mcp.json`, ni les hooks, permissions ou variables de `.claude/settings.json`.
- Les modifications des réglages s'appliquent aux **nouveaux** fils seulement. Supprimer le projet supprime ses fils.

## 2. Création

Deux chemins :
- depuis cette session cloud : menu de la session → **Continue in project** (Pro / Max / Ultra) ;
- ou barre latérale → **Projects** → **New project**.

| Champ | Valeur |
|---|---|
| Name | `Pseudonymiseur TAC` |
| What do you want to work on? | `Développer un outil web de pseudonymisation de fichiers exécuté à 100 % dans le navigateur, qui corrige les limites L1 à L9 relevées sur l'Anonymiseur World of Numeric. Point de départ : pseudonymiseur/REPRISE.md.` |
| Context → GitHub | Dépôt `hwj69/test` |
| Context → fichiers | Rien d'autre : tout est dans le dépôt. **Aucun fichier client réel.** |
| Project coordinator | Activé |

Réglages ensuite (Settings du projet) :

| Onglet | Réglage | Valeur conseillée |
|---|---|---|
| General | Icône | Cadenas ou bouclier |
| General | Threads model / effort | Sonnet, effort moyen pour le développement courant. Opus, effort élevé pour l'architecture, la détection et le chiffrement (à changer au cas par cas) |
| Memory | Project instructions | Texte du §3 (environ 2 500 caractères, limite 16 000) |
| Environment | Repositories | `hwj69/test` |

## 3. Project instructions (à coller dans Settings → Memory)

```
Projet : Pseudonymiseur TAC (cabinet Talenz Ares, pôle TAC).
Outil web de pseudonymisation de fichiers (FEC, Excel, Word, PowerPoint, PDF, images), exécuté à 100 % dans le navigateur, avec table de correspondance chiffrée et ré-identification.

Avant toute chose
- Le travail est sur la branche ccr-1bce9a94-irz93n, pas sur main. Si pseudonymiseur/ est absent : git fetch origin ccr-1bce9a94-irz93n && git checkout ccr-1bce9a94-irz93n. Les branches des fils partent de cette branche, et leurs pull requests visent cette branche, pas main, tant que la fusion dans main n'a pas été décidée.
- Lire pseudonymiseur/REPRISE.md (contexte, limites L1 à L9, spécifications, décisions en attente) et pseudonymiseur/CLAUDE.md.
- Les maquettes de référence sont dans pseudonymiseur/maquettes/ ; Main.dc.html est le prototype du parcours complet.

Règles
- Répondre en français, concis, l'essentiel d'abord, niveau expert.
- Citer la source de tout chiffre, seuil ou référence légale ; distinguer vérifié et incertain.
- Code original : ne jamais reprendre ni copier le code de World of Numeric.
- Données de test 100 % fictives (analyse-anonymiseur/jeux-de-test/). Si un fichier semble contenir des données réelles, de niveau 1 ou interdites selon la charte IA (santé, infractions, opinions, religion, syndicat, origine, PPE, dossiers d'audit sensibles), s'arrêter et le signaler.
- Vocabulaire : « pseudonymisation », jamais « anonymisation » ni « anonyme ».
- Aucune requête réseau à l'exécution : bibliothèques embarquées, CSP connect-src 'none' sur la page et les workers ; test Playwright qui journalise les requêtes.
- Seuls les réglages vont dans localStorage ; jamais les fichiers, résultats ou tables. Mot de passe par défaut : par défaut en sessionStorage (jusqu'à fermeture de l'onglet).
- Chiffrement de la table : Web Crypto, AES-256-GCM, PBKDF2-SHA-256 600 000 itérations minimum, sel 16 octets, IV 12 octets aléatoires ; afficher la valeur réelle.
- Chaque limite L1 à L9 a un test automatisé. Ne jamais désactiver un test pour passer au vert.
- Charte graphique TAC et accessibilité AA (REPRISE.md §3).
- Licences des bibliothèques vérifiées et notées avant ajout.

Organisation
- Un fil par lot : 0 socle et banc de test ; 1 FEC, texte, Office ; 2 PDF et OCR ; 3 ré-identification et chiffrement ; 4 paramètres, thème, mot de passe par défaut.
- Chaque fil : branche dédiée, commits en français, pull request vers la branche de travail, pas de fusion sans accord.
- Mettre à jour REPRISE.md (historique et décisions) à la fin de chaque lot.
- Toute production destinée à un tiers est relue et validée par un humain ; stockage, sécurité et hébergement à valider avec l'IT et le DPO.
```

## 4. Premier message au coordinateur

```
Bonjour. On reprend le projet Pseudonymiseur TAC.

1. Place-toi sur la branche ccr-1bce9a94-irz93n (le travail n'est pas sur main). Lis pseudonymiseur/REPRISE.md et pseudonymiseur/CLAUDE.md, puis vérifie que le dépôt contient bien analyse-anonymiseur/ (scripts et jeux de test) et pseudonymiseur/maquettes/.
2. Fais-moi en 10 lignes maximum un état des lieux : ce qui est acquis, ce qui manque, les risques.
3. Pose-moi les décisions en attente du §5 de REPRISE.md (format, périmètre de départ, écran « Mes fichiers », logo, validations IT/DPO), plus la fusion de la branche dans main, avec ta recommandation pour chacune.
4. Une fois que j'ai répondu, propose le découpage en fils (un par lot), avec pour chacun : objectif, critères d'acceptation (dont les limites L1 à L9 concernées), tests, modèle et effort conseillés.

Ne lance aucun fil et n'écris aucun code avant ma validation.
```

## 5. Après la création

- Vérifier dans le premier fil que `CLAUDE.md` et `REPRISE.md` sont bien lus (lui demander de citer les limites L1 à L9).
- Décisions à préparer avant le premier message, pour aller vite :
  - format : fichier HTML autonome (recommandé), artifact de démonstration, ou les deux ;
  - périmètre : phase 1 seule (recommandé) ou tout ;
  - écran « Mes fichiers » : oui / non ;
  - logo du cabinet.
- Côté IT / DPO : ouvrir le sujet de l'approbation de l'outil au titre de la charte IA et du stockage durable du mot de passe par défaut.
