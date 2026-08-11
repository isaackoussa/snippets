# 💻 Aide-Mémoire R · VBA · Python

Application web : boîte à outils de snippets **R**, **VBA Excel** et
**Python (Data Mining)** — recherche, filtres, snippet du jour,
bouton copier. 132 snippets, un seul fichier `public/index.html`.

## Structure (identique au dépôt existant)

```
netlify-aidemem/
├── public/                 ← le site (index.html + icônes + og-image)
│   ├── index.html
│   ├── favicon-32.png
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── apple-touch-icon.png
│   └── og-image.png
├── netlify/
│   └── functions/          ← GARDE tes fonctions existantes ici
├── netlify.toml            ← publish = "public"
├── package.json
└── README.md
```

## Mise à jour du dépôt existant

⚠️ **Ne remplace que le dossier `public/`** — conserve ton dossier
`netlify/` (tes fonctions) et ton `package.json` s'il contient des
dépendances.

```bash
# Dans ton dossier netlify-aidemem existant :
# 1. remplacer le contenu de public/ par les nouveaux fichiers
# 2. puis :
git add .
git commit -m "v2 : 132 snippets + icônes + image de partage"
git push
```

Netlify redéploie automatiquement à chaque push. 🚀

## Fonction d'inscription (optionnelle)

La porte email tente un `POST` vers
`/.netlify/functions/subscribe` avec `{ "email": "..." }`.

- Si ta fonction d'inscription existe déjà sous ce nom, elle
  recevra les emails automatiquement.
- Si elle porte un autre nom, adapte l'URL dans `index.html`
  (fonction `entrer()`), ou ignore : l'échec est silencieux et
  n'empêche pas l'accès au site.

## Test en local

```bash
npm install -g netlify-cli   # une seule fois
netlify dev                  # sert public/ + les fonctions
```

## Ajouter un snippet

Dans `public/index.html`, ajouter un objet au tableau `SNIPPETS` :

```js
{cat:"r",            // "r", "vba" ou "py"
 titre:"Mon titre",
 src:"Référence",
 desc:"Courte description.",
 code:`mon code ici`},
```
