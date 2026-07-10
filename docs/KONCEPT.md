# Klaro MK-2 — dokument konceptu (K-02, Rew. E)

Maska lakiernicza z przewijaną folią ochronną wizjera (roll-off) i zasilaniem
dwutrybowym PAPR / sprężone powietrze. Dokument opisuje architekturę,
kluczowe decyzje projektowe wraz z uzasadnieniem, model kosztów, ścieżkę
certyfikacji oraz plan walidacji.

Status: **koncept** — wszystkie parametry to założenia projektowe, nie wyniki badań.

---

## 1. Problem

Lakiernik samochodowy traci widoczność co kilka–kilkanaście minut, bo mgła
lakiernicza (overspray) osiada na wizjerze. Dzisiejsze rozwiązania:

| Rozwiązanie | Jak czyści | Koszt jednego czyszczenia | Wada główna |
|---|---|---|---|
| Zrywki (tear-off) na wizjer | ręcznie, mokrą rękawicą | 3–5 zł | przerwa w natrysku, ryzyko dotknięcia świeżego lakieru |
| Kaptury PAPR (np. 3M Versaflo) | wymiana całego kaptura/osłony | 150–450 zł | koszt i przestój |
| Wycieranie rozpuszczalnikiem | ręcznie | ~0 zł | rysy, smugi, opary, przerwa |

Wspólny mianownik: **czyszczenie wymaga przerwania natrysku**. Przerwa w
połowie elementu to ryzyko nabiegu, chmury pyłu na mokrej powierzchni
i dłuższego czasu cyklu.

## 2. Rozwiązanie

Przenieść mechanizm roll-off znany z gogli motocrossowych (MXGP) na maskę
lakierniczą klasy PAPR:

- przezroczysta folia PET napięta **przed** wizjerem przyjmuje całą mgłę,
- dźwignia pod kciukiem przewija brudny odcinek do szczelnej kasety
  w < 1 s, **bez przerywania natrysku**,
- wizjer właściwy nigdy nie ma kontaktu z farbą.

Koszt czyszczenia spada do ~0,9 zł (jedno przewinięcie), a czyszczenie
przestaje być przerwą w pracy.

## 3. Architektura

### 3.1 Układ folii

```
kaseta podająca ── prowadnice silikonowe ── warga zbierająca ── rolka dozująca ── kaseta odbiorcza
   (3,5 m folii)      (folia 0,4 mm                                (Ø stała,           (szczelna,
                       nad wizjerem)                                napęd)              jednorazowa)
```

- **Folia:** PET 50 µm, szerokość 140 mm (pełna wysokość pola widzenia),
  klasa optyczna 1 wg EN 166, antystatyczna.
  Strona zewnętrzna **bez powłok** — mgła ma osiadać i trzymać się aż do
  zwinięcia. Strona wewnętrzna z powłoką antyprzyczepną — nie klei się do
  wizjera ani do kolejnych zwojów.
- **Kaseta:** 3,5 m folii = 40 przewinięć po 85 mm. Mocowanie bagnetowe,
  wymiana bez narzędzi w < 10 s, bez zdejmowania maski. Zużyta kaseta
  utylizowana jak zrywki (odpad lakierniczy).
- **Warga zbierająca:** silikonowa listwa na wejściu kasety odbiorczej
  zgarnia nadmiar mokrej farby, żeby nie wyciekał z nawoju.

### 3.2 Napęd — dozowanie na rolce, nie na szpuli

Kluczowa różnica względem gogli MX: tam folię ciągnie szpula odbiorcza,
więc skok rośnie wraz ze średnicą nawoju (początek kasety jest marnowany,
koniec bywa za krótki). W MK-2:

- dźwignia zapadkowa (skok ~40°) napędza **rolkę dociskową o stałej
  średnicy** — jak w drukarce; każde pociągnięcie = dokładnie 85 mm,
