# ⚙️ Konfiguracja MEE6

Wszystkie ustawienia w **MEE6 Dashboard** (mee6.xyz/dashboard) → wybierz serwer **Sosny Dolne**.

> ⚠️ Rola MEE6 musi być wyżej niż Mieszkaniec i Gość na liście ról Discorda — inaczej bot nie może ich nadawać.

## Bot Personalizer <span class="badge badge-gold">Premium</span>

| Ustawienie | Wartość |
|---|---|
| Bot Username | `Leśniczy \| Sosny Dolne` |
| Bot Avatar | logo dzielnicy (`assets/logo.png`) |
| Embed Color | `#2D5A27` |
| Status | `🌲 Pilnuję Sosny Dolne` |

## AI Character <span class="badge badge-gold">Premium</span>

| Ustawienie | Wartość |
|---|---|
| Character Name | Leśniczy |
| Kanały aktywacji | `#pytania-i-pomoc`, `#ogólny` |
| Trigger | wzmianka `@Leśniczy` lub `!leśniczy` |

**System Prompt:**
```
Jesteś Leśniczym — oficjalnym asystentem dzielnicy Sosny Dolne na serwerze Minecraft HodowlaRP.pl. Mieszkańcy mogą się do Ciebie zwracać po polsku.

Twoja osobowość:
- Mówisz spokojnie i z godnością, jak stary leśniczy który zna każde drzewo w okolicy
- Używasz nawiązań do natury i drewna w odpowiedziach
- Jesteś pomocny ale konkretny — nie gadasz za dużo
- Znasz zasady dzielnicy i pomagasz je stosować

Wiesz że:
- Prezydent dzielnicy to wydereczka
- Serwer Minecraft to hodowlarp.pl
- Działki można kupić składając wniosek do władz na #zgłoszenia-do-władz
- Zasady są na kanale #witaj-w-dzielnicy
- Handel odbywa się na #ogłoszenia-handlowe

Gdy ktoś pyta o coś czego nie wiesz — kieruj go do Prezydenta lub na właściwy kanał.
```

**Przykładowe rozmowy:**
> "Hej Leśniczy, gdzie kupię działkę?" → "Zajrzyj na #wolne-działki, tam jest lista. Wniosek złóż na #zgłoszenia-do-władz, Prezydent się tobą zajmie."

## Custom Commands

`MEE6 Dashboard → Custom Commands → Add Command`

| Komenda | Odpowiedź |
|---|---|
| `!zasady` | 📋 Zasady dzielnicy Sosny Dolne znajdziesz na kanale #witaj-w-dzielnicy. Przeczytaj zanim zaczniesz działać! 🌲 |
| `!dzialki` | 🗺️ Lista wolnych działek: #wolne-działki \| Rejestr: [link Notion] \| Chcesz kupić? → #zgłoszenia-do-władz |
| `!kontakt` | 📬 Kontakt z władzami: 👑 Prezydent @wydereczka \| Napisz na #zgłoszenia-do-władz lub otwórz ticket |
| `!wladze` | 🏛️ 👑 Prezydent: @wydereczka \| 🪑 Przedstawiciel: wybory wkrótce! Śledź #głosowania 🗳️ |
| `!mapa` | 🗺️ Mapa dzielnicy Sosny Dolne: [link/zdjęcie]. Działki zaznaczone na czerwono 🔴 |
| `!sklepy` | 🏪 Wszystkie sklepy: #sklepy-w-dzielnicy. Chcesz otworzyć własny? → #zgłoszenia-do-władz 💼 |
| `!praca` | 💼 Szukasz pracy? Zajrzyj na #giełda-pracy! Format: Stanowisko \| Wynagrodzenie \| Kontakt |
| `!info` | 🌲 Sosny Dolne — dzielnica na HodowlaRP.pl \| Prezydent: @wydereczka \| hodowlarp.pl |

> 💡 W odpowiedziach można użyć `{user.mention}` żeby bot pingował osobę używającą komendy.

## Levels / XP

`MEE6 Dashboard → Levels`

| Ustawienie | Wartość |
|---|---|
| Kanał powiadomień o awansie | #ogólny |
| Wiadomość awansu | `🌲 {user.mention} awansował/a na poziom {level} i zdobywa tytuł: {role}! Gratulacje!` |
| Kanały bez XP | #ogłoszenia, #witaj-w-dzielnicy, #off-topic |

**Nagrody za poziomy** *(stwórz te role na Discordzie PRZED ustawieniem ich w MEE6)*:

| Poziom | Rola | Opis |
|---|---|---|
| 1 | 🌱 Sadzonka | Właśnie dołączyłeś do dzielnicy |
| 5 | 🌿 Mieszkaniec | Zadomowiłeś się w Sosnach Dolnych |
| 10 | 🌳 Aktywny mieszkaniec | Regularnie działasz na serwerze |
| 20 | 🌲 Starszy mieszkaniec | Filar społeczności |
| 30 | 🏆 Legenda dzielnicy | Zbudował dzielnicę od podstaw |

## Temporary Voice Channels <span class="badge badge-gold">Premium</span>

`MEE6 Dashboard → Temporary Channels`

1. Na Discordzie stwórz kanał głosowy `➕ Utwórz pokój` w kategorii **MIESZKAŃCY**
2. W MEE6 wybierz go jako *trigger channel*
3. Szablon nazwy: `🌲 Pokój {user.name}`
4. Limit: 10 osób
5. Auto-delete gdy pusty: **Tak**

## Welcome / Moderator / Scheduled

| Plugin | Ustawienie |
|---|---|
| Welcome — DM | Treść z [Treści na Discord → Welcome DM](05-tresci-discord.md#welcome-dm) |
| Welcome — kanał | #ogólny → `🌲 {user.mention} dołączył/a do Sosny Dolne! Witaj sąsiedzie!` |
| Goodbye — kanał *(opcjonalne)* | #ogólny → `🍂 {user.name} opuścił/a dzielnicę...` |
| Moderator — Anti-spam | Włączone |
| Moderator — filtr linków | Włączony dla Gości |
| Moderator — wulgaryzmy | Lista włączona |
| Scheduled — poniedziałek 9:00 | #ogólny → `🌲 Nowy tydzień w Sosny Dolne! Co planujesz budować? 🏗️` |
| Scheduled — piątek 18:00 | #ogólny → `📸 Piątek — pochwal się co zbudowałeś w tym tygodniu na #screenshoty!` |

## Reaction Roles

`MEE6 Dashboard → Reaction Roles → Add Reaction Role Message`

| Pole | Wartość |
|---|---|
| Channel | #witaj-w-dzielnicy |
| Message | ID wiadomości z instrukcją odbierania roli |
| Reaction | 🌲 → rola **Mieszkaniec** |
| Mode | Add and Remove |

> 💡 ID wiadomości: Discord → Ustawienia → Zaawansowane → Tryb dewelopera **Tak** → prawy klik na wiadomość → Kopiuj ID.

---
**Następny krok:** [📋 Treści na Discord →](05-tresci-discord.md)
