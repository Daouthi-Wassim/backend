# 📘 Guide de Test avec Swagger

## 🎯 Accéder à Swagger

1. **Démarrer l'application** (si ce n'est pas déjà fait)
2. Ouvrir votre navigateur
3. Aller sur : **http://localhost:8082/swagger-ui.html**

Vous verrez l'interface Swagger avec tous vos endpoints organisés par contrôleur.

---

## 📋 Test 1 : Lister les Clients

### Étapes :

1. Cliquer sur **`client-controller`** pour l'ouvrir
2. Cliquer sur **`GET /api/clients`** (en vert)
3. Cliquer sur le bouton **"Try it out"** (à droite)
4. Cliquer sur **"Execute"** (bouton bleu)

### Résultat attendu :

```json
[
  {
    "id": 1,
    "type": "COMPANY",
    "name": "Tech Solutions SARL",
    "taxId": "9876543B",
    "address": "456 Rue de la République",
    "city": "Sfax",
    "postalCode": "3000",
    "country": "Tunisie",
    "phone": "+216 74 123 456",
    "email": "contact@techsolutions.tn",
    "active": true
  },
  {
    "id": 2,
    "type": "INDIVIDUAL",
    "name": "Ahmed Ben Ali",
    "address": "789 Avenue de la Liberté",
    "city": "Sousse",
    "postalCode": "4000",
    "country": "Tunisie",
    "phone": "+216 73 123 456",
    "email": "ahmed.benali@email.com",
    "active": true
  }
]
```

✅ **Code de réponse** : `200 OK`

---

## 📋 Test 2 : Lister les Produits

### Étapes :

1. Cliquer sur **`product-controller`**
2. Cliquer sur **`GET /api/products`**
3. **"Try it out"** → **"Execute"**

### Résultat attendu :

Vous verrez 4 produits/services :
- Développement Web (500.00 TND/jour)
- Consultation IT (300.00 TND/heure)
- Hébergement Web (1200.00 TND/an)
- Licence Logiciel (2500.00 TND/unité)

---

## 📋 Test 3 : Créer une Facture

### Étapes :

1. Cliquer sur **`invoice-controller`**
2. Cliquer sur **`POST /api/invoices`** (en vert)
3. Cliquer sur **"Try it out"**
4. **Remplacer** le JSON dans le champ "Request body" par :

```json
{
  "issueDate": "2026-01-28",
  "dueDate": "2026-02-28",
  "companyId": 1,
  "clientId": 1,
  "items": [
    {
      "productId": 1,
      "description": "Développement Web - Site E-commerce",
      "quantity": 10,
      "unitPrice": 500.00,
      "vatRate": 19.00,
      "discountPercentage": 0
    },
    {
      "productId": 2,
      "description": "Consultation IT - Analyse des besoins",
      "quantity": 5,
      "unitPrice": 300.00,
      "vatRate": 19.00,
      "discountPercentage": 0
    }
  ],
  "discountPercentage": 0,
  "paymentTerms": "Paiement à 30 jours",
  "notes": "Merci pour votre confiance"
}
```

5. Cliquer sur **"Execute"**

### Résultat attendu :

```json
{
  "id": 1,
  "invoiceNumber": "FAC-2026-00001",
  "issueDate": "2026-01-28",
  "dueDate": "2026-02-28",
  "companyId": 1,
  "companyName": "RedBoost SARL",
  "clientId": 1,
  "clientName": "Tech Solutions SARL",
  "items": [...],
  "subtotal": 6500.00,
  "discountPercentage": 0.00,
  "discountAmount": 0.00,
  "totalVat": 1235.00,
  "totalAmount": 7735.00,
  "status": "DRAFT",
  "paymentTerms": "Paiement à 30 jours",
  "notes": "Merci pour votre confiance"
}
```

✅ **Code de réponse** : `201 Created`

### Calculs automatiques :
- **Ligne 1** : 10 × 500 = 5000.00 TND HT
- **Ligne 2** : 5 × 300 = 1500.00 TND HT
- **Total HT** : 6500.00 TND
- **TVA (19%)** : 1235.00 TND
- **Total TTC** : 7735.00 TND

---

## 📋 Test 4 : Voir les Détails d'une Facture

### Étapes :

1. Dans **`invoice-controller`**
2. Cliquer sur **`GET /api/invoices/{id}`**
3. **"Try it out"**
4. Dans le champ **`id`**, entrer : `1`
5. **"Execute"**

### Résultat :

Vous verrez tous les détails de la facture FAC-2026-00001

---

## 📋 Test 5 : Marquer une Facture comme Envoyée

### Étapes :

1. Dans **`invoice-controller`**
2. Cliquer sur **`POST /api/invoices/{id}/send`**
3. **"Try it out"**
4. Dans le champ **`id`**, entrer : `1`
5. **"Execute"**

### Résultat :

Le statut de la facture passe de `DRAFT` à `SENT` ✅

---

## 📋 Test 6 : Créer un Devis

### Étapes :

1. Cliquer sur **`quote-controller`**
2. Cliquer sur **`POST /api/quotes`**
3. **"Try it out"**
4. Utiliser ce JSON :

```json
{
  "issueDate": "2026-01-28",
  "validUntil": "2026-02-28",
  "companyId": 1,
  "clientId": 2,
  "items": [
    {
      "productId": 3,
      "description": "Hébergement Web - 1 an",
      "quantity": 1,
      "unitPrice": 1200.00,
      "vatRate": 19.00,
      "discountPercentage": 10
    }
  ],
  "discountPercentage": 0,
  "terms": "Devis valable 30 jours",
  "notes": "Inclut support technique"
}
```

