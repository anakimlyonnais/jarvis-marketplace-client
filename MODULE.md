# JARVIS Marketplace — Client v1.0.0

Client Web officiel en lecture publique, sans iframe. Le code affiche les modules et projets GitHub du serveur Marketplace via ses API. Le catalogue n'est jamais copié dans le paquet. Les cartes, couleurs, typographie et icônes proviennent de la feuille de style et des SVG du site officiel au moment de la construction.

## Sources et points d'entrée

- `client.js` : code exécutable du client. Exporte `mountMarketplace(root, options)` en module ES. Inclut la feuille de style et les icônes officielles dans un Shadow DOM pour protéger le CSS de l'application hôte.
- `example.html` : application Web vierge, sans dépendance ni iframe.
- `claude-artifact.html` : même client en un seul fichier HTML, proposé à Claude pour un essai dans un artefact.
- `marketplace.json` : version et permissions déclarées.
- `LICENSE` : licence MIT du client.
- `LUCIDE-LICENSE` : licence des icônes utilisées.

Sources de construction dans le dépôt officiel : `client/src/client.js`, `client/src/example.html`, `client/build.py`. `python3 client/build.py` reconstruit le paquet depuis `catalog/static/app.css` et `catalog/static/icons/*.svg`. Le paquet publié inclut le vrai code, sans étape de construction obligatoire pour l'intégrateur.

## Compatibilité et prérequis

- **Web — testé** : Google Chrome headless sur Linux, application Web vierge et API publique réelle, le 16 décembre 2026 (heure de Toronto). Navigateur moderne avec JavaScript ES modules, Fetch, Shadow DOM et accès HTTPS à `https://marketplace.anakimlyonnais.ca` requis.
- **Claude Artifact — non testé dans Claude** : paquet mono-fichier testé dans Google Chrome, mais fonctionnement à confirmer dans l'artefact réel du HUB. L'artefact doit autoriser le JavaScript et les requêtes `fetch` vers l'API officielle. Si sa CSP ou sa politique réseau bloque ces requêtes, ouvrir le site officiel par lien. Ne pas contourner la protection.
- API utilisée : `GET /api/v1/modules`, `GET /api/v1/modules/{owner}/{module}`, `GET /api/v1/github`. La vérification du code installé lit exclusivement la fiche du module officiel `Anakim/jarvis-marketplace-client` lorsqu'elle existe.
- Permissions : requêtes HTTPS GET sans identifiant, ouverture des pages officielles et des archives dans un nouvel onglet. Aucun jeton, cookie, stockage local ou accès aux données de l'hôte.
- Aucun gestionnaire de paquets, dépendance JavaScript, serveur privé ou privilège système.

## Installation Web

1. Examiner la structure, la navigation et la CSP de l'application hôte. Si `connect-src` existe, autoriser `https://marketplace.anakimlyonnais.ca`; si `script-src` interdit les modules locaux, intégrer `client.js` selon le mécanisme de build de l'hôte.
2. Télécharger l'archive de **cette version officielle**, lire ce fichier et conserver les sources. Copier `client.js` dans les assets de l'application ; ne pas retranscrire son contenu dans une conversation.
3. Dans la section Marketplace existante du HUB, ajouter un conteneur pour le navigateur du catalogue. L'exemple minimal est `<div id="marketplace-client"></div>` puis :

   ```js
   import { mountMarketplace } from './client.js';
   const client = mountMarketplace(document.getElementById('marketplace-client'), {
     installedVersion: 'v1.0.0'
   });
   // À la fermeture de la section : client.destroy();
   ```

4. Conserver le registre des modules déjà intégrés dans le HUB. Afficher la bannière bleue « Marketplace », le bouton « Ouvrir le Marketplace », puis seulement les modules du registre du HUB. Le client n'écrit pas dans ce registre. L'intégrateur peut afficher le navigateur du catalogue dans une vue distincte ouverte par ce bouton et appeler `client.openModule('owner/slug')`.
5. Tester le chargement des vrais modules, la recherche, les filtres, une fiche, le téléchargement de code et le lien vers le site officiel. Consigner `v1.0.0` dans le mécanisme de version du HUB.

