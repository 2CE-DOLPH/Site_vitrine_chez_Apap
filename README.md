# Site Vitrine - Chez Apap

Bienvenue sur le site vitrine du restaurant "Chez Apap - Le Pap's des délices et des saveurs". Ce site moderne et réactif présente le restaurant, son menu, son histoire et permet aux clients de prendre contact facilement.

## Fonctionnalités

- **Page d'accueil** : Présentation du restaurant avec une section héro, des mises en avant et un appel à l'action.
- **Menu** : Affichage complet de la carte avec les différentes catégories de plats.
- **À propos** : Histoire du restaurant, valeurs et présentation de l'équipe.
- **Contact** : Formulaire de contact et informations de localisation avec carte interactive.
- **Design responsive** : S'adapte à tous les appareils (ordinateurs, tablettes, mobiles).
- **Animations** : Effets visuels pour une expérience utilisateur agréable.

## Technologies utilisées

- HTML5
- CSS3 (Flexbox, Grid, Variables CSS)
- JavaScript Vanilla
- Google Fonts (Roboto)
- Google Maps API (intégration de carte)

## Structure du projet

```
site-vitre/
│── index.html       # Page d'accueil
│── menu.html        # Page du menu
│── about.html       # Page À propos
│── contact.html     # Page de contact
│── css/
│   └── style.css    # Feuille de style principale
│── js/
│   └── script.js    # Scripts JavaScript
│── images/          # Dossier pour les images
└── README.md        # Documentation du projet
```

## Installation

1. Clonez le dépôt ou téléchargez les fichiers sources
2. Ouvrez le fichier `index.html` dans votre navigateur pour visualiser le site localement

## Personnalisation

### Couleurs
Les couleurs principales peuvent être modifiées dans le fichier `css/style.css` en modifiant les variables CSS dans la section `:root` :

```css
:root {
    --primary-color: #1e3a8a;   /* Bleu foncé */
    --secondary-color: #1e40af; /* Bleu plus clair */
    --accent-color: #d97706;    /* Orange doré */
    --text-color: #1f2937;      /* Couleur du texte principal */
    --light-bg: #f3f4f6;        /* Couleur de fond claire */
    --white: #ffffff;           /* Blanc */
    --black: #000000;           /* Noir */
}
```

### Images
Pour personnaliser les images du site :
1. Remplacez les images dans le dossier `images/`
2. Mettez à jour les chemins dans le code HTML si nécessaire

### Formulaire de contact
Pour que le formulaire de contact fonctionne, vous devez configurer un script côté serveur. Par défaut, le formulaire affiche un message de confirmation mais n'envoie pas réellement d'email.

## Compatibilité

Le site est compatible avec les dernières versions de :
- Google Chrome
- Mozilla Firefox
- Safari
- Microsoft Edge
- Opéra

## Licence

Ce projet est sous licence MIT.
