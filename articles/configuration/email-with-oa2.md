<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Envoyer des e-mails avec OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Depuis la version 6.2, Joomla prend en charge l’authentification OAuth 2.0 pour les connexions SMTP.

Au lieu de stocker le mot de passe du compte SMTP, Joomla autorise l’accès par l’intermédiaire du fournisseur de messagerie. Le fournisseur renvoie un **jeton d’actualisation** de longue durée, que Joomla peut ensuite utiliser pour demander des **jetons d’accès** de courte durée pour l’authentification SMTP.

Le flux de base est le suivant :

    Joomla
      ↓
    Page d’autorisation du fournisseur OAuth
      ↓
    L’utilisateur se connecte et accorde l’accès
      ↓
    Le fournisseur redirige vers Joomla
      ↓
    Joomla reçoit un code d’autorisation
      ↓
    Joomla échange le code contre des jetons
      ↓
    Le jeton d’actualisation est stocké
      ↓
    Les jetons d’accès sont créés lorsque l’authentification SMTP est requise

Le mot de passe SMTP n’est donc pas utilisé pour l’authentification OAuth 2.0.

## Avant de commencer

La configuration se compose de plusieurs étapes.

1.  Créez ou enregistrez une application OAuth auprès de votre fournisseur de messagerie.
2.  Configurez l’URI de redirection autorisée de l’application.
3.  Configurez les autorisations SMTP ou les étendues OAuth requises.
4.  Créez un ID client et un secret client.
5.  Si le fournisseur l’exige, publiez, déployez ou activez l’application OAuth.
6.  Attendez que les modifications côté fournisseur soient propagées. Selon le fournisseur et la configuration du locataire, cela peut prendre jusqu’à environ une heure.
7.  Saisissez les paramètres OAuth dans Joomla.
8.  Enregistrez la configuration de Joomla.
9.  Démarrez l’autorisation OAuth depuis Joomla.
10.  Connectez-vous au compte SMTP et accordez l’autorisation demandée.
11.  Vérifiez que Joomla a reçu et stocké un jeton d’actualisation.
12.  Envoyez un e-mail de test.

Ne supposez pas qu’une application OAuth nouvellement créée ou modifiée est immédiatement utilisable. Les modifications de configuration côté fournisseur peuvent prendre un certain temps avant de devenir effectives.

## Paramètres OAuth 2.0 de Joomla

Ouvrez :

    Système
    → Configuration globale
    → Serveur
    → E-mail

Sélectionnez :

    Serveur de messagerie : SMTP
    Authentification SMTP : OAuth 2.0

Joomla affiche ensuite les champs de configuration OAuth 2.0.

### Adresse e-mail de l’expéditeur

L’**adresse e-mail de l’expéditeur** configurée doit correspondre à la boîte aux lettres utilisée comme nom d’utilisateur SMTP.

Exemple :

    Adresse e-mail de l’expéditeur :
    user@example.com
    
    Nom d’utilisateur SMTP :
    user@example.com

Pour une configuration SMTP OAuth 2.0 standard, les deux valeurs doivent désigner la même boîte aux lettres.

L’utilisation d’une autre adresse d’expéditeur peut nécessiter des autorisations supplémentaires côté fournisseur, telles que **Envoyer en tant que**, des alias ou des autorisations de boîte aux lettres déléguées, et peut sinon amener le fournisseur à refuser le message.

### Nom d’utilisateur SMTP

Le nom d’utilisateur SMTP identifie la boîte aux lettres que Joomla utilise pour l’authentification SMTP.

Il s’agit généralement de l’adresse e-mail complète :

    user@example.com

Le compte autorisé pendant le flux OAuth doit normalement être le même compte.

### ID client OAuth2

L’ID client identifie l’application OAuth enregistrée auprès du fournisseur de messagerie.

Il est généré par le fournisseur lors de la création de l’application OAuth ou du client OAuth.

Exemple :

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

L’ID client n’est pas un secret.

### Secret client OAuth2

Le secret client authentifie l’application OAuth de Joomla auprès du fournisseur.

