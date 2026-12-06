# Watchlog: specifikace aplikace

Osobní Android aplikace pro evidenci zhlédnutých a plánovaných filmů a seriálů a jejich hodnocení.
V celém dokumentu slovo **„titul“** znamená film nebo seriál.

## 1. Kontext a cíl

Autor si teď zapisuje filmy do textových poznámek v telefonu ve formátu `název filmu - [hodnocení 0-10]`.
Záznamů je už moc a poznámky neumožňují rozumné vyhledávání, řazení ani sdílení.

Cíl aplikace:
- rychle přidat titul, z velké části automaticky z online databáze (TMDB), bez ručního přepisování údajů,
- vyhledávat, filtrovat a řadit podle názvu, hodnocení, žánru, herců, režiséra, roku a stavu,
- import a export v čitelném formátu, se kterým pracuje i LLM,
- sdílet jednotlivé tituly i celý seznam.

Jde o **osobní projekt** pro jednoho uživatele. Aplikace se nebude zveřejňovat na Google Play, nemá uživatelské účty ani backend.

## 2. Rozsah

### V rozsahu
- CRUD titulů (film / seriál)
- vyhledání titulu v TMDB a stažení metadat
- ruční přidání titulu bez TMDB (offline, nebo když titul v TMDB není) a jeho pozdější propojení s TMDB
- vlastní hodnocení 0–10 s krokem 0,5 a volitelné slovní hodnocení
- stav: zhlédnuto / chci vidět
- volitelné datum zhlédnutí (jen jedno, poslední)
- u seriálů jednoduchý postup sledování („skončil jsem na S01E05“)
- externí hodnocení: TMDB, IMDb, Rotten Tomatoes, Metacritic (přes OMDb)
- vlastní štítky (např. „kino“, „s přítelkyní“, „Netflix“)
- vyhledávání, filtrování a řazení
- zákaz duplicit
- export a import do JSON
- sdílení jednoho titulu jako text a sdílení celého seznamu jako souboru
- statistiky
- záloha přes Android Auto Backup

### Mimo rozsah (teď se neimplementuje)
- hodnocení jednotlivých sezón a epizod, detailní evidence epizod
- historie opakovaných zhlédnutí
- import starých textových poznámek (autor si je převede přes LLM do formátu exportu, viz kap. 9)
- synchronizace mezi zařízeními, účty, společné seznamy
- „kde sledovat“ (streamovací služby)
- zveřejnění na Google Play

## 3. Technologie a architektura

| Oblast | Volba |
|---|---|
| Jazyk | Kotlin |
| UI | Jetpack Compose, Material 3 (dynamické barvy, světlý i tmavý režim) |
| Architektura | MVVM, jednosměrný tok dat (UI state jako `StateFlow`, události jako metody ViewModelu) |
| DI | Hilt |
| Databáze | Room (+ KSP), `Flow` pro reaktivní čtení |
| Síť | Retrofit + OkHttp + kotlinx.serialization |
| Obrázky | Coil (diskový cache pro plakáty) |
| Navigace | Navigation Compose (type-safe routes přes `@Serializable`) |
| Nastavení | DataStore Preferences |
| Testy | JUnit, kotlinx-coroutines-test, Turbine, Room in-memory testy, MockWebServer pro API |
| Min SDK | 26 |
| Target / compile SDK | nejnovější stabilní |

Verze knihoven spravuj přes `gradle/libs.versions.toml`.

### Vrstvy a balíčky

Jeden Gradle modul `app`, rozdělený do balíčků:

```
cz.<jmeno>.watchlog
├── data
│   ├── local        // Room: entity, DAO, databáze, migrace
│   ├── remote       // TMDB a OMDb: Retrofit API, DTO
│   ├── backup       // export/import JSON (DTO + mapování)
│   └── repository   // implementace repozitářů
├── domain
│   ├── model        // doménové modely (nezávislé na Room/DTO)
│   ├── repository   // rozhraní repozitářů
│   └── usecase      // jen tam, kde je logika netriviální (duplicity, import, statistiky)
├── ui
│   ├── library      // seznam + vyhledávání/filtry
│   ├── detail
│   ├── edit         // přidání/úprava
│   ├── search       // hledání v TMDB
│   ├── stats
│   ├── settings     // export/import, štítky, o aplikaci
│   ├── components   // sdílené composables
│   └── theme
└── di               // Hilt moduly
```

