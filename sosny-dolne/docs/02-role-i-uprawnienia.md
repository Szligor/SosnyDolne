# 🎭 Role i uprawnienia

## Hierarchia ról

Role muszą być w tej kolejności na liście (od góry do dołu w Ustawienia → Role):

| Rola | Kolor | Wyświetlaj oddzielnie | Uprawnienia bazowe |
|---|---|---|---|
| 👑 Prezydent | Złoty `#F1C40F` | Tak | Administrator |
| 🟠 Przedstawiciel | Pomarańczowy `#E67E22` | Tak | — |
| 🔵 Mieszkaniec | Niebieski `#3498DB` | Tak | — |
| ⚪ Gość | Szary `#95A5A6` | Nie | — |

> ⚠️ Rola **MEE6** musi być wyżej niż Mieszkaniec i Gość na liście — inaczej bot nie może nadawać tych ról.

Dodatkowo role nagród za aktywność (system XP MEE6) — patrz [Konfiguracja MEE6](04-konfiguracja-mee6.md#levels-xp).

## Jak działają uprawnienia Discorda

| Symbol | Nazwa | Znaczenie |
|---|---|---|
| ✅ | Zezwól | Rola MA to uprawnienie — nadpisuje neutralne i odmowy z niższych ról |
| ❌ | Odmów | Rola NIE MA tego uprawnienia — **odmowa zawsze wygrywa**, nawet jeśli inna rola zezwala |
| ➖ | Neutralne | Brak zmiany — dziedziczy z wyższej roli lub ustawień serwera |

**Złota zasada:** zacznij od `@everyone` ❌, potem dodawaj role z ✅ żeby odblokować. Nigdy odwrotnie.

**Druga zasada:** ustaw uprawnienia na poziomie **kategorii** — kanały wewnątrz dziedziczą automatycznie. Nadpisuj indywidualnie tylko tam, gdzie jeden kanał różni się od reszty kategorii.

> ❌ Nigdy nie nadawaj uprawnień bezpośrednio użytkownikom — zawsze przez role.

## Uprawnienia per kategoria

### 📋 Informacje

| Rola | Wyświetl kanał | Wyślij wiadomość |
|---|---|---|
| @everyone | ✅ | ❌ |
| Mieszkaniec | ➖ | ❌ |
| Przedstawiciel | ➖ | ✅ |
| Prezydent | ➖ | ✅ |

### 💬 Ogólne / 🛒 Handel / 🏛️ Polityka (bazowo)

| Rola | Wyświetl kanał | Wyślij wiadomość |
|---|---|---|
| @everyone | ❌ | ❌ |
| Gość | ❌ | ❌ |
| Mieszkaniec | ✅ | ✅ |

### Nadpisania indywidualne — Polityka

| Kanał | Rola | Wyślij wiadomość |
|---|---|---|
| rada-dzielnicy | Mieszkaniec | ❌ |
| rada-dzielnicy | Prezydent | ✅ |
| głosowania | Mieszkaniec | ❌ |
| głosowania | Przedstawiciel | ✅ |

### Nadpisania indywidualne — Budownictwo

| Kanał | Rola | Wyślij wiadomość |
|---|---|---|
| wolne-działki | Mieszkaniec | ❌ |
| wolne-działki | Prezydent | ✅ |
| rejestr-nieruchomości | Mieszkaniec | ❌ |
| rejestr-nieruchomości | Prezydent | ✅ |
| projekty-budowlane | Mieszkaniec | ✅ (forum) |

### 👥 Mieszkańcy

| Kanał | Rola | Uprawnienie |
|---|---|---|
| pytania-i-pomoc | @everyone | ✅ Wyświetl + Twórz wątki |
| lista-mieszkańców | Mieszkaniec | ✅ Twórz wątki |
| Ogólny głosowy | Mieszkaniec | ✅ Dołącz |
| Zebranie rady (Podium) | Mieszkaniec | ✅ Wyświetl / ❌ Mówca |
| Zebranie rady (Podium) | Prezydent | ✅ Mówca |

## Zaawansowane — kanał AFK i limity

| Ustawienie | Wartość |
|---|---|
| Kanał AFK | 🔈 AFK |
| Limit czasu AFK | 5 minut |
| Limit użytkowników — Zebranie rady | 20 osób |

## Pinezki

| Kanał | Co przypiąć |
|---|---|
| witaj-w-dzielnicy | Wszystkie 4 wiadomości startowe |
| linki-i-zasoby | Wiadomość z linkami |
| wolne-działki | Aktualna lista działek |
| rejestr-nieruchomości | Link do Notion |

---
**Następny krok:** [✅ Onboarding i weryfikacja →](03-onboarding-i-weryfikacja.md)