Il est créé par le fournisseur en même temps que l’application OAuth ou après sa création.

Exemple :

    Secret client OAuth2 :
    ••••••••••••••••

Le secret client doit rester privé.

Il ne doit pas être :

*   publié
*   intégré à un dépôt public
*   inclus dans la documentation
*   partagé entre des installations Joomla sans lien, sauf si l’utilisation de la même application OAuth est intentionnelle

### Étendue OAuth2

L’étendue indique au fournisseur les autorisations demandées par Joomla.

Les étendues dépendent du fournisseur.

Pour l’authentification SMTP, l’étendue accorde généralement l’autorisation d’accéder à la boîte aux lettres de l’utilisateur ou d’envoyer des e-mails via celle-ci.

Une ou plusieurs étendues peuvent être demandées.

Si plusieurs étendues sont requises, elles sont normalement séparées par des espaces :

    scope1 scope2 scope3

La valeur exacte de l’étendue dépend du fournisseur de messagerie.

### URL d’autorisation OAuth2

L’URL d’autorisation est le point de terminaison du fournisseur où l’utilisateur se connecte et accorde l’accès à Joomla.

Joomla redirige l’administrateur vers cette URL lorsque l’autorisation OAuth est démarrée.

Le fournisseur :

1.  authentifie l’utilisateur
2.  affiche les autorisations demandées
3.  demande le consentement si nécessaire
4.  redirige le navigateur vers Joomla

L’URL exacte dépend du fournisseur.

### URL de jeton OAuth2

L’URL de jeton est le point de terminaison du fournisseur que Joomla utilise pour échanger les identifiants OAuth.

Elle est utilisée pour deux opérations importantes.

Tout d’abord, après l’autorisation :

    code d’autorisation
        ↓
    point de terminaison de jeton
        ↓
    jeton d’accès + jeton d’actualisation

Plus tard :

    jeton d’actualisation
        ↓
    point de terminaison de jeton
        ↓
    nouveau jeton d’accès

L’administrateur n’interagit normalement jamais directement avec ce point de terminaison.

## URI de redirection OAuth

Les fournisseurs OAuth exigent que l’URL de rappel de Joomla soit enregistrée avec l’application OAuth.

Pour Joomla, l’URL de rappel est :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Remplacez :

    https://www.example.com

par l’URL réelle du site Joomla.

L’URI de redirection configurée auprès du fournisseur doit correspondre à l’URI que Joomla envoie lors de l’autorisation.

Vérifiez notamment :

*   le protocole
*   le nom d’hôte
*   le chemin
*   la chaîne de requête
*   le chemin d’administration de Joomla

Par exemple :

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

et :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

sont des URI de redirection différentes.

## Résumé de Microsoft 365

Pour une configuration Microsoft 365 classique avec un seul locataire, utilisez :

    Hôte SMTP :
    smtp.office365.com
    
    Port SMTP :
    587
    
    Sécurité SMTP :
    STARTTLS
    
    Authentification SMTP :
    OAuth 2.0
    
    Adresse e-mail d’expédition :
    user@example.com
    
    Nom d’utilisateur SMTP :
    user@example.com
    
    ID client OAuth2 :
    <ID d’application (client)>
    
    Secret client OAuth2 :
    <Valeur du secret client>
    
    Étendue OAuth2 :
    https://outlook.office.com/SMTP.Send offline_access
    
    URL d’autorisation OAuth2 :
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    URL du jeton OAuth2 :
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Enregistrez cette URI de redirection dans Microsoft Entra :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Assurez-vous également que **Authenticated SMTP** est activé pour la boîte aux lettres.

Après avoir modifié l’application, les autorisations ou les paramètres Exchange, prévoyez jusqu’à environ une heure pour la propagation des modifications.

### Vue d’ensemble de Microsoft 365

La configuration Microsoft comprend les étapes suivantes :

