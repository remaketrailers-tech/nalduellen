# Nålduellen – egen version för hemskärmen

En webbsida som fungerar som en app på iPhone (och Android). Ingen inloggning behövs för spelarna.

- **Samma mobil** fungerar direkt, även utan internet när sidan har öppnats en gång.
- **Två mobiler** kräver att du gör steg 1 (gratis Firebase-databas, ca 5 minuter).

Filerna i mappen:

| Fil | Vad den är |
|---|---|
| index.html | Själva spelet |
| countries.json | Kartdata |
| config.js | Här klistrar du in din Firebase-konfiguration |
| manifest.webmanifest, icon-*.png | Gör att sidan får ikon och öppnas i helskärm |
| sw.js | Sparar spelet så att det går att spela utan nät |
| database.rules.json | Regler att klistra in i Firebase |

---

## Steg 1 – Firebase (bara för "Två mobiler")

1. Gå till **console.firebase.google.com** och logga in med ett Google-konto.
2. Tryck **Skapa projekt** (Create project), döp det till t.ex. `nalduellen`. Google Analytics behövs inte.
3. I menyn till vänster: **Build → Realtime Database → Create database**.
   Välj plats **Belgium (europe-west1)** och starta i **locked mode**.
4. Öppna fliken **Rules** i databasen, ta bort allt och klistra in innehållet i `database.rules.json`. Tryck **Publish**.
5. Gå till **Project settings** (kugghjulet) → **Your apps** → tryck på webbikonen `</>`.
   Döp appen till `Nålduellen` (Firebase Hosting behövs inte) och tryck **Register app**.
6. Du får en kodbit med `const firebaseConfig = { ... }`. Kopiera allt mellan klamrarna `{ }`.
7. Öppna `config.js` och byt raden `window.FIREBASE_CONFIG = null;` mot:

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "...",
     databaseURL: "...",
     projectId: "...",
     appId: "..."
   };
   ```

   Kontrollera att **databaseURL** finns med (den slutar på `firebasedatabase.app`). Saknas den: kopiera adressen som står överst på Realtime Database-sidan.

Gratisnivån (Spark) räcker gott för det här spelet. Matchdata ligger i databasen under `games/` och kan raderas där när du vill.

## Steg 2 – Lägg upp sidan gratis

Välj ett av alternativen.

**A. GitHub Pages (permanent, gratis)**
1. Skapa ett konto på github.com om du inte har ett.
2. Tryck **New repository**, döp det till `nalduellen`, välj **Public**, skapa.
3. Tryck **uploading an existing file** och dra in alla filer från den här mappen (inte själva mappen). Tryck **Commit changes**.
4. Gå till **Settings → Pages**. Under *Branch* väljer du `main` och `/ (root)`, tryck **Save**.
5. Efter någon minut finns spelet på `https://DITT-ANVÄNDARNAMN.github.io/nalduellen/`.

**B. Netlify (snabbast)**
1. Gå till **app.netlify.com/drop** och dra in hela mappen.
2. Skapa ett gratiskonto när du blir ombedd, annars försvinner sidan efter en stund.

Ändrar du något senare (t.ex. `config.js`): ladda upp filen igen på samma ställe.

## Steg 3 – Lägg spelet på hemskärmen

**iPhone:** öppna adressen i **Safari** → tryck **Dela** → **Lägg till på hemskärmen** → **Lägg till**.
**Android:** öppna i Chrome → menyn ⋮ → **Installera app** / **Lägg till på startskärmen**.

Skicka adressen till din kompis så gör hen samma sak.

## Så spelar ni på två mobiler

1. En av er väljer **Två mobiler → Skapa spel** och får en kod med fyra tecken.
2. Den andra väljer **Två mobiler**, skriver koden och trycker **Gå med**.
3. Matchen sparas i databasen. Stänger någon appen kan hen öppna den igen, trycka **Gå med** med samma kod och fortsätta där ni var. Man kan till och med gissa när den andra inte är ansluten.

## Bra att veta

- Vem som helst som känner till en spelkod kan i princip läsa och skriva i just den matchen. Det spelar ingen roll för ett kompisspel, men lägg inte in något hemligt.
- Firebase-uppgifterna i `config.js` är gjorda för att ligga öppet i en webbsida; skyddet sköts av reglerna från steg 1.