Pravidla:
- UI nikdy nepracuje přímo s Room entitami ani s DTO, jen s doménovými modely nebo UI modely.
- ViewModel nevolá Retrofit ani DAO napřímo, jen repozitáře nebo use cases.
- Mapování (Entity ↔ Domain ↔ DTO) má vlastní funkce a je pokryté testy.

## 4. Datový model

### 4.1 Doménový model (zjednodušeně)

```kotlin
enum class MediaType { MOVIE, TV }
enum class WatchStatus { WATCHED, WANT_TO_WATCH }

data class Title(
    val id: Long,
    val mediaType: MediaType,
    val title: String,                // anglický název z TMDB nebo ručně zadaný
    val originalTitle: String?,
    val year: Int?,                   // rok vydání / první epizody
    val overview: String?,
    val posterPath: String?,          // relativní cesta TMDB
    val runtimeMinutes: Int?,         // film: délka; seriál: typická délka epizody
    val genres: List<String>,
    val directors: List<String>,      // film: režiséři; seriál: tvůrci (created_by)
    val cast: List<CastMember>,       // max. 15 hlavních herců, seřazeno podle pořadí v TMDB
    val tags: List<Tag>,
    val status: WatchStatus,
    val myRating: Rating?,            // null = nehodnoceno
    val review: String?,              // slovní hodnocení
    val watchedDate: LocalDate?,
    val tvProgress: EpisodeRef?,      // jen u TV, např. S01E05
    val tmdbId: Int?,                 // null = ruční záznam
    val imdbId: String?,
    val externalRatings: ExternalRatings,
    val addedAt: Instant,
    val updatedAt: Instant,
)

data class ExternalRatings(
    val tmdbAverage: Double?,  // 0–10
    val tmdbVoteCount: Int?,
    val imdbRating: Double?,   // 0–10
    val imdbVotes: Int?,
    val rottenTomatoes: Int?,  // %
    val metacritic: Int?,      // 0–100
    val fetchedAt: Instant?,
)

data class EpisodeRef(val season: Int, val episode: Int)  // zobrazení "S01E05"
```

### 4.2 Hodnocení

- Škála 0–10 s krokem 0,5.
- **V DB se ukládá jako `Int` v polovinách** (`ratingHalves`, 0–20), takže nevznikají chyby s floaty. Převod a validaci řeší value class `Rating`.
- Zobrazuje se jako „8,5“ (česká desetinná čárka), v exportu jako číslo `8.5`.
- Při stavu `WANT_TO_WATCH` je hodnocení skryté, ale nemaže se, když se stav změní zpět.

### 4.3 Room schéma

Tabulky:
- `titles`: hlavní záznam. Seznamová pole jsou v samostatných tabulkách. Kvůli vyhledávání bez diakritiky a velikosti písmen má navíc `titleNormalized` a `originalTitleNormalized`.
- `genres` (id, name) + `title_genres` (titleId, genreId)
- `people` (id, tmdbPersonId nullable, name, nameNormalized) + `title_credits` (titleId, personId, role: `CAST` / `DIRECTOR`, character nullable, order)
- `tags` (id, name unique) + `title_tags` (titleId, tagId)

Indexy a omezení:
- **unikátní index `(mediaType, tmdbId)`**. SQLite povoluje více řádků s `NULL`, takže ruční záznamy omezení neporuší.
- index na `titleNormalized`, `status`, `ratingHalves`, `year`
- cizí klíče s `onDelete = CASCADE` u spojovacích tabulek
- osiřelé záznamy v `people` a `genres` se mažou po smazání titulu (nebo pravidelně)

