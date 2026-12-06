# Consignes : projet Pseudonymiseur TAC

- Commencer par lire `REPRISE.md` (contexte, décisions, limites L1 à L9, décisions en attente). Puis demander à l'utilisateur de trancher les décisions en attente du §5 avant de coder.
- Répondre en français, de façon concise, l'essentiel d'abord.
- Le code est écrit par nous : ne jamais reprendre ni copier le code de l'Anonymiseur World of Numeric.
- Données de test : uniquement fictives. Réutiliser `../analyse-anonymiseur/jeux-de-test/`.
- Vocabulaire de l'interface : « pseudonymisation », jamais « anonymisation » ni « anonyme ».
- Aucune requête réseau à l'exécution : bibliothèques embarquées, en-tête de sécurité `connect-src 'none'`. Le vérifier par un test Playwright qui journalise les requêtes.
- Ne jamais stocker les fichiers, les résultats ou les tables. Seuls les réglages vont dans localStorage.
- Charte graphique du pôle TAC et accessibilité AA : voir `REPRISE.md` §3. Les maquettes de `maquettes/` sont la référence.
- Chaque limite L1 à L9 doit avoir un test automatisé qui la couvre.
- Toute production destinée à un tiers est relue et validée par un humain. Les sujets de stockage et de sécurité sont à valider avec l'IT et le DPO.
