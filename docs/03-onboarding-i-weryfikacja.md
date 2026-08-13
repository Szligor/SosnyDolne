# ✅ Onboarding i weryfikacja

> 🚧 **Stan V3:** pełna ścieżka weryfikacji **Gość → Mieszkaniec** (co dokładnie widzi Gość, jak awansuje) jest **świadomie odłożona do osobnej decyzji**. Poniżej opisany jest realny stan, który wdrażamy teraz: ustawienia Community, ekran powitalny i powitania Carl-bota. Sekcje oznaczone „do ustalenia" dopracujemy później.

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

Powitanie nowej osoby ustawiasz w Carl-bocie (zob. [Boty i moderacja](04-konfiguracja-mee6.md#carl-bot)):

- **Wiadomość powitalna** na `#przewodnik`, np. *„Witaj {user} w Sosnach Dolnych! 🌲 Zacznij od zasad, potem zajrzyj na #ogólny."*
- **Automatyczna rola przy wejściu** — na starcie `⚪ Gość` (docelowy przepływ Gość → Mieszkaniec: do ustalenia).

## Masowe nadanie roli Mieszkaniec (reaction-role)

Discord nie ma masowego przypisania ról. Gdy serwer już działa z ludźmi (albo przy migracji), najprościej użyć **reaction-role Carl-bota**:

1. Wystaw w `#ogólny` post: *„Zareaguj ✅, żeby zachować dostęp do dzielnicy."*
2. Podłącz reakcję ✅ → rola **🔵 Mieszkaniec** (tryb *Add and Remove*).
3. Kto nie zareaguje w ciągu doby — nadaj rolę ręcznie.

> ⚠️ Przy przebudowie serwera **najpierw** upewnij się, że wszyscy obecni mają rolę 🔵 Mieszkaniec, a **dopiero potem** ograniczaj dostęp na kategoriach — inaczej ludziom „znikną" kanały (zob. [Instrukcja wdrożenia → Migracja](07-instrukcja-wdrozenia.md)).

## Do ustalenia (kolejna decyzja)

- Co widzi **Gość** przed weryfikacją i które kanały są dla niego domyślne.
- Jak Gość awansuje na **Mieszkańca** (samodzielna reakcja, akceptacja władz, weryfikacja nicku MC / numeru działki).
- Czy włączać wbudowane **Wprowadzenie (Onboarding)** Discorda z pytaniami o zainteresowania.

---
**Następny krok:** [🤖 Boty i moderacja →](04-konfiguracja-mee6.md)
