# Architecture de MiniBank

Ce document décrit uniquement ce qui a été vérifié dans le code source. Les éléments non vérifiés sont marqués **[À confirmer]**. L'application n'a pas été exécutée pour rédiger ce document.

## 1. Vue d'ensemble

MiniBank est une solution .NET 10 (`Directory.Build.props`, `global.json` : SDK 10.0.100, `rollForward: latestFeature`) de sept projets (`MiniBank.slnx`). Elle est composée de microservices ASP.NET Core orchestrés par .NET Aspire. Les données (clients, comptes, virements) sont conservées **en mémoire** : aucune base de données ni aucun conteneur n'apparaît dans le code.

## 2. Projets et responsabilités

| Projet | Type | Responsabilité vérifiée |
|---|---|---|
| `MiniBank.AppHost` | SDK `Aspire.AppHost.Sdk/13.6.5` | Déclare les ressources et leurs références (`AppHost.cs`). Le Gateway attend `transfers` (`WaitFor`) et est le seul à avoir `WithExternalHttpEndpoints()`. |
| `MiniBank.ServiceDefaults` | Bibliothèque partagée (`IsAspireSharedProject`) | `AddServiceDefaults()` : OpenTelemetry, health checks, découverte de services, résilience HTTP standard, ProblemDetails. |
| `MiniBank.Gateway` | Web (YARP) | Reverse proxy configuré par la section `ReverseProxy` d'`appsettings.json`. |
| `MiniBank.Accounts` | Web (minimal API) | Clients, comptes, relevés, opérations de débit et de crédit. |
| `MiniBank.Transfers` | Web (minimal API) | Création et consultation des virements, plafond journalier, frais, conversion de devise, historique, métriques. |
| `MiniBank.FxRates` | Web (minimal API) | Taux de change issus d'un fournisseur **simulé** ; endpoints d'administration de pannes simulées. |
| `MiniBank.Web.Legacy` | Web (fichiers statiques) | Héberge le frontend AngularJS (`wwwroot`). |

Tous les projets web référencent `ServiceDefaults`. Seul `AppHost` référence les cinq projets web.

## 3. Points d'entrée et principaux composants

Chaque projet web a un `Program.cs` (top-level statements) qui appelle `builder.AddServiceDefaults()`. L'AppHost démarre via `AppHost.cs`.

Ports de développement (`launchSettings.json`) : Gateway 5080, Accounts 5081, Transfers 5082, FxRates 5083, Web.Legacy 5084, AppHost 15080. **[À confirmer]** : les ports réellement attribués par Aspire à l'exécution.

### Gateway
- `AddReverseProxy().LoadFromConfig(...).AddServiceDiscoveryDestinationResolver()` ; `MapReverseProxy()`.
- Routes (`appsettings.json`) :
  - `/api/customers/**` et `/api/accounts/**` : GET vers Accounts.
  - `/api/transfers/**` : toutes méthodes vers Transfers.
  - `/api/fx/**` : GET vers FxRates.
  - `/**` (ordre 1000) : vers Web.Legacy.
- Les adresses de destination sont de la forme `https+http://<nom-de-ressource>`. Les routes `/api/accounts/{id}/debit` et `/credit` (POST) et `/admin/chaos` ne sont pas routées.

### Accounts
- `InMemoryAccountStore` (singleton, `FrozenDictionary`) alimenté par `SeedData` (200 clients, 500 comptes, graines `Random` fixes).
- `CustomerEndpoints` : `GET /api/customers?search=`, `GET /api/customers/{id}`.
- `AccountEndpoints` : `GET /api/accounts?customerId=`, `GET /api/accounts/{id}`, `GET /api/accounts/{id}/statement` (50 derniers mouvements), `POST /api/accounts/{id}/debit` et `/credit`.
- `Account` (`Domain/Models.cs`) protège solde et mouvements par un verrou. Un débit supérieur au solde renvoie 409.

