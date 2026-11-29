<!--
  ∅ Portfolio — école 42
  Site statique amber HUD. Anonyme.
-->

<div align="center">

  <img src="assets/readme-banner.svg" alt="∅ Portfolio — école 42" width="100%" />

  <br/><br/>

  <img src="avatar.png" width="96" height="96" alt="∅" />

  <br/><br/>

  <p>
    <strong>Portfolio technique anonyme</strong><br/>
    Cursus 42 (tronc commun) · side projects · systèmes, réseaux, cyber
  </p>

  <p>
    <a href="https://github.com/42randomuser"><img src="https://img.shields.io/badge/GitHub-42randomuser-f5b942?style=flat-square&labelColor=050505" alt="GitHub" /></a>
    &nbsp;
    <img src="https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-b9b3a6?style=flat-square&labelColor=050505" alt="Stack" />
    &nbsp;
    <img src="https://img.shields.io/badge/theme-amber%20HUD-c8881a?style=flat-square&labelColor=050505" alt="Theme" />
  </p>

  <img src="assets/readme-divider.svg" alt="" width="640" />

</div>

## Aperçu

Site multipage, sombre, animations HUD (fond vivant, réticule, skill tree, curseur custom).

| Page | Contenu |
|:-----|:--------|
| **Accueil** | Hero ∅ + cible |
| **Profil** | Compétences / skill tree |
| **Parcours** | Étapes du cursus 42 |
| **Projets** | Cursus 42 · side projects |
| **Contact** | Lien GitHub |

<img src="assets/readme-divider.svg" alt="" width="520" />

## Lancer en local

<div align="center">
  <img src="assets/readme-typing.svg" alt="Serveur local" width="720" />
</div>

```bash
# depuis la racine du dépôt
python -m http.server 3000 --bind 127.0.0.1
```

Ouvre [http://127.0.0.1:3000](http://127.0.0.1:3000).

> Astuce : n’importe quel serveur statique convient (`npx serve`, etc.).

<img src="assets/readme-divider.svg" alt="" width="520" />

## Structure

```text
Portfolio/
├── index.html          # Accueil
├── styles.css          # Thème amber HUD + animations
├── main.js             # Interactions, curseur, reveals
├── avatar.png
├── signal/             # Profil
├── pipeline/           # Parcours
├── travail/            # Projets (+ fiches)
├── contact/
└── assets/             # Visuels README / SVGs
```

<img src="assets/readme-divider.svg" alt="" width="520" />

## Stack

- HTML sémantique · CSS moderne · JS vanilla  
- Typo : Syne + IBM Plex  
- Accessible : `prefers-reduced-motion`, skip-link, focus visibles  

<div align="center">

  <img src="assets/readme-divider.svg" alt="" width="420" />

  <p><sub>∅ — le signal, pas le nom.</sub></p>

</div>
