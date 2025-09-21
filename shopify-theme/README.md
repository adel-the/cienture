# Shopify Theme Development

This directory contains the Shopify theme files for the Boutique Ceinture project.

## Project Structure

```
shopify-theme/
├── assets/          # Static files (CSS, JS, images, fonts)
├── config/          # Theme settings and configurations
├── layout/          # Base HTML structure templates
├── locales/         # Translation files for internationalization
├── sections/        # Reusable theme sections
├── snippets/        # Small, reusable code snippets
├── templates/       # Page templates
│   └── customers/   # Customer account templates
├── .gitignore       # Git ignore file for Shopify development
└── README.md        # This documentation file
```

## Directory Purposes

### `/assets`
Contains all static files including:
- CSS stylesheets (`.css`, `.scss`)
- JavaScript files (`.js`)
- Images (`.jpg`, `.png`, `.gif`, `.svg`)
- Fonts (`.woff`, `.woff2`, `.ttf`)
- Other static assets

### `/config`
Theme configuration files:
- `settings_schema.json` - Defines theme customization options
- `settings_data.json` - Stores current theme settings values

### `/layout`
Base template files that define the overall HTML structure:
- `theme.liquid` - Main layout template
- `checkout.liquid` - Checkout process layout (Shopify Plus only)
- `gift_card.liquid` - Gift card layout

### `/locales`
Translation files for multi-language support:
- `en.default.json` - Default English translations
- `fr.json` - French translations (if applicable)
- Other language files as needed

### `/sections`
Reusable theme sections that can be added to pages:
- `header.liquid` - Site header
- `footer.liquid` - Site footer
- `hero-banner.liquid` - Hero banner section
- `product-recommendations.liquid` - Product recommendation section
- Custom sections for the boutique

### `/snippets`
Small, reusable code components:
- `product-card.liquid` - Product card display
- `pagination.liquid` - Pagination controls
- `breadcrumbs.liquid` - Navigation breadcrumbs
- `social-icons.liquid` - Social media icons

### `/templates`
Page-specific templates:
- `index.liquid` - Homepage template
- `product.liquid` - Product page template
- `collection.liquid` - Collection page template
- `cart.liquid` - Shopping cart template
- `page.liquid` - Static page template
- `blog.liquid` - Blog listing template
- `article.liquid` - Blog post template
- `search.liquid` - Search results template
- `404.liquid` - Error page template

### `/templates/customers`
Customer account related templates:
- `login.liquid` - Customer login page
- `register.liquid` - Customer registration page
- `account.liquid` - Customer account dashboard
- `order.liquid` - Order details page
- `addresses.liquid` - Address management page

## Development Setup

### Prerequisites
- [Shopify CLI](https://shopify.dev/themes/tools/cli/installation)
- [Node.js](https://nodejs.org/) (for build tools)
- [Git](https://git-scm.com/)

### Getting Started

1. **Install Shopify CLI**
   ```bash
   npm install -g @shopify/cli @shopify/theme
   ```

2. **Login to Shopify**
   ```bash
   shopify auth login
   ```

3. **Connect to your store**
   ```bash
   shopify theme dev --store your-store-name.myshopify.com
   ```

4. **Development Commands**
   ```bash
   # Start development server with live reload
   shopify theme dev

   # Deploy theme to store
   shopify theme push

   # Pull theme from store
   shopify theme pull

   # Check theme for issues
   shopify theme check
   ```

### Best Practices

1. **File Organization**
   - Keep assets organized in subdirectories
   - Use descriptive naming conventions
   - Group related functionality together

2. **Liquid Templates**
   - Use semantic HTML structure
   - Implement responsive design principles
   - Follow Shopify's accessibility guidelines

3. **Performance**
   - Optimize images before uploading
   - Minimize CSS and JavaScript files
   - Use Shopify's image transformation features

4. **Version Control**
   - Commit changes frequently
   - Use descriptive commit messages
   - Create feature branches for new functionality

## Theme Development Resources

- [Shopify Theme Development Documentation](https://shopify.dev/themes)
- [Liquid Template Language](https://shopify.github.io/liquid/)
- [Shopify Ajax API](https://shopify.dev/api/ajax)
- [Theme Inspector](https://shopify.dev/themes/tools/theme-inspector)

## Support

For questions or issues with theme development, consult:
- Shopify Partner Documentation
- Shopify Community Forums
- Shopify Support (for store-specific issues)