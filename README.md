# Généalogie Le Cadre

L'arbre des ancêtres de Pierre-Emmanuel Le Cadre : Saint-Jean-Brévelay, Guéhenno, Guégon, le Roc-Saint-André, Bignan, Mohon, Taupont, Helléan et Saint-Malo-des-Trois-Fontaines, dans le Morbihan.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Les vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents et ce qui reste à trouver. Une vue sans contenu ne s'affiche pas dans le menu.
- `arbre-lecadre.json` : toutes les personnes, avec leur numéro Sosa (1 pour Pierre-Emmanuel, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits, les articles de journaux et les pistes.
- `recit.json` : une seule histoire suivie, en chapitres. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait a une `cle`, une `image` et une `legende`. L'image est d'abord celle de l'acte qui le prouve, dans `actes/`. Sinon, c'est une photo de `recit/`, avec son auteur et sa licence dans `credit` et `credit_url`. Un fait sans image s'affiche en texte seul.
- `actes/` : les images des documents : actes d'état civil, registres de paroisse, recensements, fiches militaires et pages d'inventaires. `journaux/` : les images des articles. `recit/` : les photos des chapitres, prises sur Wikimedia Commons.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `famille` (dit par la famille), `recoupe` (probable, pas prouvé, dessiné en pointillés).

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.
