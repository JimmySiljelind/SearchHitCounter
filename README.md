# SearchHitCounter

ASP.NET Core MVC-app som söker efter varje ord för sig och summerar det uppskattade antalet träffar per sökleverantör. Algolia söker i det index du väljer, inte på hela webben.

## Förutsättningar

- .NET 10 SDK
- Ett Algolia-program med ett index och en nyckel med sökbehörighet för indexet. Använd inte en adminnyckel.

## Konfigurera leverantörer

Spara nycklar lokalt med .NET User Secrets. Lägg dem inte i `appsettings.json` eller i Git.

```sh
dotnet user-secrets set "AlgoliaSearch:ApplicationId" "DITT_APP_ID"
dotnet user-secrets set "AlgoliaSearch:ApiKey" "DIN_SÖKNYCKEL"
dotnet user-secrets set "AlgoliaSearch:IndexName" "DITT_INDEX"
dotnet user-secrets set "GoogleSearch:Enabled" "false"
```

Google är på som standard för att befintliga installationer ska fungera som tidigare. Raden ovan stänger av Google för en installation som bara använder Algolia. Befintliga Google-kunder kan låta Google vara på och ange `GoogleSearch:ApiKey` och `GoogleSearch:SearchEngineId` med User Secrets. [Google Custom Search JSON API](https://developers.google.com/custom-search/v1/overview) är stängt för nya kunder och upphör den 1 januari 2027.

I en distribuerad miljö, sätt `AlgoliaSearch__ApplicationId`, `AlgoliaSearch__ApiKey` och `AlgoliaSearch__IndexName` via miljövariabler eller din driftsmiljös hemlighetshanterare. Sätt `GoogleSearch__Enabled=false` för att stänga av Google där.

## Bygg och kör lokalt

```sh
dotnet build
dotnet run --launch-profile https
```

Öppna HTTPS-adressen som visas i terminalen och ange en sökfråga. Du kan också öppna projektet i Visual Studio och trycka **F5**.