### Transfers
- `TransferEndpoints` : `POST /api/transfers`, `GET /api/transfers/{id}`, `GET /api/transfers?accountId=&page=&pageSize=` (50 par page par défaut, 100 au plus).
- `TransferService` : orchestration métier (voir flux 4.2).
- `TransferFeeCalculator` : 0,50 en même devise ; sinon 0,5 % du montant avec minimum 2,00.
- `AccountsClient` / `FxRatesClient` : clients HTTP typés vers `https+http://accounts` et `https+http://fxrates`.
- `InMemoryTransferStore` : virements et cotations en mémoire, historique de démonstration généré par `DemoHistory` (`Seed:TransferCount`, 50 000 par défaut).
- `TransfersMetrics` : meter `MiniBank.Transfers` (compteurs `minibank.transfers.created` et `.rejected`, histogramme `.amount`).
- `AccountCatalog` : duplique les conventions de numérotation et de devise d'Accounts, uniquement pour générer l'historique de démonstration.

### FxRates
- `FxEndpoints` : `GET /api/fx/currencies`, `/api/fx/rates`, `/api/fx/rates/{from}/{to}`. Devises : EUR, USD, GBP, CHF, TND.
- `SimulatedFxProvider` : construit une réponse JSON puis la désérialise avec Newtonsoft.Json ; ajoute une latence (`FxProvider:SimulatedLatencyMs`) et une `ActivitySource` `MiniBank.FxRates`. Aucun appel réseau vers `FxProvider:BaseUrl` n'est présent dans le code.
- `ChaosSettings` + `MapChaosEndpoints` : `GET/POST/DELETE /admin/chaos` (latence ajoutée, taux d'échec). Un échec provoque une réponse 503.

### Web.Legacy
- `UseDefaultFiles()` + `UseStaticFiles()`. Frontend AngularJS (`wwwroot/js/app.js`, `controllers.js`, `services.js`, vues HTML) avec bibliothèques locales (AngularJS, jQuery, Bootstrap). `services.js` appelle `/api/customers`, `/api/accounts`, `/api/transfers` et `/api/fx/rates` en chemins relatifs. Les versions exactes des bibliothèques front ne sont pas vérifiées ici **[À confirmer]**.

## 4. Flux principaux

### 4.1 Navigation et appels API
Le navigateur appelle le Gateway. Il sert le frontend (Web.Legacy) pour les chemins non-API et proxifie `/api/*` vers Accounts, Transfers ou FxRates selon la route.

### 4.2 Création d'un virement (`POST /api/transfers`)
1. Validation : montant > 0, comptes source et cible différents.
2. `GET` du compte source puis du compte cible auprès d'Accounts (404 si absent).
3. Plafond journalier de 10 000 par compte source et par jour UTC, hors frais, calculé depuis `InMemoryTransferStore`.
4. Si les devises diffèrent : `GET /api/fx/rates/{from}/{to}` auprès de FxRates. Paire non supportée → 422 ; fournisseur indisponible → 503. Le montant crédité est `montant × taux`, arrondi à 2 décimales.
5. Calcul des frais (`TransferFeeCalculator`).
6. `POST .../debit` sur la source (montant + frais) : 409 si solde insuffisant.
7. `POST .../credit` sur la cible.
8. Enregistrement du virement et de la cotation, métriques `minibank.transfers.*`, journal. Réponse 201.

Les erreurs sont renvoyées en ProblemDetails.

**[À confirmer]** : les étapes 6 et 7 sont deux appels HTTP distincts. Je n'ai trouvé aucun mécanisme de compensation si le crédit échoue après le débit. Le résultat de la métrique d'échec dans ce cas n'est pas vérifié.

### 4.3 Historique et relevé
- Historique : lu dans `InMemoryTransferStore` (Transfers), par compte source, du plus récent au plus ancien.
- Relevé : lu dans les mouvements en mémoire du compte (Accounts).
- L'historique de démonstration de Transfers est généré indépendamment d'Accounts et ne modifie pas les soldes (cohérent avec `DemoHistory`, qui ne fait aucun appel à Accounts).

### 4.4 Résilience
- Tous les `HttpClient` reçoivent le handler de résilience standard (`ConfigureHttpClientDefaults`).
- Le client FxRates de Transfers ajoute un handler `fx-rates-fast-retry` : 6 relances sans délai, timeout de 300 ms. **[À confirmer]** : l'interaction exacte avec le handler standard et l'effet sur le fournisseur dégradé.
- Les exceptions HTTP, de rejet de résilience et de timeout sont converties en `ProviderUnavailable`.

### 4.5 Télémétrie
Traces, métriques (ASP.NET Core, HttpClient, runtime, meters `MiniBank.*`) et logs OpenTelemetry. L'export OTLP n'est activé que si `OTEL_EXPORTER_OTLP_ENDPOINT` est défini (injecté par Aspire). **[À confirmer]** : la présence effective du tableau de bord Aspire à l'exécution. Les endpoints `/health` et `/alive` ne sont mappés qu'en environnement Development.

## 5. Dépendances externes et technologies

| Élément | Source de vérification |
|---|---|
| .NET 10, C# (`LangVersion` latest), nullable et implicit usings activés | `Directory.Build.props` |
| ASP.NET Core minimal APIs, ProblemDetails | `Program.cs`, `Endpoints/*` |
| .NET Aspire AppHost 13.6.5 | `MiniBank.AppHost.csproj` |
| YARP `Yarp.ReverseProxy` 2.3.0, `Microsoft.Extensions.ServiceDiscovery.Yarp` 10.11.1 | `Directory.Packages.props`, Gateway |
| `Microsoft.Extensions.ServiceDiscovery` et `Http.Resilience` 10.11.1 (Polly en transitif) | ServiceDefaults |
| OpenTelemetry 1.21.0 (AspNetCore, Http, Runtime, exporter OTLP) | ServiceDefaults |
| `Newtonsoft.Json` 12.0.3 | FxRates uniquement |
| AngularJS, jQuery, Bootstrap (fichiers dans `wwwroot/lib`) | Web.Legacy |
| Stockage en mémoire | `InMemoryAccountStore`, `InMemoryTransferStore` |

- **Fournisseur de taux** : l'API externe est simulée localement. `FxProvider:BaseUrl` et `ApiKey` sont configurés mais non utilisés pour un appel réseau. La clé est présente en clair dans `appsettings.json` de FxRates. **[À confirmer]** : s'il s'agit d'une valeur fictive.
- **Vulnérabilité** : le README mentionne un avertissement NU1903. Le paquet concerné n'est pas identifié avec certitude (`Newtonsoft.Json` 12.0.3 est un candidat) **[À confirmer]**.
- **Base de données, conteneurs, tests, CI/CD** : aucun projet de test, fichier Docker ni pipeline n'a été trouvé dans le dépôt. `scripts/issues.yaml` n'a pas été analysé **[À confirmer]**.

## 6. Diagramme

```mermaid
flowchart LR
  browser(["Navigateur"]) -->|"HTTP :5080"| gw["Gateway (YARP)"]
  gw -->|"/** (frontend)"| web["Web.Legacy (AngularJS statique)"]
  gw -->|"GET /api/customers, /api/accounts"| acc["Accounts"]
  gw -->|"/api/transfers"| trf["Transfers"]
  gw -->|"GET /api/fx"| fx["FxRates"]
  trf -->|"GET compte, POST debit/credit"| acc
  trf -->|"GET taux"| fx
  fx --> prov[("Fournisseur de taux simulé (en process)")]
  acc --> mem1[("Mémoire")]
  trf --> mem2[("Mémoire")]
  host["AppHost (Aspire)"] -.->|"lance et référence"| gw
  host -.-> acc
  host -.-> trf
  host -.-> fx
  host -.-> web
  sd["ServiceDefaults"] -.->|"OpenTelemetry, santé, résilience, découverte"| gw
  sd -.-> acc
  sd -.-> trf
  sd -.-> fx
  sd -.-> web
  gw & acc & trf & fx & web -. "OTLP si configuré" .-> dash["Collecteur OTLP / tableau de bord Aspire (à confirmer)"]
```

## 7. Synthèse des points à confirmer

- Ports effectifs à l'exécution et présence du tableau de bord Aspire.
- Absence de compensation entre débit et crédit dans un virement.
- Interaction entre le retry rapide de FxRates (6 relances, timeout 300 ms) et la résilience standard.
- Statut de la clé `ApiKey` dans `appsettings.json` (fictive ou réelle).
- Vulnérabilité NU1903 : paquet concerné.
- Versions exactes des bibliothèques front dans `wwwroot/lib`.
- Contenu et usage de `scripts/issues.yaml`.
