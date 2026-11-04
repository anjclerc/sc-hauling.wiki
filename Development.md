# Développement / Development

## 🇫🇷 Français

### Structure
Toute l'application tient dans **`index.html`** : HTML, CSS et JavaScript, sans dépendance ni étape de compilation. Pour la tester, ouvrez le fichier dans un navigateur. Il est publié tel quel par GitHub Pages depuis la branche `main`.

### Sources de données
- **API UEX 2.0** (`https://api.uexcorp.uk/2.0/`), lue directement depuis le navigateur. Les appels utilisés (`commodities_prices_all`, `terminals?type=commodity`, `commodities`, `vehicles`, `terminals_distances`) sont publics. Le token, facultatif, est envoyé dans l'en-tête `Authorization: Bearer …`. Les réponses sont mises en cache dans le navigateur (prix : 30 min).
- **Données de minage** : [scmdb.net](https://scmdb.net), via leur miroir GitHub [KrovaxCode/SCMDB_DATA](https://github.com/KrovaxCode/SCMDB_DATA) (scmdb.net en secours). Une copie est intégrée au fichier (constante `MINING`) ; au démarrage, la page charge `data/mining.json` et la remplace si elle est valide.
- **Envoi de relevés à UEX** : `POST data_submit` avec `Authorization: Bearer <token>` et la secret key dans l'en-tête **`secret_key`** (l'en-tête `secret-key` de la documentation est bloqué par le navigateur, CORS). Page de diagnostic : `tools/uex-envoi-test.html` (mode test).

### Mise à jour automatique des données
Le workflow **« Mise à jour des données »** (`.github/workflows/update-data.yml`) lance chaque jour `node scripts/update-data.mjs`, et à la demande via **Actions › Run workflow**. Il écrit dans `data/` :
- `mining.json` : minage converti par `scripts/mining.mjs` au format compact de l'appli ;
- `sctrade.json` : derniers prix relevés sur SC Trade Tools, pour la comparaison avec UEX (désactivé tant que `SCTT_ENABLED` vaut `'false'` dans le workflow) ;
- `meta.json` : version et date de chaque source.
Il ne publie un commit que si quelque chose a changé. En cas d'échec, les fichiers précédents restent en place.

### Stockage
Tout est dans le `localStorage` du navigateur, avec le préfixe `sch.`. Aucun serveur, aucun cookie.

### Traduction
Le code est écrit en français. En anglais, une couche de traduction remplace les textes à l'affichage : dictionnaire `I18N_EN`, motifs `I18N_EN_RE` et `I18N_EN_POST`. **Tout nouveau texte français doit aussi être ajouté à `I18N_EN`**, sinon il restera en français dans la version anglaise. Pour vérifier, passez en English dans Réglages et parcourez chaque onglet.

### Publier une nouvelle version
Changez **`APP_VERSION`** (date-heure au format `AAAA-MM-JJTHH:MM`) à chaque publication : c'est ce numéro qui déclenche le bandeau « nouvelle version » chez les utilisateurs.

### Ne jamais publier de token
`config.js` (token et secret key personnels, lus s'il est à côté du fichier) est exclu par `.gitignore`. Vérifiez qu'aucun token ni aucune clé n'est présent dans le code avant un commit.

### Proposer une modification
Faites un fork, modifiez `index.html`, testez en français et en anglais, puis ouvrez une pull request en décrivant le changement. Pour une idée sans code, préférez une [suggestion](Bugs-and-suggestions).

## 🇬🇧 English

### Structure
The whole app lives in **`index.html`**: HTML, CSS and JavaScript, with no dependencies and no build step. To test it, open the file in a browser. It is published as-is by GitHub Pages from the `main` branch.

### Data sources
- **UEX API 2.0** (`https://api.uexcorp.uk/2.0/`), read directly from the browser. The calls used (`commodities_prices_all`, `terminals?type=commodity`, `commodities`, `vehicles`, `terminals_distances`) are public. The optional token is sent in the `Authorization: Bearer …` header. Responses are cached in the browser (prices: 30 min).
- **Mining data**: [scmdb.net](https://scmdb.net), through their GitHub mirror [KrovaxCode/SCMDB_DATA](https://github.com/KrovaxCode/SCMDB_DATA) (scmdb.net as a fallback). A copy is embedded in the file (`MINING` constant); at startup, the page loads `data/mining.json` and replaces it if valid.
- **Submitting reports to UEX**: `POST data_submit` with `Authorization: Bearer <token>` and the secret key in the **`secret_key`** header (the documented `secret-key` header is blocked by browsers, CORS). Diagnostic page: `tools/uex-envoi-test.html` (test mode).

### Automatic data updates
The **"Mise à jour des données"** workflow (`.github/workflows/update-data.yml`) runs `node scripts/update-data.mjs` every day, and on demand via **Actions › Run workflow**. It writes to `data/`:
- `mining.json`: mining data converted by `scripts/mining.mjs` to the app's compact format;
- `sctrade.json`: latest prices reported on SC Trade Tools, for the comparison with UEX (disabled while `SCTT_ENABLED` is `'false'` in the workflow);
- `meta.json`: version and date of each source.
It only commits when something changed. If a source fails, the previous files stay in place.

### Storage
Everything is in the browser's `localStorage`, with the `sch.` prefix. No server, no cookies.

### Translation
The code is written in French. In English, a translation layer replaces texts at display time: dictionary `I18N_EN`, patterns `I18N_EN_RE` and `I18N_EN_POST`. **Every new French text must also be added to `I18N_EN`**, or it will stay in French in the English version. To check, switch to English in Settings and go through every tab.

### Publishing a new version
Change **`APP_VERSION`** (date-time as `YYYY-MM-DDTHH:MM`) on every release: this number triggers the "new version" banner for users.

### Never publish a token
`config.js` (personal token and secret key, read if it sits next to the file) is excluded by `.gitignore`. Make sure no token or key is present in the code before committing.

### Propose a change
Fork the repository, edit `index.html`, test it in French and English, then open a pull request describing the change. For an idea without code, prefer a [suggestion](Bugs-and-suggestions).