- szpula odbiorcza dobiera luz przez **sprzęgło cierne** o stałym momencie,
- mechanizm jest dwukierunkowy, a dźwignia przekładana na lewą stronę bez
  narzędzi (kasety zamieniają się miejscami) — obsługa kciukiem ręki,
  która nie trzyma pistoletu.

### 3.3 Kurtyna powietrzna

Nadmiar czystego powietrza (~30 Nl/min z 170–210 Nl/min) wypływa szczeliną
0,8 mm nad wizjerem, tworząc strumień odpychający część mgły zanim osiądzie.
Efekt podwójny: rzadsze przewijanie (dłuższe życie kasety) i omywanie
wizjera od środka (brak parowania).

### 3.4 Zasilanie dwutrybowe

| Tryb | Norma (cel) | Zasilanie | Zastosowanie |
|---|---|---|---|
| PAPR | EN 12941 **TH3** | turbina + Li-Ion 21700, 8–12 h | przygotówka, poza kabiną |
| Wężowy | EN 14594 **3A** | sprężone powietrze 4–6 bar, ≥ 150 Nl/min | kabina lakiernicza |

Jedna część nagłowna, dwie jednostki zasilające. Turbina przy pasie
(masa zdjęta z głowy), szybkozłącze wspólne dla obu trybów.

### 3.5 Elektronika i sygnalizacja

- 3 diody LED na dolnej krawędzi wizjera (widoczne bez zdejmowania maski):
  przepływ powietrza, bateria/zasilanie, zapas folii,
- licznik przewinięć: enkoder magnetyczny na rolce dozującej,
  ostrzeżenie przy ≤ 20 % kasety,
- brak aplikacji/BLE w Rew. E — świadoma redukcja kosztu i ryzyka; złącze
  serwisowe pozwala dodać moduł w przyszłości.

### 3.6 Tryb awaryjny

Zacięcie folii **nie oślepia** — wizjer pod spodem jest czysty. Procedura:
pociągnięcie za narożnik zrywki awaryjnej zdejmuje całą wstęgę jednym
ruchem; praca na samym wizjerze do końca elementu, potem wymiana kasety.

## 4. Kluczowe decyzje i uzasadnienia

| Decyzja | Alternatywa odrzucona | Dlaczego |
|---|---|---|
| Dozowanie na rolce Ø stałej | napęd na szpuli (jak MX) | równy skok 85 mm → przewidywalne 40 przewinięć, brak marnowania folii |
| Folia na zewnątrz wizjera | folia wewnątrz / wymienny wizjer | farba nigdy nie dotyka wizjera; tryb awaryjny za darmo |
| Dźwignia mechaniczna | przewijanie silnikiem | zero energii, działa przy padniętej baterii, tańsze, certyfikacyjnie prostsze |
| Kaseta jednorazowa szczelna | szpule wielorazowe | mokra farba = odpad niebezpieczny; nikt nie będzie mył szpul |
| Dwutrybowość TH3/3A | tylko PAPR albo tylko wąż | lakiernie mają sprężone powietrze w kabinie, ale PAPR poza nią; jeden zakup zamiast dwóch |
| LED w polu widzenia | wyświetlacz przy pasie (jak 3M) | stan systemu bez przerywania pracy i zdejmowania rękawic |
| Bez BLE/aplikacji w MVP | pełna telemetria | koszt, czas certyfikacji; złącze serwisowe zostawia furtkę |

## 5. Dane techniczne (założenia projektowe)

| Parametr | Wartość |
|---|---|
| Masa części nagłownej | 720 g |
| Masa jednostki napędowej (pas, z baterią) | ~980 g |
| Pole widzenia w poziomie | 220° |
| Przepływ (PAPR) | 170–210 Nl/min |
| Kurtyna powietrzna | szczelina 0,8 mm, ~30 Nl/min |
| Hałas | < 65 dB(A) |
| Bateria | Li-Ion 21700, 8–12 h, wymienna, 80 % w 2 h |
| Folia | PET 50 µm × 140 mm, kaseta 3,5 m (40 × 85 mm) |
| Wizjer | poliwęglan, EN 166 B, klasa optyczna 1 |
| Filtry | 2 × A2P3 R, bagnetowe |
| Materiały skorupy | antystatyczne wg EN 1149-5 |
| Cena docelowa | 2 900–3 400 zł |

