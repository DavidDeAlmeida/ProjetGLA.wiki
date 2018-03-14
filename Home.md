Scénario 1: Un utilisateur ou un visiteur demande un accès à la page recherche. il a alors à sa disposition plusieurs filtres afin de restreindre ses recherches. Les filstres seront différents selon le type de ressource recherché. Une requète SQL est alors envoyé à la base de données qui renverra une liste de ressources répondant à l'ensemble des filtres choisis. Le site web affichera alors toutes les ressources.

Scénario 2: Pour accéder à son compte l'utilisateur devra entrer son identifiant et son mot de passe. Le mot de passe est alors scripté afin de pouvoir le comparer avec celui de la base de données. Si l'authentification réussis, alors une session d'utilisateur est créée.

Scénario 3: Pour accéder à son compte l'utilisateur devra entrer son identifiant et son mot de passe. Le mot de passe est alors scripté afin de pouvoir le comparer avec celui de la base de données. Si l'authentification échoue, alors un message d'erreur sera alors envoyé à l'utilisateur.

Scénario 4: Pour réserver un ouvrage, l'adhérent devra d'abord rechercher la ressource comme indiqué dans le premier scénario. Il aura alors la possibilité de réserver l'ouvrage s'il n'est pas défaillant, s'il a moins de 5 réservations ou encore si l'ouvrage est disponible(Nombre d'exemplaire > nombre de d'exemplaire toujours réservé).

Scénario 4.5: L'adhérent est considéré comme défaillant donc il ne peut pas réserver.

Scénario 5: L'adhérent a au moins 5 ouvrage qu'il n'a pas encore rendu.

Scénario 6 : La ressource sélectionnée n'est plus disponible

Scénario 7 : Un adhérent pourra accéder 