5. **"Execute"**

### Résultat attendu :

```json
{
  "id": 1,
  "quoteNumber": "DEV-2026-00001",
  "issueDate": "2026-01-28",
  "validUntil": "2026-02-28",
  "companyId": 1,
  "companyName": "RedBoost SARL",
  "clientId": 2,
  "clientName": "Ahmed Ben Ali",
  "subtotal": 1080.00,
  "totalVat": 205.20,
  "totalAmount": 1285.20,
  "status": "DRAFT",
  "isExpired": false
}
```

### Calculs :
- Prix unitaire : 1200.00 TND
- Remise (10%) : -120.00 TND
- **Total HT** : 1080.00 TND
- **TVA (19%)** : 205.20 TND
- **Total TTC** : 1285.20 TND

---

## 📋 Test 7 : Rechercher un Client

### Étapes :

1. Dans **`client-controller`**
2. Cliquer sur **`GET /api/clients/search`**
3. **"Try it out"**
4. Dans le champ **`term`**, entrer : `Ahmed`
5. **"Execute"**

### Résultat :

Vous verrez uniquement le client "Ahmed Ben Ali"

---

## 📋 Test 8 : Créer un Nouveau Client

### Étapes :

1. Dans **`client-controller`**
2. Cliquer sur **`POST /api/clients`**
3. **"Try it out"**
4. Utiliser ce JSON :

```json
{
  "type": "COMPANY",
  "name": "Innovation Tech",
  "taxId": "1111111C",
  "address": "100 Avenue Mohamed V",
  "city": "Tunis",
  "postalCode": "1000",
  "country": "Tunisie",
  "phone": "+216 71 999 888",
  "email": "contact@innovationtech.tn",
  "contactPerson": "Fatma Trabelsi",
  "active": true
}
```

5. **"Execute"**

### Résultat :

✅ Client créé avec un nouvel ID (probablement 3)

---

## 📋 Test 9 : Filtrer les Factures par Statut

### Étapes :

1. Dans **`invoice-controller`**
2. Cliquer sur **`GET /api/invoices/status/{status}`**
3. **"Try it out"**
4. Dans le champ **`status`**, entrer : `SENT`
5. **"Execute"**

### Résultat :

Vous verrez toutes les factures avec le statut "SENT"

---

## 📋 Test 10 : Marquer une Facture comme Payée

### Étapes :

1. Dans **`invoice-controller`**
2. Cliquer sur **`POST /api/invoices/{id}/pay`**
3. **"Try it out"**
4. Dans le champ **`id`**, entrer : `1`
5. **"Execute"**

### Résultat :

Le statut passe de `SENT` à `PAID` ✅

---

## 🔍 Vérifier dans phpMyAdmin

Après chaque test, vous pouvez vérifier dans phpMyAdmin :

1. Ouvrir : http://localhost/phpmyadmin
2. Sélectionner la base `invoicing_db`
3. Cliquer sur une table (ex: `invoices`)
4. Voir les données insérées

### Exemples de requêtes SQL :

```sql
-- Voir toutes les factures
SELECT * FROM invoices;

-- Voir les lignes de la facture 1
SELECT * FROM invoice_items WHERE invoice_id = 1;

-- Voir les factures avec leur client
SELECT i.invoice_number, i.total_amount, c.name as client_name
FROM invoices i
JOIN clients c ON i.client_id = c.id;
```

---

## 🎯 Statuts Disponibles

### Factures (Invoice)
- `DRAFT` - Brouillon
- `SENT` - Envoyée
- `PAID` - Payée
- `OVERDUE` - En retard
- `CANCELLED` - Annulée

### Devis (Quote)
- `DRAFT` - Brouillon
- `SENT` - Envoyé
- `ACCEPTED` - Accepté
- `REJECTED` - Refusé
- `EXPIRED` - Expiré
- `CONVERTED` - Converti en facture

---

## 💡 Astuces Swagger

### 1. Codes de Réponse
- **200** : Succès (GET, PUT)
- **201** : Créé (POST)
- **204** : Supprimé (DELETE)
- **400** : Erreur de validation
- **404** : Ressource non trouvée

### 2. Copier la Réponse
Cliquez sur **"Copy"** à côté de la réponse pour copier le JSON

### 3. Télécharger la Réponse
Cliquez sur **"Download"** pour sauvegarder la réponse

### 4. Voir le Curl
Cliquez sur **"Curl"** pour voir la commande équivalente

---

## 🚀 Scénario Complet de Test

### 1. Créer un client
`POST /api/clients`

### 2. Créer un devis
`POST /api/quotes` avec le nouveau client

### 3. Marquer le devis comme envoyé
`POST /api/quotes/{id}/send`

### 4. Accepter le devis
`POST /api/quotes/{id}/accept`

### 5. Créer une facture
`POST /api/invoices` (référencer le devis)

### 6. Envoyer la facture
`POST /api/invoices/{id}/send`

### 7. Marquer comme payée
`POST /api/invoices/{id}/pay`

### 8. Vérifier dans phpMyAdmin
Voir toutes les données créées !

---

## ✅ Résumé

Swagger vous permet de :
- ✅ Tester tous les endpoints sans écrire de code
- ✅ Voir la structure des requêtes/réponses
- ✅ Valider la logique métier
- ✅ Générer des exemples pour Angular
- ✅ Déboguer facilement

**Bon test ! 🎉**
