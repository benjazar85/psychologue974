# 🧠 Site Vitrine - Psychologue à domicile (La Réunion)

Site vitrine professionnel pour une psychologue proposant des consultations à domicile à La Réunion.

## 📁 Structure du projet

```
psychologue-site/
├── index.html          # Page principale
├── mentions-legales.html   # Mentions légales (obligatoire)
└── README.md           # Ce fichier
```

## 🚀 Déploiement sur GitHub Pages

### Étape 1 : Créer le repository

1. Connectez-vous à [GitHub](https://github.com)
2. Cliquez sur **"New repository"** (bouton vert)
3. Nommez-le (ex: `psychologue-domicile` ou `monsite`)
4. Cochez **"Public"**
5. Cliquez sur **"Create repository"**

### Étape 2 : Uploader les fichiers

**Option A - Via l'interface web (plus simple)**
1. Dans votre nouveau repository, cliquez sur **"Add file"** → **"Upload files"**
2. Glissez-déposez tous les fichiers du dossier
3. Cliquez sur **"Commit changes"**

**Option B - Via Git (terminal)**
```bash
git init
git add .
git commit -m "Premier déploiement du site"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/VOTRE_REPO.git
git push -u origin main
```

### Étape 3 : Activer GitHub Pages

1. Allez dans **Settings** (onglet en haut)
2. Dans le menu de gauche, cliquez sur **"Pages"**
3. Sous "Source", sélectionnez **"Deploy from a branch"**
4. Choisissez la branche **"main"** et le dossier **"/ (root)"**
5. Cliquez sur **"Save"**

✅ Votre site sera accessible à : `https://VOTRE_USERNAME.github.io/VOTRE_REPO/`

## ✏️ Personnalisations à faire

### Informations à remplacer dans `index.html`

| Placeholder | Remplacer par |
|-------------|---------------|
| `[Nom Prénom]` | Le nom de la psychologue |
| `[Numéro ADELI]` | Son numéro ADELI |
| `0692 XX XX XX` | Son numéro de téléphone |
| `contact@exemple.re` | Son adresse email |
| `[XX]€` | Ses tarifs |
| `10+` années d'expérience | Nombre réel d'années |
| Photos placeholder | Ses vraies photos |

### Informations à remplacer dans `mentions-legales.html`

- Nom complet
- Numéro SIRET
- Numéro ADELI
- Adresse professionnelle
- Coordonnées de contact

## 📅 Intégration de l'agenda (prise de RDV)

### Option 1 : Cal.com (gratuit, recommandé)

1. Créez un compte sur [cal.com](https://cal.com)
2. Configurez vos disponibilités
3. Copiez votre lien de réservation
4. Remplacez le lien `#rdv` par votre lien Cal.com

### Option 2 : Calendly

1. Créez un compte sur [calendly.com](https://calendly.com)
2. Récupérez votre lien ou code d'intégration
3. Intégrez-le dans le site

### Option 3 : Doctolib (si inscrite)

Ajoutez simplement un bouton qui redirige vers sa page Doctolib.

## 📧 Configuration du formulaire de contact

Le formulaire utilise [Formspree](https://formspree.io) (gratuit jusqu'à 50 soumissions/mois).

1. Créez un compte sur [formspree.io](https://formspree.io)
2. Créez un nouveau formulaire
3. Copiez l'ID du formulaire
4. Remplacez `[VOTRE_ID]` dans `action="https://formspree.io/f/[VOTRE_ID]"`

## 🖼️ Ajout des photos

### Format recommandé :
- **Photo hero** : 600x500px (portrait ou carré)
- **Photo about** : 500x450px

### Pour ajouter une vraie image :

Remplacez le bloc :
```html
<div class="hero-image">
    <p class="hero-image-placeholder">...</p>
</div>
```

Par :
```html
<img src="photo-nom.jpg" alt="[Nom], psychologue" class="hero-image">
```

## 🎨 Personnalisation des couleurs

Les couleurs sont définies au début du fichier CSS dans `:root`. 
Vous pouvez les modifier selon les préférences :

```css
:root {
    --color-cream: #F9F6F1;      /* Fond principal */
    --color-sage: #A8B5A0;        /* Couleur principale (boutons) */
    --color-sage-dark: #7A8B72;   /* Couleur au survol */
    --color-terracotta: #C4A484;  /* Accent secondaire */
    --color-earth: #5C5347;       /* Texte principal */
}
```

## 📱 Responsive

Le site est entièrement responsive et s'adapte à :
- 📱 Mobile (< 768px)
- 📱 Tablette (768px - 968px)  
- 💻 Desktop (> 968px)

## ⚖️ Conformité légale

✅ Mentions légales incluses
✅ Numéro ADELI affiché (obligatoire pour les psychologues)
✅ RGPD mentionné
✅ Secret professionnel rappelé

---

**Besoin d'aide ?** N'hésitez pas à poser vos questions !
