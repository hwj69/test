# Pseudonymiseur TAC : dossier de reprise

Ce document permet de reprendre le projet dans une nouvelle session ou un projet Claude Code. État au 06/12/2026.

## 1. Objectif

Construire un outil web de **pseudonymisation de fichiers**, entièrement exécuté dans le navigateur, pour les collaborateurs du cabinet Talenz Ares (pôle TAC). L'outil :
- remplace les données personnelles par des codes avant un envoi à une IA ou à un tiers ;
- produit une table de correspondance ;
- remet les vrais noms dans l'analyse reçue (ré-identification).

L'outil reprend les fonctions de l'Anonymiseur World of Numeric et **corrige les limites relevées lors de l'audit**. Le code est écrit par nous : **aucune reprise du code de World of Numeric**, qui n'est pas publié sous licence libre.

## 2. Historique et décisions

| Date | Étape | Résultat |
|---|---|---|
| 16/11/2026 | Audit de l'Anonymiseur World of Numeric | Rapport, scripts et preuves dans `analyse-anonymiseur/` (voir `README.md`) |
| 16/11/2026 | Tests complémentaires (Office, OCR, ré-identification, chiffrement) | Limites L1 à L9, voir ci-dessous |
| 16/11/2026 | Décision : développer notre propre outil | Faisable ; format pas encore arrêté (§5) |
| 16/11/2026 | Maquettes d'interface (Claude Design) | Canevas https://claude.ai/artifact/GXT8vhVKXoZp4K7Uh5Rr5o (privé), sources dans `maquettes/` |
| 17/11/2026 | Commentaire de l'utilisateur intégré | Réglages conservés sur le poste, mot de passe par défaut, thème Clair / Sombre / Système |

### Limites de l'outil audité, à corriger dès la conception

| # | Limite constatée | Correction attendue dans notre outil |
|---|---|---|
| L1 | PDF : IBAN coupé par un retour à la ligne non détecté | Reconstituer les lignes avant la détection, poser un bandeau sur chaque fragment, alerte « à vérifier » |
| L2 | Date de naissance, code postal et ville laissés visibles | Masquer les dates proches de « né le » ; proposer code postal et ville avec l'adresse |
| L3 | FEC : le code auxiliaire garde 3 lettres d'origine | Remplacer le code entièrement (`CLT_AUX_0001`) |
| L4 | N° de sécurité sociale à clé invalide ignoré | Le proposer en suggestion « à vérifier » |
| L5 | Ré-identification possible par recoupement | Jauge de risque résiduel avant l'export (dates, montants atypiques, lieux) |
| L6 | Excel : onglets masqués non traités | Alerte bloquante : traiter ou exclure chaque onglet |
| L7 | Excel : noms d'onglets non traités | Proposer un renommage ; nettoyer aussi les propriétés du fichier |
| L8 | Ré-identification sensible à la casse | Reconnaître `nom_0001` comme `[NOM_0001]` |
| L9 | Nombre d'itérations PBKDF2 mal affiché | Afficher la valeur réelle |

### Points forts de l'outil audité, à reproduire

- Verrou réseau total : politique de sécurité du navigateur `connect-src 'none'` sur la page et les workers.
- Word et PowerPoint : en-têtes, pieds de page, notes de l'orateur, texte découpé par la mise en forme, métadonnées.
- Sortie PDF en images, sans texte récupérable sous les bandeaux ; métadonnées EXIF des photos supprimées.
- FEC : 18 colonnes et soldes conservés.
- Table chiffrée : AES-256-GCM, PBKDF2-SHA-256 en 600 000 itérations (seuil OWASP), sel et IV aléatoires.

## 3. Spécifications fonctionnelles

La référence visuelle et fonctionnelle, ce sont les maquettes (`maquettes/`, en particulier `Main.dc.html`, le prototype cliquable du parcours complet).

