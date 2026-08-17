# Référence API backend — MVP gestion de stock (pour redéveloppement frontend)

Ce document couvre uniquement le périmètre **MVP** (produits, entrepôts, fournisseurs, entrées/sorties de stock, suivi de stock, utilisateurs) — pas l'intégralité du backend. Pour chaque cas d'utilisation MVP, il indique quelles API **réelles** du backend `MagasinTechnique` le frontend doit consommer, et quelles entités **réelles** du domaine sont concernées. Le backend n'est pas modifié : on sélectionne un sous-ensemble de ses contrôleurs existants.

## Cas d'utilisation MVP → module backend

| Cas d'utilisation | Contrôleur(s) backend réel(s) |
|---|---|
| Se connecter / se déconnecter | `SecurityController` |
| Gérer les produits & catégories | `ProductController`, `ProductGroupController`, `UnitMeasureController` |
| Gérer les entrepôts | `WarehouseController` |
| Gérer les fournisseurs | `VendorController` |
| Enregistrer une entrée de stock | `PositiveAdjustmentController` + `InventoryTransactionController` |
| Enregistrer une sortie de stock | `NegativeAdjustmentController` + `InventoryTransactionController` |
| Consulter l'historique des mouvements | `InventoryTransactionController` |
| Consulter le niveau de stock | `InventoryTransactionController` |
| Voir les alertes de stock bas | ⚠ aucun contrôleur — voir note en fin de document |
| Gérer les utilisateurs & rôles (Admin) | `SecurityController` |

## Conventions générales

- **Base d'URL** : `api/{Contrôleur}/{Action}`.
- **Enveloppe de réponse** : `{ "code": number, "message": string, "content": { "data": ... } }` — le payload utile est dans `content.data`. Sérialisation JSON en **camelCase** côté réponse réelle (à vérifier en live).
- **Auth** : JWT Bearer, `[Authorize]` sauf mention contraire.
- **Statuts** : envoyés en **chaîne contenant un entier** (`"2"`, pas `2`). Valeurs communes : `Draft=0, Cancelled=1, Confirmed=2, Archived=3`. Chaque module a un `Get{Module}StatusList`.
- **Listes** : `Get{Entité}List` accepte `?isDeleted=` (bool, défaut `false`).
- **Numéros** (`Number`) : générés côté serveur, ne pas les envoyer en création.

---

## 1. Authentification (`SecurityController` — `api/Security/*`)

| Cas d'utilisation | Méthode | Route | Auth | Requête | Réponse |
|---|---|---|---|---|---|
| Se connecter | POST | `Login` | anonyme | `Email, Password` | `AccessToken, RefreshToken, UserId, Email, FirstName, LastName, CompanyName, Avatar, MenuNavigation[], Roles[]` |
| Se déconnecter | POST | `Logout` | anonyme | `UserId` | `AccessToken, RefreshToken, UserId, Email, FirstName, LastName, CompanyName, UserClaims[]` |
| Rafraîchir la session | POST | `RefreshToken` | anonyme | `RefreshToken` | même forme que Login |
| Valider le token | POST | `ValidateToken` | authentifié | — | message |

**Entités** : `ApplicationUser` (Identity — Email, FirstName, LastName, CompanyName, IsBlocked), `IdentityRole`.

---

## 2. Produits & catégories

### ProductController — `api/Product/*`

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Créer un produit | POST | `CreateProduct` | `Name, Description, UnitPrice, Physical (bool, défaut true), UnitMeasureId, ProductGroupId` | `Product` (`Number` généré, préfixe `"ART"`) |
| Modifier un produit | POST | `UpdateProduct` | `Id` + mêmes champs | `Product` |
| Supprimer un produit | POST | `DeleteProduct` | `Id` | `Product` |
| Lister les produits | GET | `GetProductList?isDeleted=` | — | `Id, Number, Name, Description, UnitPrice, Physical, UnitMeasureId, UnitMeasureName, ProductGroupId, ProductGroupName, CreatedAtUtc` |

### ProductGroupController — `api/ProductGroup/*` et UnitMeasureController — `api/UnitMeasure/*`

