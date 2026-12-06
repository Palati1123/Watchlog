# CLAUDE.md

Osobní Android aplikace **Watchlog** pro evidenci zhlédnutých filmů a seriálů a jejich hodnocení.
**Kompletní specifikace je v `SPEC.md`. Před každou prací si přečti relevantní kapitoly.**

## Jak pracovat
- Postupuj podle milníků v `SPEC.md` (kap. 13), vždy jen jeden milník najednou. Na konci milníku shrň, co je hotové, a počkej na potvrzení.
- Když je specifikace nejasná nebo v rozporu s realitou API či knihoven, zeptej se. Nedomýšlej funkce mimo rozsah (kap. 2).
- Před commitem musí projít build, testy a lint.
- Verze knihoven vždy přes `gradle/libs.versions.toml`, nejnovější stabilní a navzájem kompatibilní (Kotlin ↔ KSP ↔ Compose compiler plugin).

## Příkazy
```bash
./gradlew assembleDebug        # build
./gradlew testDebugUnitTest    # unit testy
./gradlew connectedDebugAndroidTest   # instrumentované testy (Room, UI), potřebuje zařízení/emulátor
./gradlew lintDebug
```

## Konvence
- Kód, identifikátory a komentáře anglicky. UI texty česky v `res/values/strings.xml`, žádné hardcoded stringy.
- MVVM: Composable → ViewModel (`StateFlow<UiState>`) → repozitář/use case → Room/Retrofit. UI nezná entity ani DTO.
- DI přes Hilt (`@HiltViewModel`, moduly v balíčku `di`).
- Coroutines a `Flow`, žádné `GlobalScope`, žádné blokující volání na main threadu.
- Hodnocení je vždy přes value class `Rating` (interně poloviny 0–20), nikdy jako surový `Float`.
- Změna Room schématu = zvýšení verze + migrace + test migrace. Nikdy `fallbackToDestructiveMigration`.
- Nové funkce a opravy pokrýt testy (viz `SPEC.md` kap. 12).

## Tajné údaje
- API klíče jsou v `local.properties` (`TMDB_TOKEN`, `OMDB_KEY`). Nikdy je necommituj ani nevypisuj.
- `local.properties` musí být v `.gitignore`.
- Aplikace se musí sestavit i bez klíčů (online funkce pak zobrazí hlášku).
