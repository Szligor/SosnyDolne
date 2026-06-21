# 📐 Instrukcja wdrożenia — krok po kroku

Pełna ścieżka budowy serwera od zera, podzielona na 5 faz. <span class="badge badge-blue">Discord</span> = aplikacja Discord · <span class="badge badge-red">MEE6</span> = mee6.xyz/dashboard.

## Faza 1 — Tworzenie serwera <span class="badge badge-blue">Discord</span>

1. **Utwórz serwer** — `+` → Utwórz własny → Dla mnie i moich znajomych → nazwa `Sosny Dolne` → wgraj `assets/logo.png` jako ikonę
2. **Aktywuj Community Server** — Ustawienia serwera → Włącz funkcje społeczności → ustaw kanały zgodnie z [Onboarding](03-onboarding-i-weryfikacja.md)
3. **Utwórz role** w kolejności: Prezydent → Przedstawiciel → Mieszkaniec → Gość (szczegóły: [Role i uprawnienia](02-role-i-uprawnienia.md))
4. **Nadaj rolę Prezydenta** użytkownikowi @wydereczka<3

## Faza 2 — Kategorie i kanały <span class="badge badge-blue">Discord</span>

5. Usuń domyślne `#general` i kanał głosowy. Utwórz 6 kategorii: 📋 INFORMACJE, 💬 OGÓLNE, 🛒 HANDEL, 🏛️ POLITYKA, 🏗️ BUDOWNICTWO, 👥 MIESZKAŃCY
6. Utwórz 20 kanałów wewnątrz kategorii — pełna lista z typami w [Struktura serwera](01-struktura-serwera.md)
7. Ustaw uprawnienia — najpierw na poziomie kategorii, potem nadpisania indywidualne z [Role i uprawnienia](02-role-i-uprawnienia.md)

## Faza 3 — Onboarding <span class="badge badge-blue">Discord</span>

8. Onboarding → zakładka **Kanały domyślne** — zaznacz 5 kanałów startowych
9. Onboarding → zakładka **Pytania** — dodaj pytanie o rolę i zainteresowania
10. Onboarding → zakładka **Ekran powitalny** — nagłówek, podtytuł, polecane kanały

Szczegóły: [Onboarding i weryfikacja](03-onboarding-i-weryfikacja.md)

## Faza 4 — MEE6 <span class="badge badge-red">MEE6</span>

11. **Dodaj MEE6** do serwera — autoryzuj wszystkie uprawnienia, ustaw rolę bota wyżej niż Mieszkaniec/Gość
12. **Welcome DM** — wklej treść z [Treści na Discord](05-tresci-discord.md#welcome-dm)
13. **Reaction Roles** — podlinkuj wiadomość 4 z `#witaj-w-dzielnicy`, emoji 🌲 → rola Mieszkaniec
14. **Levels/XP** — stwórz role nagród na Discordzie, potem przypisz w MEE6
15. **Custom Commands** — dodaj 8 komend (`!zasady`, `!dzialki`, `!kontakt`, `!wladze`, `!mapa`, `!sklepy`, `!praca`, `!info`)
16. **Automoderation** — anti-spam, filtr linków dla Gości, lista wulgaryzmów
17. **Scheduled Messages** — cykliczne wiadomości w poniedziałek i piątek
18. **Bot Personalizer** — nazwa `Leśniczy | Sosny Dolne`, avatar = logo, kolor `#2D5A27`
19. **AI Character** — wklej system prompt Leśniczego, aktywuj na `#pytania-i-pomoc` i `#ogólny`
20. **Temporary Voice Channels** — kanał trigger `➕ Utwórz pokój` w kategorii MIESZKAŃCY

Szczegóły: [Konfiguracja MEE6](04-konfiguracja-mee6.md)

## Faza 5 — Wklejanie treści <span class="badge badge-blue">Discord</span>

21. Wklej 4 wiadomości na `#witaj-w-dzielnicy` (kolejność: nagłówek → zasady → mapa kanałów → reaction role)
22. Wklej ogłoszenie inauguracyjne na `#ogłoszenia` *(do napisania)*
23. Uzupełnij `#linki-i-zasoby` linkami do HodowlaRP.pl, głównego Discorda i Notion
24. Uzupełnij `#wolne-działki` prawdziwymi numerami z mapy
25. Przypnij kluczowe wiadomości (lista w [Role i uprawnienia](02-role-i-uprawnienia.md#pinezki))

## Ściągawka — kolejność działania

| Krok | Co | Gdzie |
|---|---|---|
| 1–4 | Serwer, Community, role, Prezydent | Discord |
| 5–7 | Kategorie, kanały, uprawnienia | Discord |
| 8–10 | Onboarding | Discord |
| 11–20 | Cała automatyzacja | MEE6 |
| 21–25 | Treści i pinezki | Discord |

---
**Powrót do:** [🏠 Strona główna](../README.md)
