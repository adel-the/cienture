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