## 6. Model kosztów eksploatacji

- Cel: **≤ 0,9 zł za przewinięcie** → kaseta (40 przewinięć) ≤ 36 zł
  detalicznie → koszt produkcji kasety **< 12 zł** (do potwierdzenia
  z tłocznią przy serii 10 tys. szt.).
- Punkt odniesienia: zrywka premium 3–5 zł/szt.; osłona/kaptur PAPR
  150–450 zł.
- Przykład (25 czyszczeń/dzień × 21 dni × 12 mies. = 6 300/rok):
  zrywki ~25 200 zł, Klaro ~5 670 zł → **~19 500 zł oszczędności rocznie**,
  zwrot z zakupu maski w ~2 miesiące.

## 7. Ścieżka certyfikacji

1. EN 12941 TH3 (PAPR) — przeciek wewnętrzny ≤ 0,2 %,
2. EN 14594 3A (aparat wężowy),
3. EN 166 (wizjer, klasa optyczna 1, odporność B),
4. EN 1149-5 (antystatyka).

Podwójna certyfikacja TH3 + 3A to dwa pełne cykle badań — wydłuża
harmonogram o ~4 miesiące, ale jest fundamentem pozycjonowania
("jeden kaptur, dwie certyfikacje").

## 8. Ryzyka i sposób weryfikacji

| Ryzyko | Weryfikacja | Plan B |
|---|---|---|
| Sklejanie nawoju mokrą farbą (blokada szpuli) | P1: 500 cykli z farbą wodną i rozpuszczalnikową | przekładka mikroperforowana w nawoju |
| Odblaski od folii pod lampami LED kabiny | P2: pomiar fotometryczny na stanowisku | powłoka antyrefleksyjna od wewnątrz |
| Koszt kasety > 12 zł w produkcji | oferty tłoczni przy 10 tys. szt. | uproszczenie kasety (wspólny korpus L/P) |
| Szczelność TH3 z ruchomą folią przy wizjerze | P2: badanie przecieku wewnętrznego | labirynt uszczelniający na prowadnicach |
| Ergonomia dźwigni w grubych rękawicach | P1/P3: testy z lakiernikami | powiększona łopatka dźwigni |

## 9. Plan rozwoju

| Faza | Zakres | Kryterium wyjścia |
|---|---|---|
| ✅ K-02 Rew. E | architektura, bilans powietrza, model kosztów, ścieżka certyfikacji | ten dokument |
| 🔶 P1 | prototyp mechanizmu (druk 3D): rolka + sprzęgło + kaseta | 500 cykli bez zacięcia, skok 85 ± 3 mm |
| ⬜ P2 | szczelność, hałas, waga, badania przedcertyfikacyjne | przeciek ≤ 0,2 %, < 65 dB(A), zrywka awaryjna działa w rękawicach |
| ⬜ P3 | pilotaż: 10 lakierników × 1 miesiąc | zero powrotów do zrywek, NPS ≥ 50 |

## 10. Historia zmian

- **Rew. E (2026)** — dozowanie przeniesione ze szpuli na rolkę o stałej
  średnicy; dwustronna specyfikacja folii; zrywka awaryjna; dźwignia
  przekładana L/P; licznik przewinięć na enkoderze; sekcja ryzyk i plan
  walidacji P1–P3; kalkulator kosztów na stronie.
- **Rew. D** — koncept bazowy: roll-off 140 mm, kurtyna powietrzna,
  dwutrybowość TH3/3A, LED w polu widzenia.
