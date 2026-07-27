# 🚀 Crypto Market Automation with n8n

## 📌 Description

Ce projet automatise la collecte, le stockage et la surveillance des données du marché des cryptomonnaies à l'aide de **n8n** et de l'API publique **CoinGecko**.

Toutes les heures, le workflow :

- récupère les 20 principales cryptomonnaies par capitalisation ;
- enregistre les données dans Google Sheets ;
- détecte les cryptomonnaies dont la variation sur 24h dépasse un seuil défini ;
- envoie automatiquement un e-mail d'alerte contenant un résumé des cryptomonnaies concernées.

Ce projet illustre la mise en place d'un workflow d'automatisation sans code complexe, intégrant une API REST, Google Sheets et Gmail.

---

# ⚙️ Technologies utilisées

- n8n
- CoinGecko API
- Google Sheets
- Gmail
- HTTP Request
- HTML Email

---

# 📊 Données récupérées

Pour chaque cryptomonnaie :

- ID
- Symbole
- Nom
- Prix actuel (USD)
- Capitalisation boursière
- Volume sur 24 heures
- Variation (%) sur 24 heures

---

# 🔄 Fonctionnement du workflow

```
Schedule Trigger
        │
        ▼
HTTP Request (CoinGecko API)
        │
        ▼
Edit Fields
        │
        ▼
Google Sheets
        │
        ▼
IF (Variation > seuil)
        │
        ▼
Aggregate
        │
        ▼
HTML Email
```

---

# 📧 Exemple d'alerte envoyée

**Objet**

```
🚨 Alerte Crypto - Variation détectée
```

**Contenu**

```
Bonjour,

Les cryptomonnaies suivantes ont dépassé le seuil défini :

• Ethereum (ETH)
Prix : 1942.11 USD
Variation : +1.3 %

• TRON (TRX)
Prix : 0.3284 USD
Variation : -1.2 %

...

Date d'import :
2026-07-27 17:24:21
```

Le message est généré automatiquement en HTML afin d'améliorer sa lisibilité.

---

# 📂 Structure du workflow

- Schedule Trigger
- HTTP Request
- Edit Fields
- Google Sheets (Append Row)
- IF
- Aggregate
- Gmail

---

# 🌐 API utilisée

CoinGecko API (version gratuite)

Documentation :

https://docs.coingecko.com/

Endpoint utilisé :

```
https://api.coingecko.com/api/v3/coins/markets
```

---

# 💡 Fonctionnalités

✅ Collecte automatique des données

✅ Stockage dans Google Sheets

✅ Planification automatique

✅ Détection des variations importantes

✅ Notification par e-mail

✅ Workflow entièrement automatisé

---

# 📸 Aperçu

Le dépôt peut inclure :

- le workflow n8n (.json)
- des captures d'écran (workflows et mail)
- le fichier Google Sheets

---

# 👩🏽‍💻 Auteur

**Tèkiyath AMOUSSA** alias **TekyAms**
