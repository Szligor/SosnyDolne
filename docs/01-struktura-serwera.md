# 📂 Struktura serwera

Serwer Discord **Sosny Dolne** (wersja **V3**, zaprojektowana pod ~44 mieszkańców) to **6 kategorii widocznych** + prywatna kategoria **🔒 WŁADZE** + tablica liczników **📊 SPIS DZIELNICY**. Razem: **15 kanałów tekstowych** (5 typu Forum), **2 głosowe** i **3 kanały-liczniki**.

> 💡 **Legenda typów:** `#` Tekstowy · 📋 Forum (posty z tagami) · 🔊 Głosowy · 📊 Licznik (kanał głosowy tylko do odczytu — nazwa aktualizuje się sama)

> 🎯 Zasada V3: każdy kanał ma realny ruch, zero martwych zakładek. Kanały scalono i uproszczono względem starszej struktury (zob. [Co się zmieniło](#co-się-zmieniło-względem-starej-struktury)).

## 📊 SPIS DZIELNICY

Liczniki na żywo (bot **Statbot**) — tylko do odczytu. Liczą **role Discord**, nie wpisy Notion, więc nie wymagają obsługi.

| Kanał | Typ | Opis |
|---|---|---|
| 👥 Mieszkańcy: {liczba} | 📊 Licznik | Osoby z rolą 🔵 Mieszkaniec |
| 👋 Goście: {liczba} | 📊 Licznik | Osoby z rolą ⚪ Gość |
| 🟢 Online: {liczba} | 📊 Licznik | Aktualnie online na serwerze |

## 🌲 WITAJ W SOSNACH

Tylko do odczytu — pierwsza rzecz, którą widzi nowy mieszkaniec.

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| przewodnik | `#` Tekstowy | <span class="badge badge-red">władze</span> | Opis dzielnicy, mapa, przydatne linki i jak zdobyć rolę — wszystko przypięte w jednym kanale. Kanał zasad Community. |
| ogłoszenia | `#` Tekstowy | <span class="badge badge-red">władze</span> | Oficjalne komunikaty + wydarzenia i zebrania. Kanał aktualizacji Community. |

> 💡 Kanał powitalny nazywa się `🧭┃przewodnik` (a nie `witaj-w-sosnach`), żeby nie dublować nazwy i emotki kategorii `🌲 WITAJ W SOSNACH`.

## 🌳 ŻYCIE DZIELNICY

Codzienne rozmowy — tu jest największy ruch.

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| ogólny | `#` Tekstowy | <span class="badge badge-blue">mieszkańcy</span> | Główny czat dzielnicy. |
| screeny | `#` Tekstowy | <span class="badge badge-blue">mieszkańcy</span> | Zdjęcia z gry: budowy, postępy, momenty. Slowmode 15 s. |
| luźne-rozmowy | `#` Tekstowy | <span class="badge badge-blue">mieszkańcy</span> | Off-topic, memy, pomysły — bez limitów tematycznych. |

## 🏠 MIESZKAŃCY I DZIAŁKI

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| lista-mieszkańców | 📋 Forum | <span class="badge badge-blue">mieszkańcy</span> | Wizytówka: `Nick MC \| Działka nr X \| Czym się zajmuje`. Jeden post na osobę, bez rozmów. |
| nieruchomości | `#` Tekstowy | <span class="badge badge-red">władze</span> | Wolne działki + rejestr właścicieli + link do Notion. |
| mapa | `#` Tekstowy | <span class="badge badge-red">władze</span> | Link do [interaktywnej mapy działek](../mapa/index.html ':ignore') + Rejestr Działek. |
| projekty-budowlane | 📋 Forum | <span class="badge badge-blue">mieszkańcy</span> | Wnioski o pozwolenie na budowę — władza zatwierdza w komentarzu. |
| pytania-i-pomoc | 📋 Forum | <span class="badge badge-blue">mieszkańcy</span> | Pytania o serwer MC, dzielnicę, zasady — mieszkańcy pomagają sobie nawzajem. |

## 🏪 TARGOWISKO

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| handel | 📋 Forum | <span class="badge badge-blue">mieszkańcy</span> | Kupno / sprzedaż / wymiana + lokalne firmy. Format: `Co \| Cena \| Kontakt`. Slowmode 60 s. |
| giełda-pracy | 📋 Forum | <span class="badge badge-blue">mieszkańcy</span> | Oferty i poszukiwania pracy. Format: `Stanowisko \| Wynagrodzenie \| Kontakt`. Slowmode 60 s. |

## 🏛️ RATUSZ

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| głosowania | `#` Tekstowy | <span class="badge badge-red">władze piszą</span> · <span class="badge badge-blue">mieszkańcy głosują</span> | Projekty ustaw + głosowania (ankiety). Flow: dyskusja w `#ogólny` → głosowanie tutaj. Każdy ma 1 głos. |
| zgłoszenia | `#` Tekstowy | <span class="badge badge-gray">tickety</span> | Skargi / wnioski / prośby do władz. Przycisk „Otwórz zgłoszenie" (Ticket Tool) → prywatny kanał z władzami. |

## 🔒 WŁADZE <span class="badge badge-gray">prywatna</span>

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| gabinet | `#` Tekstowy | <span class="badge badge-red">Przedstawiciel + Reprezentant</span> | Dyskusje Rady + protokoły z zebrań. Niewidoczna dla mieszkańców. |

## 🔊 GŁOSOWE

| Kanał | Typ | Kto pisze | Opis |
|---|---|---|---|
| Pogaduchy | 🔊 Głosowy | <span class="badge badge-blue">mieszkańcy</span> | Swobodny kanał: wspólna gra, rozmowy, zabawa. |
| Zebrania | 🔊 Głosowy | <span class="badge badge-red">prowadzi Przedstawiciel</span> | Oficjalne zebrania rady. Wejście otwarte dla mieszkańców (terminy ogłaszane w `#ogłoszenia`); Przedstawiciel może wyciszać. |

## Dlaczego Forum a nie zwykły tekstowy?

Kanały typu **Forum** działają jak Reddit — każdy temat to osobny wątek z tagami. W `#handel` każde ogłoszenie jest oddzielne i można je oznaczyć jako sprzedane; w `#pytania-i-pomoc` można zaznaczyć odpowiedź jako rozwiązaną. To ogromna różnica w porządku w porównaniu do jednego ciągłego czatu.

## Tagi na kanałach Forum

Tagi działają jak filtry — jednym kliknięciem widzisz np. tylko 🏪 otwarte firmy albo ✅ zatwierdzone budowy. Ustawiasz je w *Edytuj kanał → Tagi* (max 20 na kanał).

| Kanał | Tagi |
|---|---|
| handel | 🟢 Sprzedaję · 🔵 Kupuję · 🟡 Wymieniam · 🏪 Sklep/Firma · ✅ Zamknięte |
| giełda-pracy | 💼 Szukam pracownika · 🧑‍🔧 Szukam pracy · 💰 Zlecenie · ✅ Zajęte |
| projekty-budowlane | ⏳ Oczekuje · ✅ Zatwierdzone · ❌ Odrzucone · 🔨 W budowie · 🏁 Ukończone |
| pytania-i-pomoc | ❓ Pytanie · ✅ Rozwiązane · 📢 Ważne |
| lista-mieszkańców | 🏠 Mieszkaniec · 🏪 Handlarz · 🔨 Budowniczy · 🏛️ Polityk |

> 💡 Na `handel`, `giełda-pracy` i `projekty-budowlane` włącz **„Wymagaj tagu przy publikacji"** — post bez tagu się nie utworzy, więc utrzymuje się porządek.

## Slowmode

| Kanał | Spowolnienie | Powód |
|---|---|---|
| handel | 60 sekund | Zapobiega spamowaniu ogłoszeń |
| giełda-pracy | 60 sekund | Zapobiega spamowaniu ofert |
| screeny | 15 sekund | Rozładowuje wysyp zrzutów naraz |
| pozostałe | brak | Swobodna rozmowa |

## Co się zmieniło względem starej struktury

| Akcja | Szczegóły |
|---|---|
| 🔗 → 🌲 | `przydatne-linki` i **mapa** wchłonięte do kanału powitalnego (przypięte) |
| 📅 → 📢 | `wydarzenia` scalone z `ogłoszeniami` |
| 🏠 scalenie | `wolne-działki` + `rejestr-nieruchomości` → jeden `nieruchomości` |
| 🛒 scalenie | `ogłoszenia-handlowe` + `sklepy-w-dzielnicy` → jeden `handel` |
| 🗳️ scalenie | `projekty-ustaw` + `głosowania` → jeden `głosowania` |
| 💡 → 🎮 | `pomysły` scalone z `off-topic` w `luźne-rozmowy` |
| 🔊 cięcie | kanały głosowe zredukowane do 2 (Pogaduchy + Zebrania) |

**Efekt:** mniej martwych zakładek, jaśniejsza nawigacja, czytelniejsze emotki.

---
**Następny krok:** [🎭 Role i uprawnienia →](02-role-i-uprawnienia.md)
