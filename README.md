# Hackathon : notre fablab inclusif

Nous sommes un fablab qui conçoit des solutions physiques et logicielles pour adapter le poste ou l'environnement de travail de salariés en situation de handicap, à la demande de leur entreprise.

## Espace 3D interactif

`index.html` est une visite 3D de l'atelier (Three.js r128, aucune compilation), dans une ambiance claire et colorée : parquet, grandes fenêtres, plantes, affiches, suspensions et coin détente. Dix postes :

1. Espace accueil et diagnostic
2. Imprimante 3D Bambu Lab X1
3. Découpeuse laser
4. Graveuse laser
5. Fraiseuse numérique
6. Poste de soudure électronique
7. Station à air chaud
8. Espace exosquelette bassin-jambes
9. NVIDIA Jetson Thor
10. Station PC

### Accessibilité

- Liste des postes en vrais boutons HTML, utilisable au clavier et au lecteur d'écran
- Touches 1 à 9 et 0 (pour le poste 10), flèches gauche/droite, Échap pour la vue d'ensemble, + et − pour zoomer
- Description texte de chaque poste (situation, solution, fabrication), annoncée via `aria-live`
- Animations coupées si `prefers-reduced-motion` est activé

### Lancer en local

Ouvrir `index.html` dans un navigateur, ou :

```bash
python3 -m http.server 8000
```

puis aller sur http://localhost:8000.

### Modifier les postes

Le contenu des postes est dans le tableau `STATIONS` en haut du script de `index.html`, et le modèle 3D de chaque poste dans le tableau `BUILD`, dans le même ordre.
