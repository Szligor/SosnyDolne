# ✅ Onboarding i weryfikacja

## Community Server — ustawienia podstawowe

`Ustawienia serwera → Włącz funkcje społeczności`

| Ustawienie | Wartość |
|---|---|
| Kanał z zasadami | `#witaj-w-dzielnicy` |
| Kanał aktualizacji społeczności | `#ogłoszenia` |
| Kanał powiadomień bezpieczeństwa | `#rada-dzielnicy` |
| Główny język serwera | Polski |
| Weryfikacja e-mail | Włączona |

**Opis serwera:**
```
🌲 Oficjalny serwer dzielnicy Sosny Dolne na serwerze Minecraft HodowlaRP.pl

Zamieszkaj, zbuduj swoją działkę i działaj w naszej społeczności!
Prezydent: @wydereczka | hodowlarp.pl
```

## Sposób dołączania — Złóż wniosek

Wybrana opcja: **Złóż wniosek** (zamiast "Tylko zaproszeni").

| | Tylko zaproszeni | Złóż wniosek ✅ |
|---|---|---|
| Weryfikacja nicku/działki | ❌ | ✅ |
| Skalowalność | ❌ | ✅ |
| Automatyczne pytania | ❌ | ✅ |
| Wymaga ręcznej akceptacji | — | ✅ |

`Ustawienia serwera → Bezpieczeństwo → Wymagania dołączenia → Złóż wniosek`

## Wniosek o dołączenie — pytania

| # | Pytanie | Typ | Cel |
|---|---|---|---|
| 1 | Jaki jest Twój nick na serwerze Minecraft HodowlaRP.pl? | Krótka odpowiedź | Weryfikacja gracza |
| 2 | Czy posiadasz działkę w Sosnach Dolnych? Podaj numer. | Krótka odpowiedź | Weryfikacja w rejestrze działek |
| 3 | W jaki sposób chcesz działać w dzielnicy? | Wybór | Przypisanie roli/kanałów |
| 4 *(opcjonalne)* | Skąd wiesz o Sosnach Dolnych? | Długa odpowiedź | Wiarygodność kandydata |
| 5 *(opcjonalne)* | Czy akceptujesz zasady dzielnicy? | Wybór | Potwierdzenie zapoznania się z zasadami |

## Proces weryfikacji — pełny przepływ

1. **Gracz składa wniosek** — wypełnia pytania, Discord blokuje dostęp do kanałów do akceptacji
2. **Discord powiadamia Prezydenta** — wniosek w `Ustawienia serwera → Wnioski o członkostwo`
3. **Prezydent weryfikuje w Notion** — sprawdza Rejestr Działek, czy podany numer istnieje i jest wolny
4. **Gracz dostaje dostęp** — po akceptacji wchodzi jako rola Gość, bez kanałów
5. **MEE6 wysyła Welcome DM** — instrukcja jak odebrać rolę Mieszkańca
6. **Gracz klika reakcję 🌲** w `#witaj-w-dzielnicy` — MEE6 nadaje rolę Mieszkaniec
7. **Prezydent dodaje wpis do Notion** — Rejestr Mieszkańców + zmiana statusu działki na 🔴 Zajęta
8. **Gracz przedstawia się** na `#lista-mieszkańców`

### Kiedy odrzucić wniosek

| Sytuacja | Powód odrzucenia |
|---|---|
| Brak działki, brak planu zakupu | "Najpierw kup działkę na serwerze HodowlaRP.pl" |
| Nick nie istnieje na serwerze | "Nie znaleźliśmy gracza o tym nicku" |
| Nie zaakceptował zasad | Prośba o ponowne złożenie po zapoznaniu się z zasadami |
| Znany troll/griefer | Odrzucenie bez szczegółowego uzasadnienia |

> 💡 Discord pozwala dodać krótki powód odrzucenia widoczny dla kandydata w DM — zawsze go wpisuj.

## Onboarding — zakładka Kanały domyślne

Zaznacz jako domyślne (widoczne dla każdego nowego):

- ✅ `#witaj-w-dzielnicy`
- ✅ `#ogłoszenia`
- ✅ `#wydarzenia`
- ✅ `#linki-i-zasoby`
- ✅ `#pytania-i-pomoc`

## Onboarding — zakładka Pytania

**Pytanie 1 — "Kim jesteś w Sosnach Dolnych?"** *(wybór jednej odpowiedzi)*

| Odpowiedź | Rola |
|---|---|
| 🏠 Jestem mieszkańcem | Mieszkaniec |
| 👀 Przyszedłem zobaczyć dzielnicę | Gość |
| 🏗️ Chcę kupić działkę | Gość |

**Pytanie 2 — "Czym chcesz się zajmować?"** *(wybór wielu, opcjonalne)*

| Odpowiedź | Odblokowane kanały |
|---|---|
| 🛒 Handel i biznes | kategoria HANDEL |
| 🏗️ Budownictwo i nieruchomości | kategoria BUDOWNICTWO |
| 🏛️ Polityka i zarządzanie | kategoria POLITYKA |
| 💬 Po prostu chcę mieszkać i gadać | #ogólny |

## Onboarding — Ekran powitalny

| Pole | Treść |
|---|---|
| Nagłówek | Witaj w Sosnach Dolnych! 🌲 |
| Podtytuł | Oficjalna dzielnica na serwerze HodowlaRP.pl — zamieszkaj, zbuduj, działaj! |
| Polecane kanały | #witaj-w-dzielnicy, #ogłoszenia, #wolne-działki, #ogólny |

---
**Następny krok:** [⚙️ Konfiguracja MEE6 →](04-konfiguracja-mee6.md)