Même patron CRUD simple (`Name, Description`) :

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Créer | POST | `Create{ProductGroup\|UnitMeasure}` | `Name, Description` | entité |
| Modifier | POST | `Update{ProductGroup\|UnitMeasure}` | `Id, Name, Description` | entité |
| Supprimer | POST | `Delete{ProductGroup\|UnitMeasure}` | `Id` | entité |
| Lister | GET | `Get{ProductGroup\|UnitMeasure}List?isDeleted=` | — | `Id, Name, Description, CreatedAtUtc` |

**Entités** : `Product { Name, Number, Description, UnitPrice: double?, Physical: bool?, UnitMeasureId→UnitMeasure, ProductGroupId→ProductGroup }`, `ProductGroup { Name, Description }`, `UnitMeasure { Name, Description }`.

---

## 3. Entrepôts (`WarehouseController` — `api/Warehouse/*`)

| Cas d'utilisation | Méthode | Route | Auth | Requête | Réponse |
|---|---|---|---|---|---|
| Créer un entrepôt | POST | `CreateWarehouse` | authentifié | `Name, Description` (serveur force `SystemWarehouse=false`) | `Warehouse` |
| Modifier un entrepôt | POST | `UpdateWarehouse` | authentifié | `Id, Name, Description` (rejeté si `SystemWarehouse=true`) | `Warehouse` |
| Supprimer un entrepôt | POST | `DeleteWarehouse` | authentifié | `Id` (rejeté si `SystemWarehouse=true`) | `Warehouse` |
| Lister les entrepôts | GET | `GetWarehouseList?isDeleted=` | **anonyme (bug backend)** | — | `Id, Name, Description, SystemWarehouse, CreatedAtUtc` |

**Entité** : `Warehouse { Name, Description, SystemWarehouse: bool? }`.

---

## 4. Fournisseurs (`VendorController` — `api/Vendor/*`)

Pour le MVP, on n'exploite que les champs d'identité du fournisseur (pas besoin de `VendorGroup`/`VendorCategory`/`VendorContact` — ces FK peuvent rester `null`).

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Créer un fournisseur | POST | `CreateVendor` | `Name, Description, PhoneNumber, EmailAddress, Street, City, Country` (les autres champs — réseaux sociaux, `VendorGroupId`, `VendorCategoryId` — restent optionnels) | `Vendor` (`Number` généré) |
| Modifier un fournisseur | POST | `UpdateVendor` | `Id` + mêmes champs | `Vendor` |
| Supprimer un fournisseur | POST | `DeleteVendor` | `Id` | `Vendor` |
| Lister les fournisseurs | GET | `GetVendorList?isDeleted=` | — | `Id, Name, Number, Description, PhoneNumber, EmailAddress, Street, City, VendorGroupId, VendorGroupName, VendorCategoryId, VendorCategoryName, CreatedAtUtc` |

**Entité** : `Vendor { Name, Number, Description, Street, City, PhoneNumber, EmailAddress, VendorGroupId→VendorGroup (optionnel), VendorCategoryId→VendorCategory (optionnel) }`.

---

## 5. Entrée de stock (`PositiveAdjustmentController` + `InventoryTransactionController`)

Choix MVP : on n'utilise pas le circuit complet `PurchaseOrder → GoodsReceive` (qui impose Vendor + Tax + workflow de commande). On modélise une entrée de stock comme un **ajustement positif** — le module le plus léger du backend pour "faire entrer du stock" sans document commercial. C'est un choix, pas une contrainte : le circuit `PurchaseOrder`/`GoodsReceive` existe déjà côté backend si une V2 veut tracer l'entrée par fournisseur/commande.

### Étape 1 — créer l'en-tête (`api/PositiveAdjustment/*`)

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Créer une entrée de stock | POST | `CreatePositiveAdjustment` | `AdjustmentDate, Status, Description` | `PositiveAdjustment` (`Number` généré) |
| Modifier | POST | `UpdatePositiveAdjustment` | `Id, AdjustmentDate, Status, Description` | `PositiveAdjustment` |
| Supprimer | POST | `DeletePositiveAdjustment` | `Id` | `PositiveAdjustment` |
| Lister | GET | `GetPositiveAdjustmentList?isDeleted=` | — | `Id, Number, AdjustmentDate, Status, StatusName, Description, CreatedAtUtc` |
| Lister les statuts | GET | `GetPositiveAdjustmentStatusList` | — | `[{Id, Name}]` |
| Consulter le détail | GET | `GetPositiveAdjustmentSingle?id=` | query `id` | `PositiveAdjustment` + `TransactionList: InventoryTransaction[]` |