1.  Enregistrer une application dans Microsoft Entra.
2.  Configurer l’URI de redirection de Joomla.
3.  Configurer les autorisations SMTP déléguées.
4.  Créer un secret client.
5.  Vérifier que SMTP AUTH est activé pour la boîte aux lettres.
6.  Attendre, si nécessaire, la propagation des modifications de configuration.
7.  Saisir les paramètres de l’application dans Joomla.
8.  Autoriser la boîte aux lettres via Joomla.

Les modifications apportées aux enregistrements d’applications, aux autorisations, au consentement ou aux paramètres Exchange peuvent ne pas prendre effet immédiatement. Dans certains environnements, la propagation peut prendre jusqu’à environ une heure.

### 1. Enregistrer l’application

Ouvrez le centre d’administration Microsoft Entra.

Accédez à :

    Identité
    → Applications
    → Inscriptions d’applications
    → Nouvelle inscription

Saisissez un nom tel que :

    Joomla SMTP OAuth

Pour une installation Joomla utilisée avec une seule organisation Microsoft 365, une inscription à locataire unique est normalement appropriée :

    Comptes dans cet annuaire d’organisation uniquement

Après l’inscription, notez :

    ID d’application (client)
    ID de répertoire (locataire)

Ces deux valeurs sont disponibles sur la page Vue d’ensemble de l’application.

### 2. Configurer l’URI de redirection

Ouvrez :

    Inscriptions d’applications
    → Joomla SMTP OAuth
    → Authentification

Ajoutez une plateforme :

    Web

Enregistrez l’URL de rappel Joomla :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Utilisez l’URL réelle du site Joomla.

### 3. Configurer les autorisations SMTP

Joomla nécessite un accès SMTP délégué.

L’autorisation SMTP est :

    https://outlook.office.com/SMTP.Send

Joomla nécessite également un jeton d’actualisation afin que l’authentification SMTP continue de fonctionner sans que l’administrateur ait à se reconnecter.

L’étendue Joomla doit donc inclure :

    offline_access

L’étendue finale est :

    https://outlook.office.com/SMTP.Send offline_access

Selon les stratégies Microsoft Entra de l’organisation, le consentement de l’administrateur peut être requis.

### 4. Créer le secret client

Accédez à :

    Inscriptions d’applications
    → Joomla SMTP OAuth
    → Certificats et secrets
    → Secrets client
    → Nouveau secret client

Créez un secret.

Microsoft affiche des valeurs telles que :

    ID du secret
    Valeur

Joomla nécessite la :

    Valeur

N’entrez pas l’ID du secret.

Enregistrez immédiatement le secret, car Microsoft peut n’afficher la valeur qu’une seule fois.

### 5. Activer SMTP AUTH

L’autorisation OAuth seule ne suffit pas si SMTP AUTH est désactivé pour la boîte aux lettres.

Dans le centre d’administration Microsoft 365, vérifiez l’utilisateur concerné.

Accédez approximativement à :

    Utilisateurs
    → Utilisateurs actifs
    → Utilisateur
    → Courrier
    → Gérer les applications de messagerie

Vérifiez que :

    Authenticated SMTP

est activé.

Les stratégies Exchange Online à l’échelle de l’organisation ou les paramètres de sécurité Microsoft peuvent également désactiver SMTP AUTH.

Si le flux OAuth réussit, mais que SMTP échoue toujours, ce paramètre doit être l’un des premiers éléments à vérifier.

La propagation des modifications apportées aux paramètres Exchange ou de la boîte aux lettres peut prendre un certain temps.

### 6. Configurer Joomla

Utilisez :

    SMTP Host:
    smtp.office365.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com

L’**adresse e-mail de l’expéditeur** et le **nom d’utilisateur SMTP** doivent normalement être identiques.

L’utilisation d’une adresse d’expéditeur différente peut nécessiter des autorisations Microsoft 365 supplémentaires, telles que **Envoyer en tant que**.

#### ID client OAuth2 Microsoft 365

Utilisez l’:

    Application (client) ID

de l’application Entra.

#### Secret client OAuth2 Microsoft 365

Utilisez la **valeur** du secret client.

#### Portée OAuth2 Microsoft 365

https://outlook.office.com/SMTP.Send offline_access

#### URL d’autorisation OAuth2 Microsoft 365