Schéma exportuj (`room.schemaLocation`) a od verze 1 piš migrace. **Žádné `fallbackToDestructiveMigration`**, data jsou nenahraditelná.

### 4.4 Normalizace textu

`normalize(s)` = trim → lowercase → odstranění diakritiky (`Normalizer.Form.NFD` + odstranění combining marks) → sloučení vícenásobných mezer.
Používá se pro vyhledávání i kontrolu duplicit.

## 5. Duplicity

Titul je duplicitní, pokud:
1. má stejné `mediaType` a `tmdbId` jako existující záznam (hlídá i DB index), **nebo**
2. jeden z nich nemá `tmdbId` a oba mají stejné `mediaType`, stejný normalizovaný název (nebo originální název) a stejný rok. Pokud rok chybí u jednoho z nich, stačí shoda názvu.

Chování:
- **Přidání z TMDB:** výsledky vyhledávání, které už v knihovně jsou, mají štítek „V knihovně“. Klepnutí otevře existující detail místo nového přidání.
- **Ruční přidání nebo úprava:** při shodě se uložení zablokuje a zobrazí se hláška s odkazem na existující záznam.
- **Propojení ručního záznamu s TMDB:** pokud už existuje záznam se stejným `tmdbId`, nabídni sloučení (ponechat moje hodnocení, recenzi, datum a štítky z ručního záznamu, metadata z TMDB).
- **Import:** viz kap. 9.

Logika je v jednom use case (`CheckDuplicateUseCase`) a je pokrytá unit testy.

## 6. Externí API

### 6.1 TMDB
- Autentizace: **API Read Access Token (v4)** v hlavičce `Authorization: Bearer …`.
- Jazyk: `language=en-US`.
- Endpointy:
  - `GET /3/search/multi?query=…`: vyhledávání (výsledky `person` odfiltruj), stránkování
  - `GET /3/movie/{id}?append_to_response=credits` (IMDb ID je přímo v `imdb_id`)
  - `GET /3/tv/{id}?append_to_response=credits,external_ids` (IMDb ID v `external_ids.imdb_id`, tvůrci v `created_by`)
- Mapování:
  - režisér filmu = `credits.crew` s `job == "Director"`
  - seriál: `directors` = `created_by`, `runtimeMinutes` = první hodnota `episode_run_time`, pokud existuje
  - `year` z `release_date` / `first_air_date`
- Plakáty: `https://image.tmdb.org/t/p/w342{poster_path}` (seznam `w185`, detail `w500`).
- **Atribuce:** TMDB vyžaduje v aplikaci logo TMDB a text „This product uses the TMDB API but is not endorsed or certified by TMDB.“ Dej ho do Nastavení → O aplikaci.

### 6.2 OMDb
- `GET https://www.omdbapi.com/?i={imdbId}&apikey={key}`
- Z `imdbRating`, `imdbVotes` a pole `Ratings` (Rotten Tomatoes `"87%"`, Metacritic `"74/100"`) parsuj čísla. `"N/A"` znamená `null`.
- Volá se jen pokud je k dispozici `imdbId`.
- Free tier má denní limit, proto se hodnocení stahuje jen:
  - při přidání titulu,
  - ručně tlačítkem „Aktualizovat údaje“ v detailu,
  - hromadně v Nastavení („Aktualizovat externí hodnocení“): sekvenčně, s mezerou mezi požadavky, jen tituly s `fetchedAt` starším než 30 dní, se zobrazeným průběhem a možností zrušit.
- Selhání OMDb nesmí zablokovat uložení titulu. Hodnocení prostě zůstanou prázdná.

### 6.3 API klíče
- V `local.properties` (není v gitu): `TMDB_TOKEN=…`, `OMDB_KEY=…`. Do `BuildConfig` se propíší přes `buildConfigField`.
- Když klíč chybí, aplikace jde sestavit a funguje offline (ruční přidávání). Online funkce zobrazí srozumitelnou hlášku.
- Klíč v APK jde vytáhnout. U osobní aplikace je to přijatelné.

