# Portfolio - Florian Marianne

Portfolio personnel présentant mon profil, ma stack, ma formation et mes projets.

**En ligne :** [florianm974.github.io/portfolio](https://florianm974.github.io/portfolio/)

## Présentation

Single page dark-theme, tons noir/rouge. Pas de framework, pas de build.

## Stack

- **HTML / CSS / JS** : vanilla, tout inline dans `index.html`
- **manifest.json** : PWA light (icônes, thème)
- **404.html** : page 404 GitHub Pages
- Hébergé sur **GitHub Pages**

## Structure

```
portfolio/
  index.html                 # Portfolio complet (HTML, CSS, JS inlinés)
  404.html                   # Page 404 personnalisée
  CV.tex                     # Source LaTeX du CV
  assets/
    cv.pdf                   # CV compilé, généré par GitHub Actions
    README.md                # Visuels optionnels (hero.jpg)
  .github/workflows/cv.yml   # Compilation automatique du CV
  manifest.json              # Manifest PWA
  og.png                     # Image Open Graph (partage réseaux)
  LICENSE
```

## CV

Le CV est rédigé dans `CV.tex`. À chaque modification poussée sur `main`, la GitHub Action le compile et met à jour `assets/cv.pdf`. Le bouton « Télécharger mon CV » du portfolio pointe directement sur ce PDF.

Pour modifier le CV : éditer `CV.tex`, puis commit et push sur `main`. Le PDF en ligne est mis à jour automatiquement.

## Fonctionnalités

- Dark theme responsive
- Animations au scroll
- Navigation avec scroll spy et menu mobile
- Section projets avec liens site + GitHub
- CV téléchargeable directement depuis la page
- Accessibilité (ARIA, prefers-reduced-motion)

## Licence

MIT, voir [LICENSE](LICENSE)