Pour une application à locataire unique :

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Remplacez `TENANT_ID` par l’ID du répertoire (locataire).

#### URL de jeton OAuth2 Microsoft 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Utilisez le même ID de locataire.

### 7. Autoriser le compte

Enregistrez la configuration de Joomla.

Démarrez l’autorisation OAuth.

Joomla redirige le navigateur vers Microsoft.

Connectez-vous avec le compte configuré comme :

    SMTP Username

Approuvez les autorisations demandées.

Microsoft redirige le navigateur vers Joomla.

Joomla échange ensuite le code d’autorisation contre des jetons OAuth et stocke le jeton d’actualisation.

Par la suite, Joomla peut obtenir de nouveaux jetons d’accès sans nécessiter de connexion interactive.

## Résumé de Google Gmail et Google Workspace

Pour Gmail ou Google Workspace, utilisez :

    SMTP Host:
    smtp.gmail.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com
    
    OAuth2 Client ID:
    <Google OAuth Client ID>
    
    OAuth2 Client Secret:
    <Google OAuth Client Secret>
    
    OAuth2 Scope:
    https://mail.google.com/
    
    OAuth2 Authorize URL:
    https://accounts.google.com/o/oauth2/v2/auth
    
    OAuth2 Token URL:
    https://oauth2.googleapis.com/token

Enregistrez cet URI de redirection pour le client OAuth Google :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Le client OAuth doit utiliser le type d’application :

    Web application

Selon l’audience, l’état de publication, la configuration des utilisateurs de test et les portées demandées, l’application OAuth peut devoir être publiée ou rendue disponible d’une autre manière pour l’utilisateur SMTP.

Après avoir modifié la configuration de l’application OAuth, prévoyez jusqu’à environ une heure pour la propagation des modifications.

### Présentation de Google

La configuration de Google comprend les étapes suivantes :

1.  Créer ou sélectionner un projet Google Cloud.
2.  Configurer Google Auth Platform / le consentement OAuth.
3.  Configurer la portée Gmail requise.
4.  Créer un client OAuth Web.
5.  Configurer l’URI de redirection Joomla.
6.  Publier l’application OAuth ou la rendre disponible pour les utilisateurs concernés.
7.  Attendre, si nécessaire, la propagation des modifications de configuration.
8.  Saisir les informations du client OAuth dans Joomla.
9.  Autoriser le compte Gmail ou Google Workspace.

Les modifications apportées à la configuration OAuth Google, à la configuration du consentement, aux portées, à la configuration des utilisateurs de test ou à la publication de l’application peuvent ne pas prendre effet immédiatement. Dans certains cas, prévoyez jusqu’à environ une heure avant de considérer une configuration comme défaillante.

### 1. Créer ou sélectionner un projet Google Cloud

Ouvrez Google Cloud Console.

Créez un projet ou sélectionnez un projet existant destiné à l’installation de Joomla.

La configuration OAuth et les identifiants appartiennent à ce projet.

### 2. Configurer Google Auth Platform

Ouvrez :

    Google Auth Platform

Configurez les éléments suivants de l’application :

    Branding
    Audience
    Data Access

Configurez au minimum :

*   le nom de l’application
*   l’adresse e-mail d’assistance
*   le contact du développeur
*   l’audience visée

Pour une organisation Google Workspace, une application destinée uniquement aux utilisateurs internes à l’organisation peut normalement utiliser une audience interne.

Pour les applications externes, configurez l’état de publication et les utilisateurs de test appropriés.

### 3. Configurer la portée Gmail

Pour l’accès OAuth SMTP à Gmail, utilisez :

    https://mail.google.com/

Cela accorde l’accès OAuth requis pour l’authentification SMTP Gmail.

Google considère cette portée comme sensible ou restreinte ; des exigences supplémentaires de vérification Google peuvent donc s’appliquer aux applications publiques.

Pour un usage organisationnel privé, notamment avec Google Workspace, les exigences peuvent différer.

### 4. Créer le client OAuth

Ouvrez :

    Google Auth Platform
    → Clients

