# GameZone : boutique de jeux vidéo

Démonstration front-end d’une boutique de jeux vidéo. Le catalogue, le panier et les formulaires fonctionnent dans une page HTML, sans serveur applicatif.

## Fonctionnalités

- Filtrer le catalogue par catégorie et ouvrir la fiche d’un jeu.
- Ajouter des jeux au panier, modifier les quantités et recalculer le total.
- Simuler un achat immédiat ou la validation du panier.
- Ajouter des jeux au catalogue de démonstration. Le catalogue est conservé dans le `localStorage` du navigateur.

Le formulaire de connexion est fictif : il ne protège pas la zone d’administration. Les achats ne déclenchent ni paiement ni enregistrement distant.

## Démarrage

Ouvrir [`index.html`](index.html) dans un navigateur. Pour utiliser une origine HTTP locale stable, lancer depuis la racine :

```bash
python -m http.server 8000
```

Ouvrir ensuite [localhost:8000](http://localhost:8000/). Python 3 est nécessaire uniquement pour cette variante. Bootstrap 5.3 et Bootstrap Icons sont chargés depuis un CDN.

## Structure et documentation

- [`app.js`](app.js) : modèles `Game`, `Store`, `Cart` et interactions `UI`.
- [`style.css`](style.css) : styles propres à GameZone.
- [Maquette](docs/maquettev10.png), [cas d’utilisation](docs/uml/01-Usecase/usecase.puml) et [diagramme de classes](docs/uml/02-Class/class.puml).