### Étape 2 — poster le mouvement produit par produit (`api/InventoryTransaction/*`)

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Ajouter une ligne de mouvement | POST | `PositiveAdjustmentCreateInvenTrans` | `ModuleId (=Id du PositiveAdjustment), WarehouseId, ProductId, Movement (quantité)` | `InventoryTransaction` |
| Modifier une ligne | POST | `PositiveAdjustmentUpdateInvenTrans` | `Id, WarehouseId, ProductId, Movement` | `InventoryTransaction` |
| Supprimer une ligne | POST | `PositiveAdjustmentDeleteInvenTrans` | `Id` | `InventoryTransaction` |
| Lister les lignes d'une entrée | GET | `PositiveAdjustmentGetInvenTransList?moduleId=` | query `moduleId` | `InventoryTransaction[]` |

**Entités** : `PositiveAdjustment { Number, AdjustmentDate, Status, Description }`, `InventoryTransaction { ModuleId, ModuleName, WarehouseId→Warehouse, ProductId→Product, Movement, TransType, Stock }`.

⚠ Il faut d'abord `Status = Confirmed` (`"2"`) sur l'en-tête pour que le mouvement compte dans le stock consultable (`GetInventoryStockList` filtre sur `Status == Confirmed`) — à vérifier dans le workflow UI (créer en Draft, ajouter les lignes, puis confirmer).

---

## 6. Sortie de stock (`NegativeAdjustmentController` + `InventoryTransactionController`)

Symétrique de l'entrée. Circuit complet équivalent côté backend si besoin en V2 : `SalesOrder → DeliveryOrder`.

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Créer une sortie de stock | POST | `api/NegativeAdjustment/CreateNegativeAdjustment` | `AdjustmentDate, Status, Description` | `NegativeAdjustment` |
| Modifier / Supprimer / Lister / Statuts / Détail | idem CRUD standard | `api/NegativeAdjustment/{Update\|Delete\|GetList\|GetStatusList\|GetSingle}...` | | |
| Ajouter une ligne de mouvement | POST | `api/InventoryTransaction/NegativeAdjustmentCreateInvenTrans` | `ModuleId, WarehouseId, ProductId, Movement` | `InventoryTransaction` |
| Modifier / Supprimer / Lister les lignes | idem | `api/InventoryTransaction/NegativeAdjustment{Update\|Delete\|GetList}...` | | |

**Entité** : `NegativeAdjustment { Number, AdjustmentDate, Status, Description }`.

---

## 7. Historique des mouvements & niveau de stock (`InventoryTransactionController`)

| Cas d'utilisation | Méthode | Route | Réponse |
|---|---|---|---|
| Consulter l'historique des mouvements confirmés | GET | `api/InventoryTransaction/GetInventoryTransactionList` | `Id, ModuleId, ModuleName, ModuleCode, ModuleNumber, MovementDate, StatusName, Number, WarehouseName, ProductName, Movement, TransTypeName, Stock, CreatedAtUtc` (filtré : produit physique, entrepôt non-système, statut Confirmé) |
| Consulter le stock actuel par produit/entrepôt | GET | `api/InventoryTransaction/GetInventoryStockList` | `WarehouseId, WarehouseName, ProductId, ProductName, ProductNumber, Stock (somme), CreatedAtUtc` |

C'est ce deuxième endpoint qui alimente l'écran "niveau de stock" du MVP.

---

## 8. Alertes de stock bas — ⚠ non couvert par le backend actuel

Aucun champ `MinStockLevel`/seuil n'existe sur l'entité `Product` réelle, et aucun endpoint ne calcule une alerte. Deux options pour le frontend :
1. **Sans toucher au backend** : coder le seuil côté frontend (config statique ou stockage local) et comparer au résultat de `GetInventoryStockList` à l'affichage.
2. **Évolution backend nécessaire** : ajouter un champ `MinStockLevel` sur `Product` (migration EF + DTO + endpoint) si l'alerte doit être calculée/persistée côté serveur.