Créez un client OAuth.

Choisissez :

    Web application

Joomla est une application web côté serveur et nécessite un client OAuth Web.

### 5. Configurer l’URI de redirection

Sous le client OAuth, ajoutez l’URI de redirection autorisée :

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Utilisez l’URL Joomla exacte.

L’URL complète du callback doit être enregistrée.

L’enregistrement de la seule URL :

    https://www.example.com

n’est pas suffisant.

### 6. Publier ou activer l’application

Selon l’audience configurée et le type de compte Google, l’application peut devoir être publiée ou des utilisateurs peuvent devoir être explicitement ajoutés comme utilisateurs test.

Avant de diagnostiquer Joomla, vérifiez que le compte utilisé pour SMTP est effectivement autorisé à autoriser l’application OAuth.

Après avoir modifié :

*   l’audience
*   les utilisateurs test
*   les champs d’application demandés
*   l’état de publication
*   la configuration du client OAuth

attendez un certain temps afin que les modifications soient propagées.

Dans certains cas, cela peut prendre jusqu’à environ une heure.

### 7. Copier les identifiants OAuth

Google fournit :

    ID client
    Secret client

Un ID client Google ressemble normalement à ceci :

    123456789012-example.apps.googleusercontent.com

Copiez les deux valeurs dans Joomla.

Conservez le secret client privé.

### 8. Configurer Joomla

Utilisez :

    Hôte SMTP :
    smtp.gmail.com
    
    Port SMTP :
    587
    
    Sécurité SMTP :
    STARTTLS
    
    Authentification SMTP :
    OAuth 2.0
    
    Adresse e-mail d’expédition :
    user@example.com
    
    Nom d’utilisateur SMTP :
    user@example.com

L’**Adresse e-mail d’expédition** et le **Nom d’utilisateur SMTP** doivent normalement être identiques.

L’utilisation d’une adresse d’expéditeur différente peut nécessiter une configuration supplémentaire d’alias ou de délégation dans Google Workspace ou Gmail.

#### ID client Google OAuth2

Utilisez l’ID client OAuth créé dans Google Cloud.

#### Secret client Google OAuth2

Utilisez le secret créé pour le client OAuth Google.

#### Champ d’application Google OAuth2

https://mail.google.com/

#### URL d’autorisation Google OAuth2

https://accounts.google.com/o/oauth2/v2/auth

#### URL de jeton Google OAuth2

https://oauth2.googleapis.com/token

### 9. Autoriser le compte

Enregistrez la configuration Joomla.

Lancez l’autorisation OAuth.

Joomla redirige l’administrateur vers Google.

Connectez-vous avec le compte Gmail ou Google Workspace configuré comme :

    Nom d’utilisateur SMTP

Approuvez l’autorisation Gmail demandée.

Google redirige l’utilisateur vers Joomla.

Joomla échange le code d’autorisation contre des jetons OAuth et stocke le jeton d’actualisation.

Le jeton d’actualisation est ensuite utilisé pour demander de nouveaux jetons d’accès de courte durée chaque fois que l’authentification SMTP est requise.

## Vérification finale

Une fois la configuration terminée, vérifiez les points suivants :

*   L’authentification SMTP est définie sur `OAuth 2.0`.
*   L’adresse e-mail d’expédition correspond au nom d’utilisateur SMTP.
*   Le nom d’utilisateur SMTP correspond à la boîte aux lettres autorisée.
*   L’ID client est correct.
*   Le secret client est correct.
*   Le champ d’application correspond au fournisseur.
*   L’URL d’autorisation est correcte.
*   L’URL de jeton est correcte.
*   L’URL de callback Joomla est enregistrée exactement auprès du fournisseur.
*   L’application OAuth est activée ou publiée pour l’utilisateur concerné.
*   Les modifications côté fournisseur ont eu suffisamment de temps pour être propagées.
*   Joomla a terminé l’autorisation OAuth avec succès.
*   Joomla a reçu un jeton d’actualisation.
*   Un e-mail de test Joomla peut être envoyé avec succès.

*Traduit par openai.com*