# 🤖 Boty i moderacja

Cały potrzebny zestaw jest **darmowy** — **koszt 0 zł**. Płatny MEE6 Pro **nie jest potrzebny** (plan MEE6 został porzucony). Używamy: **Carl-bot** (powitania, role, skróty) + **Ticket Tool** (zgłoszenia) + wbudowany **AutoMod Discorda** + **Statbot** (liczniki).

> ⚠️ Rola każdego bota, który nadaje role (Carl-bot), musi być **wyżej niż Mieszkaniec i Gość** na liście ról — inaczej bot ich nie nada.

## Carl-bot <span class="badge badge-green">darmowy</span>

Dodaj: [carl.gg](https://carl.gg) → *Login* (zaloguj Discordem) → wybierz serwer **Sosny Dolne**. W panelu ustaw trzy rzeczy:

### Powitania (Greeting)
| Ustawienie | Wartość |
|---|---|
| Kanał | `#przewodnik` |
| Wiadomość | `Witaj {user} w Sosnach Dolnych! 🌲 Zacznij od zasad, potem zajrzyj na #ogólny.` |
| Automatyczna rola przy wejściu | `⚪ Gość` |

### Reaction Roles
U Carl-bota **darmowe i bez limitu** (w MEE6 to funkcja płatna). Przydają się do masowego nadania roli 🔵 Mieszkaniec (zob. [Onboarding](03-onboarding-i-weryfikacja.md#masowe-nadanie-roli-mieszkaniec-reaction-role)) i ewentualnego samodzielnego wyboru ról.

### Autoresponder — skróty z linkami
`Carl-bot Dashboard → Autoresponder / Tags`

| Komenda | Odpowiedź |
|---|---|
| `!dzialki` | 🗺️ Rejestr działek + wolne działki: `#nieruchomości`. Interaktywna mapa: `#mapa`. |
| `!panel` | 🌲 Panel Dzielnicy (Notion): [link] — dokumenty, uchwały, rejestry. |
| `!regulamin` | 📋 Zasady dzielnicy znajdziesz w `#przewodnik`. Przeczytaj przed działaniem! |
| `!mapa` | 🗺️ Interaktywna mapa działek i mapa miasta — linki w `#mapa`. |
| `!mieszkancy` | 👥 Rejestr Mieszkańców (Notion): [link] · wizytówki: `#lista-mieszkańców`. |

> 💡 W odpowiedziach można użyć `{user.mention}`, żeby bot pingował osobę używającą komendy.

## Ticket Tool <span class="badge badge-green">darmowy</span>

Carl-bot **nie ma** systemu ticketów. Do kanału `🎫┃zgłoszenia` dodaj darmowy bot **Ticket Tool** ([tickettool.xyz](https://tickettool.xyz)):

1. Dodaj bota na serwer i w jego panelu utwórz **panel ticketów** na kanale `#zgłoszenia` (wiadomość z przyciskiem „Otwórz zgłoszenie").
2. Jako obsługę (support team) ustaw role **Przedstawiciel** i **Reprezentant** — ticket tworzy prywatny kanał widoczny tylko dla zgłaszającego i władz.
3. Mieszkaniec nie potrzebuje prawa pisania w `#zgłoszenia` — kliknięcie przycisku działa mimo blokady, więc kanał zostaje czysty (sam panel + tickety).

## AutoMod Discorda <span class="badge badge-green">wbudowany</span>

Nie potrzebujesz bota do moderacji. *Ustawienia serwera → AutoMod* → włącz gotowe reguły:

- Filtr spamu i powtarzających się wiadomości.
- Blokada wulgaryzmów / słów z własnej listy.
- Ograniczenie masowych wzmianek (`@everyone` spam).
- *(Opcjonalnie)* filtr linków / zaproszeń do innych serwerów.

## Statbot — liczniki „spisu dzielnicy" <span class="badge badge-green">darmowy</span>

Prosty „spis ludności" bez ręcznej pracy — kanały-liczniki, których nazwa aktualizuje się sama. Dodaj **Statbot** ([statbot.net](https://statbot.net)) lub Sapphire i utwórz na samej górze listy kanałów kategorię `📊 SPIS DZIELNICY` z **głosowymi** kanałami-licznikami (zablokowanymi do rozmów):

| Licznik | Co liczy |
|---|---|
| 👥 Mieszkańcy: {liczba} | osoby z rolą 🔵 Mieszkaniec |
| 👋 Goście: {liczba} | osoby z rolą ⚪ Gość |
| 🟢 Online: {liczba} | aktualnie online |

Uprawnienia kategorii `📊 SPIS DZIELNICY`: @everyone — ✅ Wyświetlanie kanału · ❌ Połączenie (to tablica, nie kanał do rozmów). Liczniki liczą **role Discord**, nie wpisy Notion — zero utrzymania.

## Poziomy / XP <span class="badge badge-gray">opcjonalne</span>

Carl-bot nie liczy XP. Jeśli chcesz system poziomów za aktywność, dodaj osobny darmowy bot **Lurkr** lub **Arcane**. Jeśli poziomy nie są priorytetem — pomiń; mniej botów = prościej.

---
**Następny krok:** [📋 Treści na Discord →](05-tresci-discord.md)
