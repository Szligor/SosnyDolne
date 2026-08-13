# 📐 Instrukcja wdrożenia — krok po kroku

Pełna ścieżka budowy serwera V3 **ręcznie, klikając w Discordzie**. **Koszt: 0 zł** · **Czas: ~40 min** · nie trzeba umieć programować. <span class="badge badge-blue">Discord</span> = aplikacja Discord · <span class="badge badge-green">Bot</span> = darmowe boty (Carl-bot / Ticket Tool / Statbot).

## Faza 1 — Serwer i role <span class="badge badge-blue">Discord</span>

1. **Przygotowanie** — bądź właścicielem serwera; włącz *Ustawienia użytkownika → Zaawansowane → Tryb dewelopera*; włącz **Community** (*Ustawienia serwera → Włącz Community*).
2. **Utwórz 4 role** (*Ustawienia serwera → Role*) w kolejności i z kolorami z [Role i uprawnienia](02-role-i-uprawnienia.md):
   - 🟡 **Reprezentant** `#FFD700`, wyróżniona, **Administrator** — dla @wydereczka<3
   - 🔴 **Przedstawiciel** `#E74C3C`, wyróżniona, *Zarządzanie wiadomościami* + *Wzmianka @everyone*
   - 🔵 **Mieszkaniec** `#3498DB`, wyróżniona, bez uprawnień specjalnych
   - ⚪ **Gość** `#95A5A6`, bez wyróżnienia, bez uprawnień
3. **Ustaw kolejność ról:** Reprezentant → (Carl-bot) → Przedstawiciel → Mieszkaniec → Gość.

## Faza 2 — Kategorie i kanały <span class="badge badge-blue">Discord</span>

4. Utwórz kategorie i kanały wg [Struktury serwera](01-struktura-serwera.md): `📊 SPIS DZIELNICY`, `🌲 WITAJ W SOSNACH`, `🌳 ŻYCIE DZIELNICY`, `🏠 MIESZKAŃCY I DZIAŁKI`, `🏪 TARGOWISKO`, `🏛️ RATUSZ`, `🔒 WŁADZE`, `🔊 GŁOSOWE` — razem **15 kanałów tekstowych + 2 głosowe** (+ liczniki w fazie 4).
5. **Kanały Forum** (`lista-mieszkańców`, `handel`, `giełda-pracy`, `projekty-budowlane`, `pytania-i-pomoc`) — przy tworzeniu wybierz typ **Forum**. Kanały głosowe (Pogaduchy, Zebrania) — typ **Głosowy**.
6. **Uprawnienia na kategoriach** wg [macierzy V3](02-role-i-uprawnienia.md#macierz-uprawnień-per-kategoria), potem **wyjątki kanałów** (`nieruchomości`/`mapa`/`ogłoszenia` = odczyt, `głosowania` = reakcje, `Zebrania` = Przedstawiciel wycisza).
7. **Fora:** dodaj [tagi](01-struktura-serwera.md#tagi-na-kanałach-forum), włącz „Wymagaj tagu" na handel/giełda/projekty-budowlane, ustaw wytyczne posta. **Slowmode:** handel/giełda 60 s, screeny 15 s.

## Faza 3 — Ustawienia serwera <span class="badge badge-blue">Discord</span>

8. **Przegląd** — kanał systemowy = `#przewodnik`; powiadomienia „Tylko @wzmianki"; ikona = logo dzielnicy.
9. **Społeczność → Przegląd** — kanał zasad = `#przewodnik`, kanał aktualizacji = `#ogłoszenia`, poziom weryfikacji **Średni** (e-mail), włącz **Insights**.
10. **Ekran powitalny** + **stały link zaproszenia** (nigdy nie wygasa). Szczegóły: [Onboarding](03-onboarding-i-weryfikacja.md).

## Faza 4 — Boty <span class="badge badge-green">Bot</span>

11. **Carl-bot** ([carl.gg](https://carl.gg)) — powitania na `#przewodnik`, auto-rola ⚪ Gość, reaction roles, autoresponder (`!dzialki`, `!panel`, `!regulamin`, `!mapa`, `!mieszkancy`). **Rola Carl-bota pod Reprezentantem, nad Mieszkańcem/Gościem.**
12. **Ticket Tool** ([tickettool.xyz](https://tickettool.xyz)) — panel ticketów na `#zgłoszenia`, support = Przedstawiciel + Reprezentant.
13. **AutoMod Discorda** — spam, słowa, masowe wzmianki (opc. filtr linków).
14. **Statbot** ([statbot.net](https://statbot.net)) — kategoria `📊 SPIS DZIELNICY` z licznikami Mieszkańcy / Goście / Online.

Szczegóły: [Boty i moderacja](04-konfiguracja-mee6.md).

## Faza 5 — Treści i publikacja <span class="badge badge-blue">Discord</span>

15. Wklej na `#przewodnik` 4 wiadomości + podepnij reaction-role w Carl-bocie (zob. [Treści na Discord](05-tresci-discord.md)).
16. Wklej ogłoszenie inauguracyjne na `#ogłoszenia` *(do napisania)*.
17. Uzupełnij `#nieruchomości` listą wolnych działek + linkiem do Rejestru Działek; wklej linki Notion na `#przewodnik`.
18. Opublikuj wiki i mapy na **GitHub Pages** i podepnij linki w `#mapa` (zob. niżej).

## Publikacja wiki + mapy (GitHub Pages)

Interaktywna mapa to plik HTML — żeby mieszkańcy otwierali ją z Discorda, potrzebuje publicznego linku.

1. **Repo:** `github.com/Szligor/SosnyDolne`. Wgraj całą zawartość folderu wiki (`index.html`, `mapa/`, `mapa-miasta/`, `assets/`, `styles.css`, `tokens/` oraz **`mapa/dzialki.json`**).
2. **Włącz Pages:** *Settings → Pages → Deploy from a branch → main / (root)*. Plik `.nojekyll` jest już w repo.
3. **Linki:** wiki `https://szligor.github.io/SosnyDolne/`, mapa działek `…/mapa/index.html`, mapa miasta `…/mapa-miasta/index.html`.

## Ściągawka — kolejność działania

| Krok | Co | Gdzie |
|---|---|---|
| 1–3 | Community, 4 role, kolejność | Discord |
| 4–7 | Kategorie, kanały, uprawnienia, fora, slowmode | Discord |
| 8–10 | Ustawienia serwera, ekran powitalny, zaproszenie | Discord |
| 11–14 | Carl-bot, Ticket Tool, AutoMod, Statbot | Bot |
| 15–18 | Treści, ogłoszenie, publikacja mapy | Discord + GitHub |

## Migracja istniejącego serwera

Gdy serwer **już działa z ludźmi**: **najpierw** nadaj wszystkim rolę 🔵 Mieszkaniec (reaction-role Carl-bota w `#ogólny`), a **dopiero potem** ograniczaj dostęp na kategoriach — inaczej ludziom znikną kanały. Stare kanały archiwizuj (read-only), nie kasuj od razu. Szczegóły: [Onboarding → masowe nadanie roli](03-onboarding-i-weryfikacja.md#masowe-nadanie-roli-mieszkaniec-reaction-role).

---
**Powrót do:** [🏠 Strona główna](../README.md)
