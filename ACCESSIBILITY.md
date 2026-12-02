# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

https://matejbaracek-source.github.io/osobni-stranka/

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | hotovo | hotovo |
| WAVE (Errors a Contrast Errors) | hotovo | hotovo |
| Test klávesnicí | hotovo | hotovo |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Barva odkazů `#0c81bb` měla na světlém pozadí kontrast 4,08:1, méně než požadovaných 4,5:1. | Kontrola kontrastu | `48eac19eed5076aec0623e4f5fa85e7f349830c2` | 1.4.3 |
| Profilový obrázek neměl rozměry `width` a `height`; doplnil jsem nativní rozměry 986 × 1361 px. | Lighthouse, diagnostika CLS | `4ac8bf3975c2338a1b77547dd0dbfb22bde0927c` | — (diagnostika Lighthouse, mimo WCAG) |
| Obrázek cyklistiky neměl rozměry `width` a `height`; doplnil jsem 3024 × 4032 px. | Lighthouse, diagnostika CLS | `6950ecb1deaca91aeeab70af528a721fea8a872d` | — (diagnostika Lighthouse, mimo WCAG) |
| Obrázek tělocviku neměl rozměry `width` a `height`; doplnil jsem 3024 × 4032 px. | Lighthouse, diagnostika CLS | `ffad82ce0eb8428e18c2f1dec9b44e96ca6b65c1` | — (diagnostika Lighthouse, mimo WCAG) |
| Obrázek Simona neměl rozměry `width` a `height`; doplnil jsem 3024 × 4032 px. | Lighthouse, diagnostika CLS | `7467923e2281838c9d50a7004a233bb31938ae12` | — (diagnostika Lighthouse, mimo WCAG) |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | TODO | TODO |
| prefers-contrast: more | TODO | TODO |
| prefers-reduced-motion: reduce | TODO | TODO |
| prefers-reduced-transparency: reduce | TODO | TODO |
| forced-colors: active | TODO | TODO |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny čtyři obsahové fotografie mají výstižný `alt`; dekorativní obrázky stránka nepoužívá. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není zvukový ani video obsah. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka nenabízí živý zvukový ani video přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Obsah používá nadpisy, orientační prvky, seznamy a tabulku s `caption` a popsanými záhlavími. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML vede od úvodu přes sekce k patičce a zachovává smysl při lineárním čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny nezávisí pouze na tvaru, poloze, barvě ani zvuku. |
| 1.3.4 | Orientation | AA | Splněno | CSS nezamyká orientaci zařízení; rozvržení se přizpůsobuje šířce. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá vstupní pole, u kterých by se určoval účel osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou rozpoznatelné i podtržením a fokus má viditelný obrys; barva není jediným vodítkem. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Textové barvy jsou zvoleny s kontrastem alespoň 4,5:1; odkazy mají kontrast vyšší než 11:1 ve světlém i tmavém schématu. |
| 1.4.4 | Resize Text | AA | Splněno | Text používá relativní velikosti a rozvržení umožňuje zvětšení textu bez oříznutí. |
| 1.4.5 | Images of Text | AA | Splněno | Text je skutečný HTML text; fotografie neobsahují text potřebný k pochopení obsahu. |
| 1.4.10 | Reflow | AA | Splněno | Mobile-first rozvržení, zalamování a pružná mřížka umožňují zobrazení v úzkém viewportu bez vodorovného posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet a tabulky i indikátor fokusu jsou kontrastní; v režimu vynucených barev se používají systémové barvy. |
| 1.4.12 | Text Spacing | AA | Splněno | Obsah nemá pevné výšky; text se může zalamovat díky `overflow-wrap`, takže zvětšené řádkování a rozestupy nevyžadují skrytí textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Najetí ani fokus nezobrazují další obsah; mění se pouze vzhled odkazu či karty. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Navigace i e-mailový odkaz jsou běžné odkazy ovladatelné klávesnicí; fokus je viditelný. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka neobsahuje ovládací prvek, který by zachytil fokus. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje klávesové zkratky tvořené jednotlivými znaky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Automaticky se nepřehrává ani nepohybuje žádný obsah; přechody jsou krátké a respektují `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přeskočí opakovanou hlavičku na `<main>`. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má titulek „Matěj Baráček – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí odkazů v DOM odpovídá pořadí navigace a obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Navigační odkazy pojmenovávají sekce a kontaktní odkaz zobrazuje e-mailovou adresu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jedinou stránku; více způsobů vyhledání stránky v rámci webu se neuplatní. |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce mají výstižné nadpisy a navigace má přístupný název. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` kreslí zřetelný obrys; náhradu zachovává i režim vynucených barev. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička není pevně ani lepivě ukotvená a `scroll-padding` ponechává prostor při skoku na sekci. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotykové ani trajektoriové gesto. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardním uvolněním tlačítka; stránka nepoužívá vlastní akce při stisku. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů odpovídají jejich viditelným textům; navigační štítek je doplněn pomocí `aria-label`. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Funkce se neovládají pohybem zařízení ani gestem. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkci ovládanou přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační a kontaktní odkazy mají minimální výšku 2,75 rem (44 px) a dostatečný odstup. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Obsah neobsahuje úseky v jiném jazyce, které by potřebovaly vlastní atribut `lang`. |
| 3.2.1 | On Focus | A | Splněno | Fokus na odkaz nezpůsobuje změnu kontextu ani automatickou navigaci. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupní ovládací prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Jediná navigace stránky má stálé pořadí a označení. |
| 3.2.4 | Consistent Identification | AA | Splněno | Opakované prvky a navigační odkazy mají konzistentní názvy i vzhled. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje mechanismus nápovědy, který by se opakoval na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formulář ani pole, která by mohla vyvolat chybu vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá vstupní pole vyžadující popisky či instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá formulář s chybami vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce a neodesílá měněná uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nevyžaduje opakované zadávání údajů během jednoho procesu. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje autentizaci ani přihlašovací proces. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity jsou nativní odkazy, navigace, tabulka a sémantické prvky; navigace má přístupný název. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje dynamické stavové zprávy. |
