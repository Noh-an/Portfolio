# Portfolio — Nohan Gagnor

Portfolio personnel développé dans le cadre de mon **BTS SIO option SLAM** (Services Informatiques aux Organisations — Solutions Logicielles et Applications Métiers) au lycée polyvalent Le Castel à Dijon.

Ce site présente mon profil, mes compétences techniques, mes réalisations scolaires et professionnelles, mon CV ainsi qu'un formulaire de contact fonctionnel.

---

## Aperçu du contenu

- **Accueil (`index.php`)** : Présentation, rubrique *À propos*, objectif professionnel, grille de compétences et réalisations détaillées dans des volets latéraux avec carrousels d'images :
  - **COOPENOIX** : Extranet de suivi des commandes clients (connexion, catalogue, panier, suivi en temps réel).
  - **EASY2DRIVE** : Application de gestion pour auto-école avec gestion des rôles (Directeur, Formateur, Élève).
  - **Stage CNAM 2026** : Aide au développement d'une interface de création de machines virtuelles avec Django (Python) et contrôles JavaScript.
- **CV (`cv.php`)** : Parcours complet (expériences professionnelles, stages, formations, compétences, langues et centres d'intérêt) avec lien de téléchargement au format PDF.
- **Contact (`contact.php`)** : Formulaire de contact sécurisé avec envoi d'e-mail via SMTP et liens vers mes réseaux (GitHub, LinkedIn).
- **Mentions légales (`mentions-legales.php`)** : Informations légales, propriété intellectuelle et politique RGPD.

---

## Technologies et architecture

- **Back-end** : PHP (`declare(strict_types=1)` pour le traitement du formulaire), [PHPMailer](PHPMailer/) (SMTP STARTTLS)
- **Front-end** : HTML5, CSS3 personnalisé (`css/style.css` avec variables CSS), [Bootstrap 5.3.3](https://getbootstrap.com/) (CDN)
- **Typographies** : Google Fonts — `Caveat` (titres et notes) et `Patrick Hand` (corps de texte)
- **Identité visuelle** : Thème « carnet d'écolier » (fond quadrillé Seyès avec marge rouge) et cartes façon post-it / polaroïd
- **Serveur web** : Apache (`.htaccess` pour redirection HTTPS et protection des fichiers sensibles)

### Structure du projet

```text
Portfolio/
├── index.php                     # Page d'accueil et projets
├── cv.php                        # CV interactif et lien PDF
├── contact.php                   # Page et formulaire de contact
├── mentions-legales.php          # Mentions légales et RGPD
├── head.php                      # Balises <head>, CDN Bootstrap & Google Fonts
├── header.php                    # En-tête et menu de navigation responsive
├── footer.php                    # Pied de page et scripts Bootstrap
├── fonctionnalites/
│   └── send_message.php          # Validation et envoi SMTP du formulaire
├── css/
│   └── style.css                 # Feuille de style principale
├── img/                          # Photos, captures des projets et CV PDF
├── PHPMailer/                    # Bibliothèque d'envoi d'e-mails
├── .htaccess                     # Redirection HTTPS et protection de config.php
├── .gitignore                    # Exclusion de config.php et Audit.md
└── config.php                    # Configuration SMTP locale (non versionnée)
```

---

## Sécurité mise en place

- **Protection des identifiants** : `config.php` est ignoré par Git (`.gitignore`) et bloqué en accès HTTP via `.htaccess` (`Require all denied`).
- **Formulaire de contact (`contact.php` & `fonctionnalites/send_message.php`)** :
  - Jeton **CSRF** en session vérifié par `hash_equals`.
  - Champ **honeypot** caché (`site_web`) contre les bots.
  - **Rate limiting** en session (1 message maximum toutes les 60 secondes).
  - Validation côté serveur des champs, neutralisation des sauts de ligne (`\r`, `\n`) contre les injections d'en-têtes CRLF et échappement HTML (`htmlspecialchars`).
  - Notice d'information **RGPD** affichée avant l'envoi.
