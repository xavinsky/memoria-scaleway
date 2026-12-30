# memoria-scaleway

Aide-mémoire Scaleway pour la data, l'IA et le DevOps : un site statique, en français, qui rassemble des
architectures de référence, des syntaxes, un catalogue de produits et un lexique.

Site non officiel, sans lien avec Scaleway.

## Construire le site

```bash
pip install -r requirements.txt
python3 build/build.py      # content/ → www/*.html et www/data/
```

| Élément | Rôle |
|---|---|
| `content/` | Contenu en Markdown : `site.yml` (menu et réglages), `accueil.md`, une section par fichier `<onglet>/<groupe>/<NN>-<slug>.md`, `lexique.md` |
| `build/build.py` | Appel de [moteur-publication](https://github.com/xavinsky/moteur-publication). L'affichage appartient au moteur |
| `theme.css` | Style propre au site, ajouté à celui du moteur |
| `www/` | Produit par le build, non versionné |