### 6.4 Chyby a offline
- Síťové chyby se mapují na doménový `Result`/sealed typ (`NoConnection`, `Unauthorized`, `NotFound`, `RateLimited`, `Unknown`).
- UI ukáže hlášku a možnost „Zkusit znovu“. Bez připojení navrhne ruční přidání.

## 7. Obrazovky a funkce

UI texty jsou česky, v `strings.xml` (žádné hardcoded stringy). Metadata z TMDB jsou anglicky.

### 7.1 Knihovna (hlavní obrazovka)
- Seznam titulů: plakát, název, rok, typ (ikona film/seriál), moje hodnocení, u seriálu postup (S01E05), štítky.
- Nahoře vyhledávací pole. Hledá se v názvu, originálním názvu, hercích a režisérech/tvůrcích (normalizovaně, podřetězec).
- Rychlé filtry (chips): Vše / Filmy / Seriály a Zhlédnuto / Chci vidět.
- Bottom sheet „Filtry a řazení“:
  - filtry: žánry (více), štítky (více), rozsah mého hodnocení, rozsah roku vydání, jen nehodnocené
  - řazení: datum přidání, název, moje hodnocení, IMDb hodnocení, rok vydání, datum zhlédnutí; vzestupně/sestupně
  - poslední zvolené řazení a filtry se pamatují (DataStore)
- FAB „Přidat“ otevře hledání v TMDB.
- Swipe pro smazání s možností „Zpět“ (snackbar).
- Prázdný stav s návodem.

### 7.2 Hledání v TMDB
- Pole pro dotaz s debounce cca 400 ms, výsledky s plakátem, názvem, rokem a typem.
- Výsledky, které už jsou v knihovně, mají štítek „V knihovně“.
- Výběr výsledku stáhne detail a otevře formulář s předvyplněnými metadaty.
- Odkaz „Nenašel jsem, přidat ručně“.

### 7.3 Formulář přidání / úpravy
- U TMDB titulu je náhled metadat (needitovatelný). U ručního záznamu jde editovat název, originální název, rok, typ a žánry.
- Stav: zhlédnuto / chci vidět.
- Moje hodnocení: slider 0–10 s krokem 0,5 a velkým zobrazením hodnoty. Jde i „bez hodnocení“.
- Slovní hodnocení (víceřádkové, volitelné).
- Datum zhlédnutí (date picker, volitelné, rychlá volba „Dnes“).
- U seriálu „Skončil jsem na“: textové pole ve formátu `S01E05`. Validace regexem `^[Ss](\d{1,2})[Ee](\d{1,3})$`, uloží se jako čísla, prázdné = nevyplněno.
- Štítky: výběr existujících a vytvoření nového.
- Kontrola duplicit před uložením.

### 7.4 Detail titulu
- Plakát, název, originální název, rok, délka, žánry, režisér/tvůrci, herci (vodorovný seznam), popis.
- Moje hodnocení, recenze, datum zhlédnutí, postup u seriálu, štítky.
- Externí hodnocení: TMDB x,x/10 (počet hlasů), IMDb x,x/10, Rotten Tomatoes xx %, Metacritic xx/100 a datum aktualizace.
- Akce: Upravit, Smazat (s potvrzením), Sdílet, Aktualizovat údaje (TMDB + OMDb), Otevřít v TMDB/IMDb (prohlížeč). U ručního záznamu navíc „Propojit s TMDB“.
- Klepnutí na herce, žánr nebo štítek otevře knihovnu s příslušným filtrem nebo vyhledáváním.

