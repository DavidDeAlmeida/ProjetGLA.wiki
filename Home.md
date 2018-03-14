Scénario 1: Un utilisateur ou un visiteur demande un accès à la page recherche. il a alors à sa disposition plusieurs filtres afin de restreindre ses recherches. Les filstres seront différents selon le type de ressource recherché. Une requète SQL est alors envoyé à la base de données qui renverra une liste de ressources répondant à l'ensemble des filtres choisis. Le site web affichera alors toutes les ressources.

Scénario 2: Pour accéder à son compte l'utilisateur devra entrer son identifiant et son mot de passe. Le mot de passe est alors scripté afin de pouvoir le comparer avec celui de la base de données. Si l'authentification réussis, alors une session d'utilisateur est créée.

Scénario 3: Pour accéder à son compte l'utilisateur devra entrer son identifiant et son mot de passe. Le mot de passe est alors scripté afin de pouvoir le comparer avec celui de la base de données. Si l'authentification échoue, alors un message d'erreur sera alors envoyé à l'utilisateur.

Scénario 4:
