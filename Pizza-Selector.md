## 1. Objectif
Mettre en place un serveur Express.js capable de :
- Fournir une API pour récupérer la liste des pizzas (nom + image).
- Ajouter une pizza au panier via requête API.

---

## 2. Architecture Backend
- **Structure du code** :
  - `routes/index.js` — page principale.
  - `routes/api.js` — API REST.
  - `utils/pizzas.js` — données de pizzas.
---

## 3. Définition des données

Préparer une liste d’objets représentant chaque pizza.  
Chaque objet contient un identifiant numérique, un nom et le chemin vers son image.

---

## 4. Routes

 - Get//pizzas list all pizzas
 - Get/pizzas/:id chose one pizza
 - Post /pizzas add a new
 - Delete /pizzas/:id delete pizza

---

## 5. Configuration du serveur
Dans le fichier principal de l’application :
- Charger et configurer Express.
- Configurer la session pour conserver le panier utilisateur entre les requêtes.
- Monter les routes principales et API.
---

## 6. Création des routes API
Prévoir deux endpoints :
- **GET /api/pizzas** pour renvoyer la liste complète des pizzas au format JSON.
- **POST /api/cart** pour ajouter une pizza au panier en fonction de l’ID reçu dans la requête, puis renvoyer le contenu actualisé du panier.
---