### 7.5 Statistiky
- počet zhlédnutých filmů a seriálů, počet „chci vidět“
- průměrné moje hodnocení (zvlášť filmy a seriály)
- histogram mého hodnocení (0–10 po 0,5)
- nejčastější žánry a průměrné hodnocení v nich
- nejčastější herci a režiséři (top 10)
- zhlédnuto podle roku (podle `watchedDate`) a podle dekády vydání
- celkový čas filmů (součet `runtimeMinutes` zhlédnutých filmů)
- rozdíl mého hodnocení oproti IMDb: tituly, které hodnotím nejvíc nad a pod průměrem

Grafy se kreslí jednoduše vlastními composables (Canvas / pruhy), bez těžké grafové knihovny.

### 7.6 Nastavení
- Export, Import (kap. 9)
- Správa štítků (přejmenovat, smazat, sloučit)
- Hromadná aktualizace externích hodnocení
- O aplikaci: verze, TMDB atribuce, informace o OMDb

## 8. Sdílení

- **Jeden titul** přes `Intent.ACTION_SEND` (text/plain):
  ```
  Inception (2010) – film
  Moje hodnocení: 9,5/10
  „Slovní hodnocení, pokud je“
  IMDb 8,8 · RT 87 % · Metacritic 74
  https://www.themoviedb.org/movie/27205
  ```
  Řádky s prázdnými údaji se vynechají.
- **Celý seznam:** vygeneruje se exportní JSON (kap. 9) do cache a nasdílí přes `FileProvider` + `ACTION_SEND`. Volitelně i čitelný Markdown seznam (`název (rok) – hodnocení`) jako druhá volba ve stejném dialogu.

## 9. Export a import

### 9.1 Formát
JSON v UTF-8, odsazený (pretty-printed), aby byl čitelný pro člověka i LLM. Soubor `watchlog-export-YYYY-MM-DD.json`. Ukládá se přes Storage Access Framework (`CreateDocument`), takže jde uložit i na Google Drive.

```json
{
  "format": "watchlog-export",
  "schemaVersion": 1,
  "exportedAt": "2026-12-06T21:00:00Z",
  "items": [
    {
      "type": "movie",
      "title": "Inception",
      "originalTitle": "Inception",
      "year": 2010,
      "status": "watched",
      "myRating": 9.5,
      "review": "Skvělý soundtrack.",
      "watchedDate": "2024-05-01",
      "tvProgress": null,
      "tags": ["kino"],
      "tmdbId": 27205,
      "imdbId": "tt1375666",
      "genres": ["Action", "Science Fiction", "Adventure"],
      "directors": ["Christopher Nolan"],
      "cast": ["Leonardo DiCaprio", "Joseph Gordon-Levitt", "Elliot Page"],
      "runtimeMinutes": 148,
      "externalRatings": { "tmdb": 8.4, "imdb": 8.8, "rottenTomatoes": 87, "metacritic": 74 },
      "addedAt": "2026-12-06T20:15:00Z"
    },
    {
      "type": "tv",
      "title": "Severance",
      "year": 2022,
      "status": "watched",
      "myRating": 9,
      "tvProgress": "S02E04"
    }
  ]
}
```

Hodnoty: `type` = `movie` | `tv`, `status` = `watched` | `want_to_watch`, `myRating` = číslo 0–10 po 0,5 nebo `null`, data v ISO 8601.

### 9.2 Pravidla importu
- **Povinné je jen `title`.** Ostatní pole jsou volitelná: `type` je výchozí `movie`; `status` je `watched`, pokud je vyplněné `myRating`, jinak `want_to_watch`. Díky tomu stačí z LLM minimální položky typu `{"title": "Matrix", "myRating": 8.5}`.
- Neznámá pole se ignorují (`ignoreUnknownKeys`). Neplatné položky (např. hodnocení 11 nebo 7,3) se přeskočí a vypíšou v reportu i s důvodem. Zbytek importu proběhne.
- `myRating` se zaokrouhlí na nejbližší 0,5 jen pokud je odchylka ≤ 0,01, jinak je položka neplatná.
- **Duplicity** (pravidla z kap. 5): uživatel před importem zvolí režim
  - *Přeskočit* (výchozí): existující záznam zůstane beze změny
  - *Aktualizovat moje údaje*: přepíše hodnocení, recenzi, datum, stav, postup a sloučí štítky; metadata nechá