1. **Accueil** : zone de dépôt ; formats FEC (.txt, .csv), Excel, Word, PowerPoint, PDF, images ; bandeau « Traitement local ».
2. **Avertissement** à la première utilisation (détection non exhaustive, relecture obligatoire, responsabilité de l'utilisateur), mémorisé ensuite.
3. **Analyse** par étapes, lisible même si elle dure plus d'une minute (OCR).
4. **Vérification** : éléments groupés par catégorie ; pour chacun, changer le code, laisser visible ou masquer partout ; recherche et filtres.
5. **Suggestions « À masquer aussi ? »** : rien n'est masqué sans un clic ; ajout manuel possible.
6. **Relecture avant / après** : sélection à la souris pour masquer ; aperçu PDF avec bandeaux.
7. **Alertes** : onglets masqués (bloquant), nom d'onglet nominatif, identifiant PDF reconstitué, risque résiduel, soldes du FEC.
8. **Export** : « À envoyer » et « À garder chez vous » séparés ; table protégée par défaut ; chaque téléchargement confirmé.
9. **Ré-identification** : table, puis mot de passe, puis analyse (fichier ou texte collé) ; codes inconnus signalés.
10. **Paramètres** : apparence (Clair / Sombre / Système) ; mot de passe par défaut (ne pas mémoriser / jusqu'à la fermeture de l'onglet, recommandé / sur le poste, avec avertissement) ; catégories ; modèles de codes ; règles personnalisées ; export, import et réinitialisation des réglages.
11. **États et erreurs** : format refusé, fichier illisible, fichier volumineux, mot de passe incorrect, table non téléchargée, « aucune information détectée » traité comme suspect.

**Persistance** : les réglages sont gardés sur le poste (localStorage). Les fichiers, les résultats et les tables ne sont **jamais** stockés.

**Charte graphique du pôle TAC** : marine #2F385B, texte #313C5B, accent unique vert sauge #558787 (grands caractères et éléments graphiques uniquement), vert Talenz #C4C910 (filets fins et logo seulement), fond clair #DCE6F2. Titres Arial Rounded MT Bold (à défaut Arial gras), texte Raleway (à défaut Arial). Pas de dégradé, pas d'emoji. Accessibilité AA. Le logo est à fournir par l'utilisateur.

**Vocabulaire** : « pseudonymisation », jamais « anonymisation » ni « anonyme ».

## 4. Architecture technique proposée (à valider)

- Fichier HTML autonome (ou petite application Vite construite en un fichier), sans serveur, avec un en-tête de sécurité `connect-src 'none'`.
- Bibliothèques, embarquées dans le fichier (aucun CDN à l'exécution) :
  - JSZip (Word, PowerPoint, Excel en XML) ;
  - SheetJS (lecture d'Excel, à vérifier : la licence de la version CDN) ;
  - pdf.js (lecture des PDF) ;
  - tesseract.js avec le modèle français embarqué (OCR) ;
  - Web Crypto (chiffrement de la table).
- Détection : règles et expressions régulières, avec contrôles de clé (IBAN mod 97, NIR, SIREN/SIRET Luhn), dictionnaires de prénoms (données INSEE en licence ouverte) et contexte.
- Tests : réutiliser les jeux de test fictifs et les scripts Playwright de `analyse-anonymiseur/` (aucune requête sortante, aucun résidu dans le XML, aller-retour de ré-identification identique, déchiffrement indépendant).
- Découpage proposé :
  - phase 1 : FEC, texte et Office ;
  - phase 2 : PDF et OCR ;
  - phase 3 : ré-identification et chiffrement.

## 5. Décisions en attente (à demander à l'utilisateur en début de reprise)

1. **Format** : fichier HTML autonome (recommandé pour des données réelles), artifact claude.ai (démonstration avec données fictives), ou les deux à partir du même code.
2. **Périmètre de départ** : phase 1 seule, ou tout d'un coup.
3. **Écran « Mes fichiers »** (traitement de plusieurs fichiers à la suite avec la même table) : proposé, pas encore validé.
4. **Logo** du cabinet à fournir.
5. **Validations IT / DPO** :
   - outil approuvé par la charte IA ;
   - stockage durable du mot de passe par défaut dans le navigateur (risque : toute personne qui accède à la session Windows peut ouvrir les tables) ;
   - lieu d'hébergement (poste, intranet).

## 6. Cadre et exigences de l'utilisateur

- Réponses en français, concises, l'essentiel d'abord ; niveau expert.
- Sources citées pour tout fait, chiffre ou référence légale ; faits vérifiés distingués de l'incertain.
- Charte IA du cabinet : signaler toute donnée de niveau 1 ou interdite ; **données de test 100 % fictives**.
- Toute production destinée à un tiers est relue et validée par un humain.
- Questions IT et DPO : analyse RGPD et AI Act, options avec avantages, risques et prérequis.

## 7. Fichiers du dépôt

| Chemin | Contenu |
|---|---|
| `analyse-anonymiseur/README.md` | Rapport d'audit complet (lots 1 et 2) |
| `analyse-anonymiseur/scripts/` | Scripts Playwright et Python de test (`gen.js`, `restore.js`, `residus.py`, `decrypt.py`…) |
| `analyse-anonymiseur/jeux-de-test/` | Fichiers fictifs : FEC, courrier, docx, xlsx, pptx, PDF, images |
| `analyse-anonymiseur/resultats/` | Sorties de l'outil audité (preuves) |
| `pseudonymiseur/maquettes/` | Sources des maquettes (format `.dc.html` de Claude Design ; elles s'affichent dans le canevas, pas seules) |
| `pseudonymiseur/REPRISE.md` | Ce document |
| `pseudonymiseur/CLAUDE.md` | Consignes pour Claude dans ce dossier |
| `pseudonymiseur/PARAMETRAGE-PROJET.md` | Paramétrage du projet Claude Code, consignes à coller, premier message |

Branche Git : `ccr-1bce9a94-irz93n` du dépôt `hwj69/test`.
