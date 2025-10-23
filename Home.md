## À propos

Waitify est un SaaS français de gestion de files d'attente virtuelles par QR code. La solution permet aux commerçants de digitaliser leurs files d'attente et aux clients d'attendre sans contrainte physique.

### Comment ça marche ?

#### Le commerçant

Le commerçant crée son compte, ajoute les informations de son entreprise et génère le QR Code de son commerce. Ensuite, il lui suffit d'activer une file d'attente !
Lorsque les clients rejoignent la file d'attente il est maître de celle-ci, il peut la mettre en pause, changer le positionnement des clients, annuler etc.

#### Le client

Le client scanne le QR Code du commerce puis est redirigé vers un formulaire web, il entre son numéro de téléphone et son nom (optionnel) et est ajouté à la file d'attente virtuelle. Il connait son positionnement ainsi que le délais d'attente. 

## Modèles de données

### Système de queue

1. Client scanne QR code unique du business
2. Inscription avec numéro de téléphone
3. Attribution position automatique + estimation temps
4. SMS de confirmation envoyé immédiatement
5. SMS de rappel quand 2 clients restent devant
6. SMS final quand c'est le tour du client
7. Timer 5 minutes avant passage automatique au suivant

### Gestion des abandons

- Annulation manuelle : position libérée, SMS confirmation
- Timeout : passage automatique, SMS "tour manqué"
- Recalcul automatique des positions restantes
- Notification clients suivants (temps réduit)