- Před potvrzením se ukáže náhled: kolik bude nových, duplicitních a neplatných položek.
- Import probíhá v jedné DB transakci.
- Po importu se zobrazí report (přidáno / aktualizováno / přeskočeno / chyby).
- Položky bez `tmdbId` se uloží jako ruční záznamy. V knihovně je jde vyfiltrovat („Bez TMDB“) a postupně propojit přes „Propojit s TMDB“.
- `schemaVersion` vyšší než podporovaná → import se odmítne se srozumitelnou hláškou.

### 9.3 Převod starých poznámek (mimo aplikaci)
Do README přidej prompt pro LLM, který převede řádky `název - hodnocení` na položky ve formátu 9.1 (jen `title`, `type`, `myRating`, případně `year`).

## 10. Záloha (Android Auto Backup)

- `android:allowBackup="true"`, `fullBackupContent` (Android ≤ 11) a `dataExtractionRules` (Android 12+).
- Zahrnout databázi (včetně `-wal` / `-shm`) a DataStore. Vyloučit cache (plakáty).
- Ověřit postupem z dokumentace (`adb shell bmgr backupnow <package>`, odinstalace, instalace, kontrola obnovy). Postup sepiš do README.
- Doplňkem je ruční export (kap. 9) na Google Drive přes SAF.

## 11. Nefunkční požadavky

- Plynulý seznam i se 2 000+ tituly (LazyColumn s `key`, dotazy a filtrování v DB, ne v paměti).
- Všechny DB a síťové operace mimo main thread (coroutines, `Dispatchers.IO` v data vrstvě).
- Funguje offline (vše kromě hledání a aktualizace z TMDB/OMDb).
- Při otočení obrazovky ani při ukončení procesu se neztratí rozepsaný formulář (`SavedStateHandle`).
- Přístupnost: content descriptions u ikon a plakátů, dostatečně velké dotykové plochy.
- Žádné hardcoded UI stringy, žádné API klíče v gitu.

## 12. Testování

- Unit testy: `Rating` (převody, validace), `normalize`, `CheckDuplicateUseCase`, parsování `S01E05`, mapování TMDB a OMDb DTO (včetně `"N/A"`), export/import (round-trip, minimální položky, neplatné položky, režimy duplicit), výpočty statistik.
- Room testy (in-memory): unikátní index, kaskádové mazání, vyhledávací a filtrační dotazy, migrace (`MigrationTestHelper`) od první změny schématu.
- API testy s MockWebServer a ukázkovými JSON odpověďmi v `test/resources`.
- ViewModel testy s fake repozitáři a Turbine.
- UI testy jen pro kritické toky (přidání titulu, filtr), pokud to nebude neúměrně pracné.

## 13. Postup implementace (milníky)

Každý milník končí buildem bez chyb, prošlými testy a commitem.

1. **Kostra:** projekt, Hilt, Room, navigace, téma, doménové modely, `Rating`, `normalize`.
2. **Ruční CRUD:** knihovna, ruční přidání a úprava, detail, mazání, stavy, datum, postup u seriálu, kontrola duplicit.
3. **Vyhledávání, filtry a řazení** v knihovně, ukládání voleb do DataStore.
4. **TMDB:** hledání, stažení detailu, plakáty (Coil), štítek „V knihovně“, propojení ručního záznamu, atribuce.
5. **OMDb:** externí hodnocení, aktualizace jednoho titulu i hromadná.
6. **Štítky:** přiřazování, filtr, správa.
7. **Export, import a sdílení.**
8. **Statistiky.**
9. **Auto Backup, doladění UI**, prázdné a chybové stavy, přístupnost, README.

## 14. Otevřené body

- Název aplikace a package name (`cz.palat.watchlog`) doplní autor.
- Ikona aplikace: zatím výchozí adaptivní ikona s jednoduchým motivem.
