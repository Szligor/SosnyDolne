# 🎭 Role i uprawnienia

Dzielnica działa na **czterech rolach**. Prosta drabinka w zupełności wystarcza przy ~44 mieszkańcach — bez dodatkowych ról (Straż, Przedsiębiorca, Inwestor itp.).

## Hierarchia ról

Role muszą być w tej kolejności na liście (Ustawienia → Role, od góry do dołu). **Rola wyżej ma władzę nad rolami niżej** — może je moderować i nadawać.

| Rola | Kolor | Wyświetlaj oddzielnie | Uprawnienia bazowe |
|---|---|---|---|
| 🟡 Reprezentant | Żółty `#FFD700` | Tak | Administrator (najwyższa władza — @wydereczka<3) |
| 🔴 Przedstawiciel | Czerwony `#E74C3C` | Tak | Zarządzanie wiadomościami + Wzmianka @everyone + dostęp do kategorii WŁADZE |
| 🔵 Mieszkaniec | Niebieski `#3498DB` | Tak | Pisanie w kanałach publicznych, wejście na kanały głosowe |
| ⚪ Gość | Szary `#95A5A6` | Nie | Na razie bez zmian — patrz uwaga niżej |

> ⚠️ Rola **🤖 Carl-bot** musi stać **pod Reprezentantem, a nad Mieszkańcem i Gościem** — inaczej bot nie zdoła nadawać tych ról.

**Docelowa kolejność listy ról:**
```
🟡 Reprezentant     ← najwyżej
🤖 Carl-bot         ← nad rolami, które nadaje
🔴 Przedstawiciel
🔵 Mieszkaniec
⚪ Gość
@everyone           ← zawsze na dole (systemowo)
```

> 🚧 **Gość / nowi członkowie — do ustalenia później.** Sposób wpuszczania nowych osób (co widzi Gość i jak przechodzi weryfikację na Mieszkańca) jest w V3 świadomie odłożony do osobnej decyzji (zob. [Onboarding](03-onboarding-i-weryfikacja.md)).

## Jak działają uprawnienia Discorda

| Symbol | Nazwa | Znaczenie |
|---|---|---|
| ✅ | Zezwól | Rola MA to uprawnienie — nadpisuje neutralne i odmowy z niższych ról |
| ❌ | Odmów | Rola NIE MA tego uprawnienia — **odmowa zawsze wygrywa**, nawet jeśli inna rola zezwala |
| ➖ | Neutralne | Brak zmiany — dziedziczy z wyższej roli lub ustawień serwera |

**Złota zasada:** ustawiaj uprawnienia na poziomie **kategorii** — kanały wewnątrz dziedziczą je automatycznie. Nadpisuj indywidualnie tylko tam, gdzie jeden kanał różni się od reszty.

> ❌ Nigdy nie nadawaj uprawnień bezpośrednio użytkownikom — zawsze przez role.
> 💡 Osobom z rolą **Przedstawiciel** nadawaj **też** rolę Mieszkaniec — dzięki temu mają dostęp do kategorii, w których Przedstawiciel nie jest wpisany osobno (ŻYCIE DZIELNICY, TARGOWISKO, GŁOSOWE).

## Macierz uprawnień per kategoria

Legenda: ✅ widzi i pisze · 👁 tylko czyta · 💬 może otworzyć zgłoszenie/post · ❌ nie widzi · ⚙ administrator (wszystko).

| Kategoria / kanał | Mieszkaniec | Przedstawiciel | Reprezentant |
|---|:---:|:---:|:---:|
| **📊 SPIS DZIELNICY** *(liczniki, odczyt)* | 👁 | 👁 | ⚙ |
| **🌲 WITAJ W SOSNACH** — przewodnik · ogłoszenia | 👁 | ✅ | ⚙ |
| **🌳 ŻYCIE DZIELNICY** — ogólny · screeny · luźne-rozmowy | ✅ | ✅ | ⚙ |
| **🏠 MIESZKAŃCY I DZIAŁKI** — lista-mieszkańców | ✅ | ✅ | ⚙ |
| 🗺️ nieruchomości · 🗺️ mapa | 👁 | ✅ | ⚙ |
| 🏗️ projekty-budowlane · ❓ pytania-i-pomoc | ✅ | ✅ | ⚙ |
| **🏪 TARGOWISKO** — handel · giełda-pracy | ✅ | ✅ | ⚙ |
| **🏛️ RATUSZ** — głosowania | 👁 + głos w ankiecie | ✅ tworzy ankiety | ⚙ |
| 🎫 zgłoszenia | 💬 zgłoszenie | ✅ | ⚙ |
| **🔒 WŁADZE** — gabinet | ❌ | ✅ | ⚙ |
| **🔊 GŁOSOWE** — Pogaduchy | ✅ | ✅ | ⚙ |
| 🎙️ Zebrania | 🔊 dołącza | ⚙ prowadzi (wycisza) | ⚙ |

**Dwie proste zasady do zapamiętania:**
1. **Rejestry pisze tylko władza, reszta czyta** — dotyczy `ogłoszenia`, `nieruchomości` i `mapa`.
2. **W `głosowania` mieszkańcy tylko głosują** (reagują na ankiety); ankiety tworzy Przedstawiciel.

> Reprezentant ma uprawnienie **Administrator** — widzi i pisze wszędzie, nie trzeba mu nic ustawiać ręcznie.

## Wyjątki na pojedynczych kanałach

Najpierw zsynchronizuj kanał z kategorią, potem nadpisz te wyjątki (*Edytuj kanał → Uprawnienia*):

| Kanał | Rola | Nadpisanie |
|---|---|---|
| nieruchomości | Mieszkaniec | ❌ Wysyłanie wiadomości (rejestr prowadzi władza) |
| mapa | Mieszkaniec | ❌ Wysyłanie wiadomości (tylko link do mapy + Rejestr Działek) |
| ogłoszenia | @everyone | ❌ Wysyłanie wiadomości · Przedstawiciel ✅ |
| głosowania | Mieszkaniec | ❌ Wysyłanie wiadomości + ✅ Dodawanie reakcji · Przedstawiciel ✅ |
| Zebrania | Przedstawiciel | ✅ Wyciszanie członków (prowadzenie zebrań) |

## Pinezki

| Kanał | Co przypiąć |
|---|---|
| przewodnik | Powitanie, zasady, opis 4 ról, mapa, linki Notion |
| nieruchomości | Aktualna lista wolnych działek + link do Rejestru Działek |
| mapa | Link do interaktywnej mapy działek i mapy miasta |

---
**Następny krok:** [✅ Onboarding i weryfikacja →](03-onboarding-i-weryfikacja.md)
