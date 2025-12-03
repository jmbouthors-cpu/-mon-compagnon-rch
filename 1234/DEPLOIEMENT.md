# 🚀 GUIDE DE DÉPLOIEMENT - Mon Compagnon RCH

## 📦 Fichiers de votre package

Vous avez téléchargé :
- ✅ `index.html` - Application complète
- ✅ `manifest.json` - Configuration PWA
- ✅ `README.md` - Documentation
- ✅ `DEPLOIEMENT.md` - Ce guide

---

## 🎯 OPTION RECOMMANDÉE : Netlify (2 minutes)

### ⚡ Méthode rapide (Drag & Drop)

1. **Allez sur** : https://app.netlify.com/drop
2. **Connectez-vous** ou créez un compte (gratuit)
3. **Glissez-déposez** les fichiers `index.html` et `manifest.json` dans la zone
4. **C'est fait !** 🎉

Vous obtenez une URL comme : `https://superbe-nom-123456.netlify.app`

### 🎨 Personnaliser le nom du site

1. Cliquez sur **Site settings**
2. **Change site name**
3. Choisissez votre nom : `mon-compagnon-rch`
4. Nouvelle URL : `https://mon-compagnon-rch.netlify.app`

### 🔄 Mettre à jour l'application

Quand vous voulez mettre à jour :
1. **Deploys** > **Drag and drop**
2. Glissez les nouveaux fichiers
3. Le site se met à jour automatiquement

---

## 🐙 OPTION 2 : GitHub Pages (Gratuit à vie)

### Étape 1 : Créer un repository

1. Allez sur **GitHub.com** et connectez-vous
2. Cliquez sur **New Repository** (bouton vert)
3. Nom du repo : `mon-compagnon-rch`
4. Cochez **Public**
5. Cliquez **Create repository**

### Étape 2 : Uploader les fichiers

**Méthode A - Interface Web (facile)** :
1. Cliquez sur **uploading an existing file**
2. Glissez `index.html` et `manifest.json`
3. Écrivez un message : "Initial commit"
4. Cliquez **Commit changes**

**Méthode B - Git (si vous connaissez)** :
```bash
git clone https://github.com/VOTRE-NOM/mon-compagnon-rch.git
cd mon-compagnon-rch
# Copiez vos fichiers ici
git add .
git commit -m "Initial commit"
git push
```

### Étape 3 : Activer GitHub Pages

1. Allez dans **Settings** (onglet en haut)
2. Dans le menu de gauche : **Pages**
3. Source : Sélectionnez **main** branch
4. Cliquez **Save**
5. Attendez 1-2 minutes

Votre site sera disponible à :
**`https://VOTRE-NOM.github.io/mon-compagnon-rch`**

### 🔄 Mettre à jour

1. Dans votre repo, cliquez sur le fichier à modifier
2. Cliquez l'icône ✏️ (Edit)
3. Modifiez et **Commit changes**
4. Le site se met à jour automatiquement (peut prendre 1-2 min)

---

## ⚡ OPTION 3 : Vercel (Ultra rapide)

### Méthode 1 : Import Git Repository

1. Allez sur **vercel.com** et créez un compte
2. Cliquez **New Project**
3. **Import Git Repository**
4. Connectez votre GitHub
5. Sélectionnez le repo `mon-compagnon-rch`
6. Cliquez **Deploy**

Vous obtenez : `https://mon-compagnon-rch.vercel.app`

### Méthode 2 : Vercel CLI

```bash
npm i -g vercel
vercel login
cd dossier-avec-fichiers
vercel
```

---

## 📱 INSTALLATION COMME APPLICATION MOBILE

Une fois déployé, vous et vos proches pouvez installer l'app :

### 📱 iPhone / iPad (Safari)

1. Ouvrez votre site dans Safari
2. Appuyez sur le bouton **Partager** (🔼)
3. Faites défiler et sélectionnez **Sur l'écran d'accueil**
4. Nommez l'app : "Mon Compagnon RCH"
5. Appuyez **Ajouter**

✅ L'icône apparaît sur votre écran d'accueil comme une vraie app !

### 🤖 Android (Chrome)

1. Ouvrez votre site dans Chrome
2. Appuyez sur le menu **⋮** (3 points)
3. Sélectionnez **Installer l'application** ou **Ajouter à l'écran d'accueil**
4. Confirmez

✅ L'app est installée et fonctionne hors ligne !

---

## 🌐 DOMAINE PERSONNALISÉ (Optionnel)

### Avec Netlify

1. Achetez un domaine (ex: namecheap.com, 10€/an)
2. Dans Netlify : **Domain settings** > **Add custom domain**
3. Entrez votre domaine : `mon-compagnon-rch.com`
4. Suivez les instructions DNS

### Avec GitHub Pages

1. Créez un fichier `CNAME` dans votre repo
2. Contenu : `mon-compagnon-rch.com`
3. Configurez les DNS chez votre registrar

---

## 🔒 SÉCURITÉ & CONFIDENTIALITÉ

### Où sont stockées les données ?

- ✅ **Localement** sur l'appareil de chaque utilisateur
- ✅ **Aucun serveur** ne reçoit les données personnelles
- ✅ **Aucune connexion** internet requise après installation
- ✅ **Vous êtes propriétaire** de vos données

### Backup des données

