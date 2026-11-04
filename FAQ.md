# FAQ

## 🇫🇷 Français

**Le prix en jeu n'est pas celui affiché.**
Les prix viennent d'[UEX](https://uexcorp.space) : ce sont des relevés faits par des joueurs, plus ou moins récents. Regardez l'âge des données (vert < 24 h, orange < 72 h, rouge au-delà) et réglez **Données max.** dans les filtres. En cas de doute, faites un [contrôle](Checks).

**Pourquoi le classement diffère de SC Trade Tools ?**
Les prix sont quasiment les mêmes. Mais SC Trade Tools classe les routes par **bénéfice par minute**, alors que SC Hauling classe par **bénéfice par SCU** par défaut. Vous pouvez changer le tri.

**Pourquoi le stock n'est-il pas pris en compte ?**
Les stocks changent très vite en jeu. Le calcul suppose un vaisseau plein : seul votre budget le limite. Le stock relevé est affiché à titre indicatif.

**Les temps de trajet sont-ils exacts ?**
Ce sont des estimations : arrêts (station, ville, avant-poste), saut quantique, chargement, traversée d'un trou de ver. Ajustez ces valeurs à votre vaisseau dans **Réglages › Estimation du temps de trajet**.

**Où sont mes données ? Puis-je les retrouver sur un autre appareil ?**
Elles sont stockées dans votre navigateur, sur cet appareil uniquement (le site et un fichier ouvert en local ont chacun les leurs). Pour tout transférer : **Réglages › Exporter mes données (JSON)**, puis **Importer…** sur l'autre appareil ou l'autre page. Le token et la secret key ne sont jamais exportés. Vider les données du site les efface.

**Comment savoir si j'ai la dernière version ?**
Si une page reste ouverte longtemps, un **bandeau jaune** apparaît dès qu'une nouvelle version est publiée : cliquez sur **Recharger la page**. Vous pouvez aussi vérifier dans **Réglages › À propos › Vérifier les mises à jour**. Depuis un fichier téléchargé, le bandeau propose d'ouvrir le site à jour.

**Le token UEX est-il obligatoire ? Est-il en sécurité ?**
Non, mais il est **recommandé** (gratuit) : avec votre token, UEX sait quelle application l'interroge et compte vos requêtes à part. Un rappel discret s'affiche en haut tant qu'il n'est pas enregistré (masquable 30 jours). Il reste dans votre navigateur et n'est envoyé qu'à UEX. Ne le partagez pas : chaque joueur crée le sien.

**Puis-je envoyer mes propres relevés de prix à UEX ?**
Oui, depuis les [Contrôles](Checks) si vous êtes datarunner UEX. Pendant vos 90 premiers jours, UEX exige une capture d'écran du terminal pour chaque relevé.

**D'où viennent les données de minage ? Sont-elles à jour ?**
De [scmdb.net](https://scmdb.net), via leur miroir GitHub, avec leur accord. Un script les met à jour **automatiquement chaque jour** ; à un nouveau patch, les pages Signatures et Lieu suivent toutes seules.

**L'application utilise-t-elle des cookies ?**
Non : aucun cookie, aucun pistage, aucune publicité. La page contacte seulement l'API d'UEX et son propre site (anjclerc.github.io), pour vérifier les mises à jour et charger les données de minage préparées. Elle ne contacte jamais directement scmdb ni SC Trade Tools.

**Une ressource n'apparaît pas dans Ressources.**
Vérifiez les filtres (système, âge des données, illégales, stations uniquement). Une ressource sans aucune route rentable est masquée ; le compteur en haut de la liste l'indique.

## 🇬🇧 English

**The in-game price differs from the one shown.**
Prices come from [UEX](https://uexcorp.space): they are reports made by players, more or less recent. Check the data age (green < 24 h, orange < 72 h, red beyond) and set **Max data age** in the filters. When in doubt, run a [check](Checks).

**Why does the ranking differ from SC Trade Tools?**
Prices are almost the same. But SC Trade Tools ranks routes by **profit per minute**, while SC Hauling ranks by **profit per SCU** by default. You can change the sorting.

**Why isn't stock taken into account?**
Stocks change very quickly in game. The calculation assumes a full ship: only your budget limits it. The reported stock is shown as an indication.

**Are trip times accurate?**
They are estimates: stops (station, city, outpost), quantum jump, loading, wormhole crossing. Adjust these values to your ship in **Settings › Trip time estimate**.

**Where is my data? Can I get it on another device?**
It is stored in your browser, on this device only (the website and a locally opened file each have their own). To move everything: **Settings › Export my data (JSON)**, then **Import…** on the other device or page. The token and secret key are never exported. Clearing the site data erases it.

**How do I know I have the latest version?**
If a page stays open for a long time, a **yellow banner** appears as soon as a new version is published: click **Reload the page**. You can also check in **Settings › About › Check for updates**. From a downloaded file, the banner offers to open the up-to-date site.

**Is the UEX token required? Is it safe?**
No, but it is **recommended** (free): with your token, UEX knows which app is calling it and counts your requests separately. A discreet reminder shows at the top until one is saved (can be hidden for 30 days). It stays in your browser and is only sent to UEX. Do not share it: every player creates their own.

**Can I submit my own price reports to UEX?**
Yes, from [Checks](Checks) if you are a UEX datarunner. During your first 90 days, UEX requires a screenshot of the terminal for every report.

**Where does the mining data come from? Is it up to date?**
From [scmdb.net](https://scmdb.net), through their GitHub mirror, with their permission. A script updates it **automatically every day**; after a new patch, the Signatures and Location pages follow on their own.

**Does the app use cookies?**
No: no cookies, no tracking, no ads. The page only contacts the UEX API and its own site (anjclerc.github.io), to check for updates and load the prepared mining data. It never contacts scmdb or SC Trade Tools directly.

**A resource doesn't show up in Resources.**
Check the filters (system, data age, illegal, stations only). A resource with no profitable route is hidden; the counter at the top of the list tells you how many.
