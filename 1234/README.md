# 💜 Mon Compagnon RCH - Application Web

Application complète de gestion de la Rectocolite Hémorragique (RCH) avec suivi quotidien, statistiques et plus encore.

## 🌟 Fonctionnalités

### ✅ Déjà implémenté
- 📝 **Journal quotidien** : Suivi des symptômes (douleur, fatigue, selles, énergie, sommeil)
- 💧 **Hydratation** : Compteur quotidien avec objectif et graphiques
- ⚖️ **Suivi du poids** : Graphique d'évolution
- 😊 **Humeur & Stress** : Journal psychologique
- 📊 **Statistiques** : Graphiques et analyses visuelles
- 💾 **Sauvegarde automatique** : LocalStorage
- 🌙 **Mode sombre** : Confort visuel
- 📤 **Export/Import** : Backup JSON
- 📱 **PWA Ready** : Installation sur mobile

### 🔜 À venir (dans votre app existante)
- 📅 Rendez-vous médicaux
- 💊 Gestion des traitements
- ⚠️ Suivi des crises
- 🍎 Régime alimentaire
- 📄 Génération PDF

## 🚀 Déploiement - 3 Options Gratuites

### Option 1 : Netlify (⭐ **Recommandé - Le plus simple**)

1. **Créer un compte** sur [Netlify](https://www.netlify.com)
2. **Glisser-déposer** tous les fichiers (`index.html` + `manifest.json`)
3. **C'est tout !** Vous obtenez une URL type `https://mon-compagnon-rch.netlify.app`

**Avantages** :
- ✅ Déploiement en 30 secondes
- ✅ HTTPS automatique
- ✅ Domaine personnalisé gratuit
- ✅ Mises à jour faciles

**Instructions détaillées** :
```
1. Téléchargez index.html et manifest.json
2. Allez sur https://app.netlify.com/drop
3. Glissez les 2 fichiers dans la zone de drop
4. Votre site est en ligne ! 🎉
```

---

### Option 2 : Vercel

1. **Créer un compte** sur [Vercel](https://vercel.com)
2. **Importer** le dossier avec vos fichiers
3. **Déployer** en un clic

**Avantages** :
- ✅ Très rapide
- ✅ Analytics intégrés
- ✅ Domaine personnalisé

---

### Option 3 : GitHub Pages

1. **Créer un repo** GitHub
2. **Upload** `index.html` et `manifest.json`
3. **Activer** GitHub Pages dans Settings
4. **URL** : `https://votre-nom.github.io/nom-repo`

**Avantages** :
- ✅ Gratuit à vie
- ✅ Version control
- ✅ Facile à mettre à jour

**Instructions détaillées** :
```
1. Créer un nouveau repository sur GitHub
2. Uploader index.html et manifest.json
3. Aller dans Settings > Pages
4. Source : main branch
5. Save → Votre site est en ligne !
```

---

## 📱 Installation comme App Mobile

Une fois déployé, vos utilisateurs peuvent :

### Sur iPhone/iPad (Safari) :
1. Ouvrir le site
2. Appuyer sur le bouton "Partager"
3. "Ajouter à l'écran d'accueil"
4. ✅ L'app apparaît comme une vraie application !

### Sur Android (Chrome) :
1. Ouvrir le site
2. Menu (⋮) > "Installer l'application"
3. ✅ Icône ajoutée à l'écran d'accueil !

---

## 🔧 Personnalisation

### Changer les couleurs
Dans `index.html`, modifiez les variables :
```javascript
// Ligne ~50
const theme = {
    accent: '#8a5bdb',  // Couleur principale
    // ...
};
```

### Changer l'objectif d'hydratation
```javascript
// Ligne ~100
const objectifHydratation = 2000;  // en ml
```

---

## 💾 Données Utilisateur

- **Stockage** : LocalStorage du navigateur
- **Sécurité** : Données stockées localement uniquement
- **Backup** : Fonction Export/Import intégrée
- **Perte de données** : Impossible si backup régulier

---

## 🆘 Support & Questions

### L'application ne fonctionne pas
1. Vérifiez que vous utilisez un navigateur récent (Chrome, Safari, Firefox, Edge)
2. Activez JavaScript
3. Videz le cache si nécessaire

### Les données disparaissent
1. N'utilisez pas le mode navigation privée
2. Ne videz pas les données du site
3. Exportez régulièrement vos données (bouton Export)

### Ajouter des fonctionnalités
L'app actuelle est une base. Pour ajouter toutes les fonctionnalités listées au début :
1. Intégrez le code de votre application originale
2. Ou contactez-nous pour une version complète

---

## 📊 Comparaison des Hébergeurs

| Critère | Netlify | Vercel | GitHub Pages |
|---------|---------|--------|--------------|
| Facilité | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| Vitesse déploiement | 30 sec | 1 min | 2 min |
| HTTPS | ✅ Auto | ✅ Auto | ✅ Auto |
| Domaine custom | ✅ Gratuit | ✅ Gratuit | ✅ Gratuit |
| Analytics | Payant | ✅ Gratuit | ❌ |
| Mises à jour | Drag & drop | Git push | Git push |

**Recommandation** : Netlify pour débuter, puis GitHub Pages si vous voulez versioning.

---

## 🎯 Prochaines Étapes

1. ✅ Téléchargez `index.html` et `manifest.json`
2. ✅ Choisissez votre hébergeur (Netlify recommandé)
3. ✅ Déployez en 1 minute
4. ✅ Partagez l'URL avec vos proches
5. ✅ Ajoutez à votre écran d'accueil mobile

---

## 📞 Contact

Pour toute question ou amélioration, n'hésitez pas !

**Bonne gestion de votre RCH ! 💜**
