# LERO BOY BOT V1

Bot WhatsApp public basé sur **WhatsApp Cloud API officielle de Meta**.

## Commandes disponibles

- `.menu` — affiche le menu
- `.help` — affiche l'aide
- `.ping` — vérifie que le bot répond
- `.info` — informations du bot

Le bot répond aux messages entrants et applique un petit délai anti-répétition par utilisateur. Il ne fait pas d'envoi massif, de collecte de contacts ni de contournement des messages à vue unique.

## 1. Préparer WhatsApp Cloud API

1. Crée/configure une application Meta avec le produit WhatsApp.
2. Configure un numéro WhatsApp Business Platform.
3. Récupère le **token d'accès**, le **Phone Number ID** et l'**App Secret** depuis Meta.
4. Ne partage jamais ces secrets et ne les place jamais dans GitHub.

> L'API Cloud officielle ne connecte pas un compte WhatsApp personnel avec un code de jumelage à 8 chiffres. Elle utilise les identifiants de l'application Meta.

## 2. Lancer en local

Installe Node.js 20 ou plus récent, puis :

```bash
npm install
cp .env.example .env
```

Remplis les valeurs dans `.env`, puis lance :

```bash
npm start
```

Vérifie `http://localhost:3000/health`.

Pour tester le webhook Meta en local, utilise une URL HTTPS publique de développement.

## 3. Déployer sur Render

1. Envoie ces fichiers dans ton dépôt GitHub.
2. Sur Render, crée un **New Web Service** et connecte le dépôt.
3. Render détecte `render.yaml` (ou utilise `npm install` et `npm start`).
4. Dans **Environment**, ajoute les variables :
   - `WHATSAPP_ACCESS_TOKEN`
   - `PHONE_NUMBER_ID`
   - `WEBHOOK_VERIFY_TOKEN`
   - `META_APP_SECRET`
   - `GRAPH_API_VERSION` (choisis une version Graph API encore prise en charge par Meta)
5. Déploie le service et copie son URL HTTPS.

## 4. Configurer le webhook Meta

Dans la configuration Webhooks de ton application Meta :

- Callback URL : `https://TON-SERVICE.onrender.com/webhook`
- Verify token : exactement la valeur de `WEBHOOK_VERIFY_TOKEN`
- Abonne le webhook au champ `messages`.

Meta doit pouvoir joindre l'URL HTTPS. Le chemin `/health` sert au contrôle de santé Render.

## Sécurité

- Garde `.env` hors de GitHub. Le fichier `.gitignore` l'exclut.
- Utilise un token Meta de production approprié et renouvelle-le selon les règles Meta.
- Configure `META_APP_SECRET` pour activer la vérification de signature en production.
- Le délai anti-répétition est en mémoire : il est remis à zéro au redémarrage et n'est pas partagé entre plusieurs instances.
- Respecte les règles WhatsApp Business Platform, le consentement des utilisateurs et les fenêtres de messagerie imposées par Meta.
