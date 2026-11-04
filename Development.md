# Développement / Development

## 🇫🇷 Français

### Structure
Toute l'application tient dans **`index.html`** : HTML, CSS et JavaScript, sans dépendance ni étape de compilation. Pour la tester, ouvrez le fichier dans un navigateur. Il est publié tel quel par GitHub Pages depuis la branche `main`.

### Sources de données
- **API UEX 2.0** (`https://api.uexcorp.uk/2.0/`), lue directement depuis le navigateur. Les appels utilisés (`commodities_prices_all`, `terminals?type=commodity`, `commodities`, `vehicles`, `terminals_distances`) sont publics. Le token, facultatif, est envoyé dans l'en-tête `Authorization: Bearer …`. Les réponses sont mises en cache dans le navigateur (prix : 30 min).
- **Données de minage** : figées dans le fichier (constante `MINING`). Elles sont extraites de [scmdb.net](https://scmdb.net) (`mining_data-<version>.json`) et **à régénérer à chaque nouvelle version du jeu**.

### Stockage
Tout est dans le `localStorage` du navigateur, avec le préfixe `sch.`. Aucun serveur, aucun cookie.

### Traduction
Le code est écrit en français. En anglais, une couche de traduction remplace les textes à l'affichage : dictionnaire `I18N_EN`, motifs `I18N_EN_RE` et `I18N_EN_POST`. **Tout nouveau texte français doit aussi être ajouté à `I18N_EN`**, sinon il restera en français dans la version anglaise. Pour vérifier, passez en English dans Réglages et parcourez chaque onglet.

### Ne jamais publier de token
`config.js` (token personnel, lu s'il est à côté du fichier) est exclu par `.gitignore`. Vérifiez qu'aucun token n'est présent dans `index.html` avant un commit.

### Proposer une modification
Faites un fork, modifiez `index.html`, testez en français et en anglais, puis ouvrez une pull request en décrivant le changement. Pour une idée sans code, préférez une [suggestion](Bugs-and-suggestions).

## 🇬🇧 English

### Structure
The whole app lives in **`index.html`**: HTML, CSS and JavaScript, with no dependencies and no build step. To test it, open the file in a browser. It is published as-is by GitHub Pages from the `main` branch.

### Data sources
- **UEX API 2.0** (`https://api.uexcorp.uk/2.0/`), read directly from the browser. The calls used (`commodities_prices_all`, `terminals?type=commodity`, `commodities`, `vehicles`, `terminals_distances`) are public. The optional token is sent in the `Authorization: Bearer …` header. Responses are cached in the browser (prices: 30 min).
- **Mining data**: embedded in the file (`MINING` constant). It is extracted from [scmdb.net](https://scmdb.net) (`mining_data-<version>.json`) and **must be regenerated for each new game version**.

### Storage
Everything is in the browser's `localStorage`, with the `sch.` prefix. No server, no cookies.

### Translation
The code is written in French. In English, a translation layer replaces texts at display time: dictionary `I18N_EN`, patterns `I18N_EN_RE` and `I18N_EN_POST`. **Every new French text must also be added to `I18N_EN`**, or it will stay in French in the English version. To check, switch to English in Settings and go through every tab.

### Never publish a token
`config.js` (personal token, read if it sits next to the file) is excluded by `.gitignore`. Make sure no token is present in `index.html` before committing.

### Propose a change
Fork the repository, edit `index.html`, test it in French and English, then open a pull request describing the change. For an idea without code, prefer a [suggestion](Bugs-and-suggestions).
