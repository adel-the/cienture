# Guide de Développement Shopify - Boutique Ceinture

## ✅ Configuration Complète

Votre environnement Shopify est maintenant configuré avec succès:

- **Store**: ceinture-test.myshopify.com
- **Theme ID**: 187416019208
- **Dossier local**: `D:\Boutique cienture\Ceinture\shopify-theme\`

## 🚀 Commandes de Développement

### Démarrer le serveur de développement (Mode Interactif)

**IMPORTANT**: Le serveur dev doit être lancé dans un terminal interactif (CMD ou PowerShell):

```bash
cd "D:\Boutique cienture\Ceinture\shopify-theme"
shopify theme dev --store=ceinture-test.myshopify.com
```

Si demandé, entrez le mot de passe de votre boutique (disponible dans Admin > Online Store > Preferences)

### Serveur de développement lancé

Une fois lancé, vous aurez accès à:
- **Local**: http://127.0.0.1:9292
- **Hot Reload**: Modifications en temps réel
- **Synchronisation**: Automatique avec votre thème

## 📁 Structure des Fichiers

```
shopify-theme/
├── assets/           # CSS, JS, images
├── config/           # Configuration du thème
├── layout/           # Templates de base
├── locales/          # Traductions
├── sections/         # Sections réutilisables
├── snippets/         # Code réutilisable
├── templates/        # Templates de pages
└── templates/customers/  # Templates client
```

## 🔧 Workflow de Développement

### 1. Modifier en local
Éditez les fichiers dans `/shopify-theme/`

### 2. Prévisualiser
Les changements apparaissent automatiquement sur http://127.0.0.1:9292

### 3. Publier les modifications
```bash
# Push vers le thème existant
shopify theme push --store=ceinture-test.myshopify.com

# Créer un nouveau thème
shopify theme push --unpublished --store=ceinture-test.myshopify.com
```

### 4. Vérifier la qualité
```bash
shopify theme check
```

## 🛠️ Commandes Utiles

```bash
# Lister tous les thèmes
shopify theme list --store=ceinture-test.myshopify.com

# Publier un thème
shopify theme publish --store=ceinture-test.myshopify.com

# Créer une sauvegarde
shopify theme pull --store=ceinture-test.myshopify.com

# Ouvrir l'éditeur de thème
shopify theme open --store=ceinture-test.myshopify.com
```

## 🔗 Liens Utiles

- **Preview**: https://ceinture-test.myshopify.com/?preview_theme_id=187416019208
- **Theme Editor**: https://ceinture-test.myshopify.com/admin/themes/187416019208/editor
- **Admin**: https://ceinture-test.myshopify.com/admin

## ⚠️ Notes Importantes

1. **Password Store**: Si votre boutique est protégée par mot de passe, vous devrez l'entrer lors du `theme dev`
2. **Synchronisation Git**: Commitez régulièrement vos changements
3. **Theme Limit**: Shopify limite à 20 thèmes par boutique

## 💡 Tips

- Utilisez `Ctrl+C` pour arrêter le serveur dev
- Les fichiers `.json` dans `/config` contiennent les paramètres du thème
- Modifiez `settings_schema.json` pour ajouter des options de personnalisation
- Le hot-reload fonctionne mieux avec Chrome ou Firefox

---

Votre environnement est prêt! Lancez `shopify theme dev` dans un terminal pour commencer le développement.