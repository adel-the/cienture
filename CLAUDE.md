# Claude Development Rules

## Frontend Testing Rule

### Règle obligatoire pour le développement frontend

**IMPORTANT:** Chaque fois que des modifications sont apportées au:
- Frontend (HTML, CSS, JavaScript, React, Vue, etc.)
- Backend qui impacte le frontend (API endpoints, données rendues, templates)

### Processus de validation obligatoire:

1. **Après chaque modification frontend:**
   - Lancer le serveur de développement
   - Utiliser Browser MCP pour capturer le rendu
   - Vérifier visuellement que le rendu est correct

2. **Si des problèmes sont détectés:**
   - Identifier le problème spécifique
   - Corriger le code
   - Retester avec Browser MCP
   - Itérer jusqu'à ce que le rendu soit parfait

3. **Points de vérification:**
   - Layout responsive
   - Alignement des éléments
   - Styles CSS appliqués correctement
   - Interactions JavaScript fonctionnelles
   - Affichage correct des données du backend
   - Pas d'erreurs dans la console

### Commandes Browser MCP à utiliser:
- Navigation vers l'URL locale
- Capture d'écran pour validation visuelle
- Vérification des logs console
- Test des interactions utilisateur

### Workflow type:
```
1. Modification du code
2. npm run dev / python manage.py runserver
3. Browser MCP: navigate to http://localhost:xxxx
4. Browser MCP: screenshot
5. Analyse du rendu
6. Si KO → corriger et retour à l'étape 1
7. Si OK → commit des changements
```

Cette règle est OBLIGATOIRE et ne doit jamais être ignorée pour garantir la qualité du frontend.

## Core Development Principles

### Code Quality Rules

1. **Less code is better than more code**
   - Privilégier la simplicité et la concision
   - Éviter la sur-ingénierie
   - Supprimer le code redondant

2. **No fallback mechanisms**
   - Ne pas masquer les vraies erreurs avec des fallbacks
   - Les erreurs doivent être visibles pour être corrigées
   - Préférer fail-fast plutôt que fail-silent

3. **Rewrite existing components over adding new ones**
   - Améliorer l'existant plutôt que dupliquer
   - Maintenir une base de code cohérente
   - Éviter la prolifération de composants similaires

4. **Flag obsolete files**
   - Identifier et supprimer les fichiers obsolètes
   - Maintenir une base de code légère
   - Documenter ce qui doit être supprimé

5. **Avoid race conditions at all costs**
   - Toujours gérer l'asynchrone correctement
   - Utiliser async/await proprement
   - Vérifier l'ordre d'exécution des opérations

### Output Rules

6. **Always output the full component**
   - Ne jamais dire "le reste reste inchangé"
   - Toujours montrer le code complet
   - Sauf instruction contraire explicite

7. **Never say "X remains unchanged"**
   - Toujours montrer le code actuel
   - Être explicite sur tous les changements
   - Fournir le contexte complet

8. **Be explicit on code placement**
   - Indiquer précisément où va chaque snippet
   - Exemple: "Ajouter après la ligne 42"
   - Exemple: "Placer entre le header et le main"

### Thinking Process

9. **Take time to ultrathink in extended mode**
   - Réfléchir profondément avant de coder
   - "Thinking is cheaper than fixing bugs"
   - Analyser tous les cas de figure
   - Anticiper les effets de bord

Ces règles sont OBLIGATOIRES et garantissent un code de qualité, maintenable et sans bugs cachés.

## Git & GitHub Rules

### Authentication automatique

10. **Ne jamais demander d'authentification GitHub**
    - Le repository est déjà configuré: https://github.com/adel-the/cienture
    - Utiliser directement `git push` sans demander de confirmation
    - Assumer que l'authentification est déjà en place
    - Si une erreur d'authentification survient, essayer de la résoudre automatiquement

### Git workflow automatique

11. **Commits et push automatiques**
    - Faire des commits réguliers sans demander
    - Push automatiquement après chaque série de modifications importantes
    - Utiliser des messages de commit descriptifs
    - Ne pas attendre d'instruction pour synchroniser avec GitHub

Ces règles garantissent un workflow fluide sans interruptions inutiles.