1. Ouvrez l'app
2. Cliquez **Export** (bouton dans l'accueil)
3. Un fichier JSON est téléchargé
4. **Conservez-le précieusement** (Drive, iCloud, etc.)

### Restaurer des données

1. Cliquez **Paramètres** (⚙️)
2. Cliquez **Import**
3. Sélectionnez votre fichier JSON de backup

---

## 🛠️ PERSONNALISATION

### Changer les couleurs

Ouvrez `index.html` et cherchez (vers la ligne 1000) :

```javascript
const theme = {
    accent: '#8a5bdb',  // Changez cette couleur
    // ...
};
```

Couleurs populaires :
- Bleu : `#3b82f6`
- Vert : `#10b981`
- Rose : `#ec4899`
- Orange : `#f59e0b`

### Changer l'objectif d'hydratation

```javascript
const objectifHydratation = 2000;  // Changez en ml
```

### Modifier le nom de l'app

Dans `manifest.json` :
```json
{
  "name": "Mon Nouveau Nom",
  "short_name": "Nouveau"
}
```

---

## ❓ DÉPANNAGE

### L'application ne charge pas

**Solution** :
1. Videz le cache du navigateur (Ctrl+Shift+Delete)
2. Rechargez la page (Ctrl+R ou Cmd+R)
3. Vérifiez que JavaScript est activé

### Les données ont disparu

**Causes possibles** :
1. Navigation privée (utiliser mode normal)
2. Cache vidé (restaurer depuis backup)
3. Navigateur différent (données par navigateur)

**Solution** :
- Exportez vos données régulièrement !
- Sauvegardez le fichier JSON dans le cloud

### L'app ne s'installe pas sur mobile

**iPhone** : Utilisez Safari (pas Chrome)
**Android** : Utilisez Chrome (pas Safari)

### Les graphiques ne s'affichent pas

Rechargez la page - la bibliothèque Recharts met parfois 1-2 secondes à charger.

---

## 📊 COMPARAISON DES HÉBERGEURS

| Critère | Netlify | GitHub Pages | Vercel |
|---------|---------|--------------|--------|
| **Facilité** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Vitesse** | 30 sec | 2 min | 1 min |
| **Domaine perso** | ✅ Gratuit | ✅ Gratuit | ✅ Gratuit |
| **Mises à jour** | Drag & drop | Git push | Git push |
| **SSL/HTTPS** | ✅ Auto | ✅ Auto | ✅ Auto |
| **Analytics** | Payant | ❌ | ✅ Gratuit |
| **Build time** | Aucun | Aucun | Aucun |
| **Bande passante** | 100GB/mois | Illimité | 100GB/mois |

**Recommandation** :
- 🥇 **Netlify** si vous voulez la simplicité absolue
- 🥈 **GitHub Pages** si vous voulez gratuit à vie + versioning
- 🥉 **Vercel** si vous voulez des analytics gratuits

---

## 🎯 CHECKLIST DE DÉPLOIEMENT

- [ ] Télécharger tous les fichiers
- [ ] Créer un compte sur l'hébergeur choisi
- [ ] Uploader les fichiers
- [ ] Vérifier que le site fonctionne
- [ ] Personnaliser le nom de domaine (optionnel)
- [ ] Installer l'app sur mobile
- [ ] Faire un export de test des données
- [ ] Partager l'URL avec vos proches

---

## 💡 CONSEILS PRO

### Pour une utilisation quotidienne

1. **Installez l'app** sur votre téléphone (vraie icône)
2. **Exportez vos données** chaque semaine
3. **Sauvegardez** les exports dans Google Drive/iCloud
4. **Activez les notifications** du navigateur (à venir)

### Pour partager avec votre médecin

1. Générez un rapport PDF (fonction à venir)
2. Ou exportez vos données JSON
3. Envoyez par email avant consultation

### Pour les mises à jour futures

Quand de nouvelles fonctionnalités sont ajoutées :
1. Téléchargez le nouveau `index.html`
2. **Exportez vos données** avant la mise à jour
3. Uploadez le nouveau fichier
4. Importez vos anciennes données

---

## 🆘 BESOIN D'AIDE ?

### Problème technique
- Vérifiez le README.md
- Consultez ce guide
- Videz le cache et réessayez

### Nouvelle fonctionnalité
L'application est open-source. Vous pouvez modifier `index.html` pour ajouter vos propres fonctionnalités.

### Questions fréquentes

**Q: L'app fonctionne-t-elle hors ligne ?**
R: Oui ! Une fois chargée, elle fonctionne sans Internet.

**Q: Mes données sont-elles sécurisées ?**
R: Oui, elles ne quittent jamais votre appareil.

**Q: Puis-je utiliser sur plusieurs appareils ?**
R: Oui, via Export/Import des données.

**Q: C'est vraiment gratuit ?**
R: Oui à vie pour tous les hébergeurs mentionnés.

---

## 🎉 VOUS ÊTES PRÊT !

Votre application médicale est maintenant accessible en ligne, installable sur mobile, et totalement gratuite !

**Prochaines étapes** :
1. Commencez à enregistrer vos données
2. Exportez régulièrement
3. Partagez avec votre équipe médicale
4. Prenez le contrôle de votre santé ! 💜

---

**Bon courage dans la gestion de votre RCH !** 🌟
