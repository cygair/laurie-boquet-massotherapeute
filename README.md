# Laurie Boquet — Massothérapeute à Saint-Colomban

Site web vitrine pour **Laurie Boquet**, massothérapeute à Saint-Colomban, au local (118 rue du Galet, J5K 2R4) ou à domicile.

## Aperçu

Site statique d'une seule page (HTML/CSS/JS) hébergé sur GitHub Pages.

**URL :** https://laurieboquetmasso.com

## Contenu du site

- **Accueil** — Message d'accueil et appel à l'action
- **Services** — Massage suédois (technique Denevers), thérapeutique, prénatal, enfants, lomi-lomi et drainage lymphatique
- **Tarifs** (+ frais de déplacement à domicile)
  - Thérapeutique, détente, prénatal : 100 $ / 1 h · 120 $ / 1 h 15 · 140 $ / 1 h 30 · 175 $ / 2 h
  - Lomi-lomi, drainage lymphatique : 110 $ / 1 h · 130 $ / 1 h 15 · 150 $ / 1 h 30 · 185 $ / 2 h
- **À propos** — Parcours de Laurie (reconversion depuis les laboratoires, formation à l'école À Fleur de Peau)
- **Réservation** — Widget Square Appointments intégré
- **Contact** — Formulaire (Formspree), téléphone (514) 578-7804, WhatsApp, adresse du local
- **Réseaux sociaux** — Liens Facebook et Instagram dans la barre de navigation

## Technologies

- HTML5 / CSS3 / JS vanille (sans framework)
- Polices Google Fonts : Cormorant Garamond + Jost
- Réservation en ligne : [Square Appointments](https://squareup.com/appointments)
- Formulaire de contact : [Formspree](https://formspree.io)
- Hébergement : GitHub Pages

## Structure des fichiers

```
├── index.html              # Structure HTML de la page
├── css/
│   └── style.css           # Tous les styles (variables, layout, responsive)
├── js/
│   └── main.js             # Interactions : navbar, menu, animations, formulaire
├── images/
│   ├── logo.jpg            # Logo / photo de profil (navbar + favicon)
│   ├── salle-massage.png   # Photo hero
│   └── photo-laurie.png    # Photo section À propos
├── CNAME                   # Domaine personnalisé (laurieboquetmasso.com)
├── sitemap.xml             # Plan du site pour les moteurs de recherche
├── robots.txt              # Directives pour les robots d'indexation
├── llms.txt                # Résumé du site pour les assistants IA (à tenir à jour avec les tarifs)
└── README.md
```

## Configuration Formspree

Le formulaire de contact utilise Formspree. Pour le configurer :

1. Créer un compte sur [formspree.io](https://formspree.io)
2. Créer un nouveau formulaire et copier l'ID généré
3. Dans `js/main.js`, remplacer l'ID dans l'URL fetch :
   ```
   https://formspree.io/f/VOTRE_ID_FORMSPREE
   ```

## Déploiement

Le site est automatiquement déployé via GitHub Pages à chaque push sur la branche `main`.

## Domaine personnalisé

Le domaine `laurieboquetmasso.com` est enregistré chez **Namecheap** et pointé vers GitHub Pages.

**Fichier CNAME** : contient `laurieboquetmasso.com` (requis par GitHub Pages).

**Enregistrements DNS à configurer chez Namecheap (Advanced DNS) :**

| Type  | Host | Valeur                                          |
|-------|------|-------------------------------------------------|
| A     | @    | 185.199.108.153                                 |
| A     | @    | 185.199.109.153                                 |
| A     | @    | 185.199.110.153                                 |
| A     | @    | 185.199.111.153                                 |
| CNAME | www  | laurie-boquet-massotherapeute.github.io         |

## Contact

**Laurie Boquet** · Massothérapeute au local ou à domicile
118 rue du Galet, Saint-Colomban (Québec) J5K 2R4
(514) 578-7804
Formation : École À Fleur de Peau, Montréal
