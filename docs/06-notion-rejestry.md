# 🌲 Rejestry Notion

## Linki

| Strona | Link |
|---|---|
| 🌲 Panel Dzielnicy | [app.notion.com/p/37fcbc8f2039818db9b6ee03d0695cef](https://app.notion.com/p/37fcbc8f2039818db9b6ee03d0695cef) |
| 👥 Rejestr Mieszkańców | [app.notion.com/p/b2b55ec66b5d4709baf0b246cc73a2a7](https://app.notion.com/p/b2b55ec66b5d4709baf0b246cc73a2a7) |
| 🗺️ Rejestr Działek | [app.notion.com/p/78fe98a27d194009a59d0664c4bc0203](https://app.notion.com/p/78fe98a27d194009a59d0664c4bc0203) |

> 💡 Wklej te linki na kanały `#linki-i-zasoby` i `#rejestr-nieruchomości`.

## Rejestr Mieszkańców — kolumny

| Kolumna | Typ | Opis |
|---|---|---|
| Nick Minecraft | Tytuł | Nazwa gracza na MC |
| Discord Tag | Tekst | Tag Discord gracza |
| Status | Select | ✅ Aktywny · 💤 Nieaktywny · 🚪 Były mieszkaniec · 👀 Gość |
| Rola DC | Select | 👑 Prezydent · 🟠 Przedstawiciel · 🔵 Mieszkaniec · ⚪ Gość |
| Numer działki | Tekst | Która działka należy do gracza |
| Zawód / Działalność | Tekst | Czym zajmuje się w dzielnicy |
| Data dołączenia | Data | Kiedy dołączył |
| Wkład w dzielnicę | Tekst | Opis wkładu w rozwój |
| Notatki władz | Tekst | Prywatne — tylko dla Prezydenta |

**Stan:** 1 wpis — @wydereczka<3 (Prezydent).

## Rejestr Działek — kolumny

| Kolumna | Typ | Opis |
|---|---|---|
| Numer działki | Tytuł | Działka #01, #02... |
| Status | Select | 🟢 Wolna · 🔴 Zajęta · 🟡 Zarezerwowana · 🔧 W budowie |
| Właściciel | Tekst | Nick Minecraft właściciela |
| Discord | Tekst | Tag Discord właściciela |
| Lokalizacja | Tekst | Opis położenia na mapie |
| Typ zabudowy | Select | 🏠 Mieszkalna · 🏪 Handlowa · 🏭 Przemysłowa · 🌳 Zielona · 🏛️ Publiczna |
| Powierzchnia | Liczba | W blokach Minecraft |
| Cena zakupu | Liczba | W walucie serwera ($) |
| Data zakupu | Data | Kiedy kupiona |
| Notatki | Tekst | Dodatkowe uwagi władz |

**Stan:** 7 działek — 5 wolnych, 1 zajęta (Prezydent, #01), 1 zarezerwowana publicznie (#07).

> 🚧 **Do zrobienia:** uzupełnić prawdziwe numery działek i lokalizacje zgodnie z mapą dzielnicy — obecne dane są przykładowe.

## Widoki do dodania ręcznie

Tworzenie widoków typu Tablica/Kanban przez automatyzację czasami się nie udaje — dodaj je ręcznie w Notion:

1. W **Rejestrze Działek** → `+ Dodaj widok` → **Tablica** → grupuj wg **Status**
2. W **Rejestrze Mieszkańców** → `+ Dodaj widok` → **Galeria**

## Notatki techniczne — workflow Notion MCP

Dla osób kontynuujących rozwój projektu przez Notion API/MCP:

1. Utwórz stronę nadrzędną (`notion-create-pages` z tytułem + treścią markdown)
2. Utwórz bazy danych jako dzieci strony (`notion-create-database` z `parent: {page_id}`)
3. Dodawaj rekordy przez `notion-create-pages` z `parent: {data_source_id}` *(nie `database_id`)*
4. Pola dat wymagają `'date:NazwaPola:start': 'YYYY-MM-DD'` i `'date:NazwaPola:is_datetime': 0`
5. Pola SELECT używają składni `SELECT('etykieta':kolor)` w schemacie
6. Widoki tablicowe (Kanban) przez API mogą się nie udać (timeout) — dodawaj je ręcznie w UI

---
**Następny krok:** [📐 Instrukcja wdrożenia →](07-instrukcja-wdrozenia.md)