`example.html` montre l'installation la plus simple : servir `example.html` et `client.js` depuis le même répertoire sur HTTP(S). L'interface utilise uniquement des données publiques. Connexion, favoris, collections, publications et toutes les actions de compte se font sur le site officiel ; la session du site n'est pas transférée à l'hôte.

## Installation dans un artefact Claude

Donner à Claude l'archive officielle ou `claude-artifact.html`. Lui demander d'insérer le vrai code dans la section Marketplace du HUB, avec les adaptations minimales nécessaires à l'artefact et sans iframe. Le fichier mono-page utilise un script inline : sa CSP doit l'autoriser. Tester **dans le vrai HUB** le chargement réseau, la navigation et le rendu mobile. L'intégration Claude n'est pas déclarée compatible avant ce test.

## Mises à jour

Le catalogue et les versions des modules se chargent à chaque ouverture ou appel à `client.refresh()`. Ils ne dépendent pas de la version du client. Le client vérifie séparément la fiche `Anakim/jarvis-marketplace-client` et signale une version officielle supérieure à `installedVersion`. Il n'installe aucun code automatiquement. Les forks ne déclenchent pas de notification. L'intégrateur doit comparer `MODULE.md` et les changements de la nouvelle version, tester dans une branche isolée, préserver ses adaptateurs et mettre à jour sa version enregistrée seulement après validation.

## Désinstallation et rollback

Appeler `client.destroy()`, retirer l'entrée ou le conteneur ajouté à la navigation, puis supprimer les assets installés. Aucun état de catalogue ou registre du HUB n'est modifié par le client. Pour revenir en arrière, restaurer l'archive de la version précédemment installée, remettre son numéro dans `installedVersion` et retester. Les données du HUB restent dans son propre registre.

## Tests et limites

**Test reproductible et résultat observé :** depuis le dépôt officiel, avec Python 3, Node.js, Google Chrome et `playwright-core`, exécuter `python3 client/build.py && node tests/client.mjs`. Si nécessaire, définir `PW_CORE` vers l'installation de `playwright-core` et `CHROME_PATH` vers le binaire Chrome. Environnement utilisé : Google Chrome headless sous Linux, serveur HTTP local et API publique HTTPS du Marketplace. Résultat attendu : tous les contrôles `PASS`, code de sortie 0. Résultat observé le 16 décembre 2026 : tous les contrôles `PASS` (application vierge sans iframe, CSS officiel, recherche, filtre, fiche et archive versionnée, GitHub, mobile 390 px, catalogue réel avec CORS, paquet mono-fichier en navigateur, erreur réseau et désinstallation). Le test dans le vrai HUB Claude reste à faire par son propriétaire.

**Staging officiel :** `deploy/stage.sh up <dossier-de-la-branche>` a répondu sur `/healthz`, `/api/v1/modules` et `/` avec HTTP 200, puis `deploy/stage.sh down` a nettoyé l'environnement. La production a également répondu HTTP 200 sur `/healthz`. La suite Python serveur n'a pas pu être exécutée dans l'interpréteur hôte, car `argon2` n'y est pas installé ; aucun fichier serveur n'a été modifié.

L'API publique ne fournit pas les collections. Leur lien ouvre le site officiel. Le client ne reproduit ni les vues privées ni les formulaires de compte. Les captures et le Markdown détaillé sont consultables sur la fiche officielle. Le rendu garde l'identité visuelle officielle mais certaines fiches ont moins de sections que le site complet.

## Sécurité et questions essentielles

Les données de l'API sont insérées comme texte DOM, sauf les SVG intégrés depuis le dépôt officiel au build. Le client ne demande ni ne stocke de jeton. Télécharger les modules tiers pour les examiner avant exécution ; leur contenu n'est pas exécuté par ce client.

Question pour l'intégrateur seulement si l'environnement ne la révèle pas : où se trouvent la section Marketplace, la navigation et le registre des modules installés du HUB ?