À trancher avant de coder cet écran — je peux faire l'évolution backend si vous préférez l'option 2.

---

## 9. Gestion des utilisateurs & rôles — Admin (`SecurityController` — `api/Security/*`)

| Cas d'utilisation | Méthode | Route | Requête | Réponse |
|---|---|---|---|---|
| Lister les utilisateurs | GET | `GetUserList` | — | `Id, FirstName, LastName, Email, EmailConfirmed, IsBlocked, IsDeleted, CreatedAt` |
| Créer un utilisateur | POST | `CreateUser` | `Email, Password, ConfirmPassword, FirstName, LastName, EmailConfirmed, IsBlocked, IsDeleted` | idem liste |
| Modifier un utilisateur | POST | `UpdateUser` | `UserId, FirstName, LastName, EmailConfirmed, IsBlocked, IsDeleted` | idem |
| Supprimer un utilisateur | POST | `DeleteUser` | `UserId` | idem |
| Réinitialiser un mot de passe | POST | `UpdatePasswordUser` | `UserId, NewPassword` | message |
| Lister les rôles | GET | `GetRoleList` | — | `Id, Name` |
| Lister les rôles d'un utilisateur | POST | `GetUserRoles` | **anonyme (bug backend)** | `UserId` | `string[]` |
| Accorder/retirer un rôle | POST | `UpdateUserRole` | **anonyme (bug backend)** | `UserId, RoleName, AccessGranted` | `string[]` |

**Entités** : `ApplicationUser`, `IdentityRole`.

---

## Annexe — Diagramme de classes (entités du périmètre MVP)

```mermaid
classDiagram
    direction TB

    class BaseEntity {
        <<abstract>>
        +string Id
        +bool IsDeleted
        +DateTime? CreatedAtUtc
        +string? CreatedById
        +DateTime? UpdatedAtUtc
        +string? UpdatedById
    }

    class ApplicationUser {
        +string FirstName
        +string LastName
        +string? CompanyName
        +bool? IsBlocked
    }
    class IdentityRole {
        +string Name
    }

    class Product {
        +string? Number
        +string? Name
        +string? Description
        +double? UnitPrice
        +bool? Physical
    }
    class ProductGroup {
        +string? Name
        +string? Description
    }
    class UnitMeasure {
        +string? Name
        +string? Description
    }
    class Warehouse {
        +string? Name
        +string? Description
        +bool? SystemWarehouse
    }
    class Vendor {
        +string? Name
        +string? Number
        +string? Description
        +string? PhoneNumber
        +string? EmailAddress
    }
    class PositiveAdjustment {
        +string? Number
        +DateTime? AdjustmentDate
        +AdjustmentStatus? Status
        +string? Description
    }
    class NegativeAdjustment {
        +string? Number
        +DateTime? AdjustmentDate
        +AdjustmentStatus? Status
        +string? Description
    }
    class InventoryTransaction {
        +string? ModuleId
        +string? ModuleName
        +DateTime? MovementDate
        +InventoryTransactionStatus? Status
        +double? Movement
        +InventoryTransType? TransType
        +double? Stock
    }

    BaseEntity <|-- Product
    BaseEntity <|-- ProductGroup
    BaseEntity <|-- UnitMeasure
    BaseEntity <|-- Warehouse
    BaseEntity <|-- Vendor
    BaseEntity <|-- PositiveAdjustment
    BaseEntity <|-- NegativeAdjustment
    BaseEntity <|-- InventoryTransaction

    Product "0..*" --> "0..1" ProductGroup : ProductGroupId
    Product "0..*" --> "0..1" UnitMeasure : UnitMeasureId
    InventoryTransaction "0..*" --> "0..1" Warehouse : WarehouseId
    InventoryTransaction "0..*" --> "0..1" Product : ProductId
    ApplicationUser "0..*" --> "0..*" IdentityRole : rôles
```

*Note : `Vendor` est inclus pour la gestion des fournisseurs mais n'est pas relié directement à `PositiveAdjustment` dans ce MVP — le lien entrée-de-stock ↔ fournisseur nécessiterait le circuit complet `PurchaseOrder`/`GoodsReceive` (hors périmètre MVP).*
