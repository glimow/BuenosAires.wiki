# Documentation des routes pour l'API
## routes REST (CRUD) 
### fichier routes/api.js

    GET /api/v1/subscriptions
renvoie la liste des souscriptions avec toutes les infos au format JSON

    POST /api/v1/subscriptions
Créé une nouvelle souscription à partir des données JSON de la requête. Seul email, firstName et Name sont nécessaire, la souscription sera ajoutée comme non validée et un mail de confirmation sera envoyé automatiquement.

    DELETE /api/v1/subscriptions/:id
Supprime une souscription par son id (:id est une variable).

## routes générales 
### fichier routes/index.js

    GET /subscriptions/csv
Renvoie le fichier CSV des souscriptions validées actuelles (Nom, Prénom, Email)

    GET /subscriptions/validation/:id
Valide la souscription possédant l'id en URL. C'est le lien envoyé dans le mail automatique pour activer l'abonnement.