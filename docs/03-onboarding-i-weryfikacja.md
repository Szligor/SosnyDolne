# ✅ Onboarding i weryfikacja

> ✅ **Decyzja (V3):** dzielnica **nie używa** wbudowanego „Wprowadzenia" (Onboarding) Discorda. Nowych witamy prostszym zestawem: **Ekran powitalny + powitanie Carl-bota + reaction-role**, a rolę 🔵 Mieszkaniec potwierdza lekka ręczna weryfikacja nicku. Uzasadnienie: [Dlaczego nie pełne „Wprowadzenie"](#dlaczego-nie-pełne-wprowadzenie).

## Community Server — ustawienia podstawowe

`Ustawienia serwera → Włącz Community`, a w *Społeczność → Przegląd* ustaw:

| Ustawienie | Wartość |
|---|---|
| Kanał zasad | `#przewodnik` |
| Kanał aktualizacji społeczności | `#ogłoszenia` |
| Poziom weryfikacji | Średni (wymaga zweryfikowanego e-maila — odsiewa boty) |
| Statystyki (Insights) | Włączone |
| Główny język serwera | Polski |

**Kanał systemowy** (*Ustawienia serwera → Przegląd*) → `#przewodnik`.
**Powiadomienia domyślne** → „Tylko @wzmianki" (żeby bot i ogłoszenia nie pingowały wszystkich).

**Opis serwera:**
```
🌲 Oficjalny serwer dzielnicy Sosny Dolne na serwerze Minecraft HodowlaRP.pl

Zamieszkaj, zbuduj swoją działkę i działaj w naszej społeczności!
Reprezentant: @wydereczka<3 | hodowlarp.pl
```

## Ekran powitalny

`Społeczność → Ekran powitalny` — krótki opis dzielnicy + do 5 wyróżnionych kanałów:

| Pole | Treść |
|---|---|
| Nagłówek | Witaj w Sosnach Dolnych! 🌲 |
| Podtytuł | Oficjalna dzielnica na serwerze HodowlaRP.pl — zamieszkaj, zbuduj, działaj! |
| Polecane kanały | `#przewodnik` („Zacznij tutaj"), `#ogłoszenia` („Najnowsze ogłoszenia"), `#ogólny` („Przywitaj się") |

## Powitania — Carl-bot

Ustawiane w Carl-bocie (zob. [Boty i moderacja](04-konfiguracja-mee6.md#carl-bot)):

- **Wiadomość powitalna** na `#przewodnik`, np. *„Witaj {user} w Sosnach Dolnych! 🌲 Zacznij od zasad, potem odbierz rolę Mieszkańca."*
- **Automatyczna rola przy wejściu** — `⚪ Gość`.

## Ścieżka Gość → Mieszkaniec (przyjęty model)

1. **Nowy dołącza** → Carl-bot nadaje `⚪ Gość` i wysyła powitanie na `#przewodnik`.
2. **Gość widzi tylko** kategorię `🌲 WITAJ W SOSNACH` (do odczytu) — czyta opis dzielnicy i zasady.
3. **Klika reakcję 🌲** pod wiadomością o roli w `#przewodnik` → Carl-bot nadaje `🔵 Mieszkaniec`, co odblokowuje resztę kategorii wg [macierzy uprawnień](02-role-i-uprawnienia.md#macierz-uprawnień-per-kategoria).
4. **Lekka weryfikacja** — władze przy okazji sprawdzają nick MC / numer działki (rejestr Notion). Jeśli coś nie gra → rozmowa na `#zgłoszenia`. Przy ~44 osobach ręczna kontrola w zupełności wystarcza.
5. **Mieszkaniec przedstawia się** na `#lista-mieszkańców`, a władze dopisują go do [Rejestru Mieszkańców](06-notion-rejestry.md).

## Reaction-role w Carl-bocie

Serce przepływu (krok 3) i zarazem narzędzie do migracji:

| Pole | Wartość |
|---|---|
| Kanał | `#przewodnik` |
| Wiadomość | „Odbierz rolę Mieszkańca" (zob. [Treści na Discord](05-tresci-discord.md#przewodnik--wiadomość-4-odbierz-rolę-reaction-role)) |
| Reakcja | 🌲 → rola **🔵 Mieszkaniec** |
| Tryb | Add and Remove |

> ⚠️ Rola **🤖 Carl-bot** musi stać wyżej niż Mieszkaniec/Gość, inaczej nie nada roli.

**Przy migracji istniejącego serwera** ten sam mechanizm służy do masowego nadania roli: wystaw w `#ogólny` post „Zareaguj ✅, żeby zachować dostęp", podłącz reakcję → `🔵 Mieszkaniec`, a kto nie zareaguje w ciągu doby — nadaj ręcznie. **Najpierw wszyscy dostają Mieszkańca, dopiero potem ograniczasz dostęp na kategoriach** — inaczej ludziom znikną kanały (zob. [Instrukcja wdrożenia → Migracja](07-instrukcja-wdrozenia.md#migracja-istniejącego-serwera)).

## Dlaczego nie pełne „Wprowadzenie"

Discord wymaga do włączenia Onboardingu **min. 7 kanałów domyślnych, w tym min. 5 z prawem `@everyone` Wyświetlanie + Wysyłanie**. To zmusza do otwarcia serwera na pisanie dla wszystkich i rozbija model V3 („pisze tylko Mieszkaniec"). Przy ~44 osobach zysk z Onboardingu jest znikomy, a komplikacja duża — dlatego zostajemy przy Ekran powitalny + Carl-bot + reaction-role.

> 🔮 **Kiedy wrócić do tematu:** gdy serwer wyraźnie urośnie **lub** świadomie zdecydujecie, że dzielnica ma być otwarta (nowi od razu piszą w kanałach społecznościowych). Wtedy pytania Onboardingu „wybierz zainteresowania → odblokuj kategorie" zaczynają mieć sens.

---
**Następny krok:** [🤖 Boty i moderacja →](04-konfiguracja-mee6.md)
