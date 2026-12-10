# Ruimte voor Participatie — Projectoverdracht

> Doel van dit document: een volgende ontwikkelaar of AI-agent kan hiermee het project
> **bouwen, onderhouden en uitbreiden** zonder voorkennis. Laatste bijwerking: 2026-12-01.
> Lees ook `docs/ontwerp-lokale-uitbreiding.md` (teamlaag-ontwerp) en
> `docs/testinstructie-teamversie.md` (uitleg voor testers).

---

## 1. Wat is dit, en voor wie

**Ruimte voor Participatie** is een digitale **gesprekshulp (coach-tool)** voor
participatieprofessionals in het Nederlandse lokaal bestuur. Het helpt **anticiperen op
de inbedding van participatie-uitkomsten**: het terugkerende probleem dat participatie
goede opbrengsten oplevert die daarna niet landen in beleid en besluitvorming.

- **Twee rollen:** een **coach/adviseur** (bijv. van het Stedelijk/Municipaal Participatieteam
  Amsterdam) begeleidt een **practitioner** (ambtenaar met een lopend project). De tool wordt
  dóór de coach ingezet mét de practitioner.
- **Géén** tool om participatieprocessen te ontwerpen (die ruimte is verzadigd); het vult het
  bestaande **participatieplan** aan op het punt van inbedding ("de parkeerplek").
- Academische context: onderdeel van een PhD (Jelle van Aanholt, HvA; promotor John Grin, UvA).
  In de ontwerp-/paperwereld heet het concept **participate|anticipate**. Kernmetafoor:
  **inbeddingsruimte** = de mate waarin de regulatieve/discursieve/proces-context — *zoals
  waargenomen door betrokkenen* — ruimte biedt om uitkomsten in te bedden.

**Inhoudelijke bron van de kaarten:** vier praktijkcases, uitgewerkt tot korte verhalen.
De interventies zijn dingen die bekwame professionals écht deden (geen bedachte best practice).

---

## 2. Waar staat het

| | |
|---|---|
| **Live site** | https://zeepier.github.io/inbeddingswerk/ (GitHub Pages, serveert `main`) |
| **GitHub repo** | `Zeepier/inbeddingswerk` |
| **Lokale map** | `C:\Users\jaanhol\OneDrive - HvA\Projects\Github\Prototype Participatie\Prototype 02 - Ruimte voor Participatie\` |
| **Instap** | `index.html` doet een meta-refresh naar `Ruimte_voor_participatie.html` |

**Branches:**
- `main` — wat live staat. Deploy = pushen naar `main`.
- `prototype-v3` — actuele ontwikkelbranch. Staat meestal gelijk aan `main` (fast-forward merge).
- `prototype-v2` — bevroren v2 (ook als tag `prototype-v2`).

**Workflow die tot nu toe is gebruikt:** werk op `prototype-v3`, commit, dan
`git checkout main && git merge prototype-v3 --ff-only && git push origin main`, en
`git push origin prototype-v3`. (Geen PR-flow; directe push.)

---

## 3. Technische opzet in het kort

- **Statische site. Geen build-stap, geen framework, geen npm-dependencies.** Pure
  HTML + CSS + vanilla JS. Alles draait client-side; er is géén server en géén database.
- **Fonts** via Google Fonts: *Cormorant Garamond* (koppen, serif) + *Inter* (body).
- **Lokaal draaien:** elk statisch servertje volstaat (de bestanden laden `content.js` e.d.
  relatief, dus `file://` werkt niet volledig — gebruik http). Voorbeeld met Node:
  een mini static-server op een poort en open `http://localhost:<poort>/Ruimte_voor_participatie.html`.
- **Deploy:** push naar `main` → GitHub Pages. Reken op ~1-2 min + browsercache (zie §9, cache-busting).

### Bestandsoverzicht

| Bestand | Rol |
|---|---|
| `index.html` | Redirect naar de hoofdpagina |
| `Ruimte_voor_participatie.html` | **De hele web-app** (±1700 regels: HTML + alle CSS in `<style>` + alle app-JS inline). Modules, modals, Begrippen, Handleiding, taal NL/EN, teamversie-dialoog. |
| `content.js` | **Basisinhoud (NL)**: de arrays `values`, `tensions`, `interventions`, `cases` + uitleg-comments bovenaan. Dé plek om inhoud te wijzigen. |
| `content_en.js` | Engelse vertalingen (parallelle structuur; UI schakelt met NL/EN). |
| `teamlaag.js` | **Overlay-loader**: legt een `team.json` over de basis heen, en de toegankelijke *Teamversie*-instaphelpers (zie §6). |
| `teameditor.js` | **In-site editor** (laadt bij `?beheer`): formulieren om kaarten toe te voegen/aanpassen/verbergen/koppelen, export/import, printknop. |
| `speelkaarten.html` | **Printbare kaarten** (dubbelzijdig, NL/EN), leest dezelfde teamlaag. |
| `handout_begrippen.html` | Printbare handout met begrippen. |
| `handout_verhalen.html` | Printbare handout met verhalen. |
| `team.json` | Lege basis-overlay (`{}`); een teamkopie vervangt dit door de eigen laag. |
| `team.voorbeeld.json` | Voorbeeld-teamlaag (fictief "Voorbeeldteam") — handig om de overlay te testen. |
| `docs/ontwerp-lokale-uitbreiding.md` | Ontwerp + besluiten van de teamlaag. |
| `docs/testinstructie-teamversie.md` | Niet-technische uitleg voor testers. |
| `docs/mockup-editor.html` | Oudere mockup (historisch). |

---

## 4. Datamodel (`content.js`)

Vier globale arrays. Pagina's lezen deze na laden (eerst basis, dan teamlaag). Actuele aantallen:
**15 waarden, 14 spanningen, 23 interventies, 4 verhalen.**

**Velden per type:**
- **values** (`v1`…): `id, nr, title, group, tensions, desc`
  `group` ∈ `bewoners | gemeente | beide`. `tensions` = ids van spanningen waarin de waarde speelt.
- **tensions** (`t1`…): `id, nr, title, short, body, interventions, cases, values, phase`
  `short` = één zin (kaart-achterkant); `body` = langere tekst (alleen website).
- **interventions** (`i1`…): `id, nr, title, short, when, example, watch, phase, category`
  `category` ∈ `powering | puzzling | mediating` (zie §5 strategieën).
- **cases** (`c1`…): `id, location, title, photo, summary, full, tensions, interventions`
  `photo` = **URL** (geen upload); `full` = alinea's gescheiden door lege regels.

**Id-conventies & nummering:**
- Ids zijn stabiel; hergebruik ze nooit. **Verwijderd en NIET terug te gebruiken:** `i9`, `i15`
  (interventie-ids lopen dus `i1-i8, i10-i14, i16-i25`).
- `nr` = het **vaste kaartnummer** per set (thematische volgorde, bevroren) dat op de speelkaarten
  en in de UI getoond wordt. Losstaand van `id`. Basisnummers verschuiven nooit; teamkaarten
  nummeren erna door.

**Fasen (belangrijk):** `phase` is een **spatie-gescheiden string** die één óf meerdere fasen
kan bevatten, bijv. `'aanloop'` of `'doorloop afloop'`. Fasen: `aanloop` (vóór de interacties),
`doorloop` (tijdens), `afloop` (erna/verwerking). De render toont per fase een badge; het
fasefilter matcht als de fase in de lijst zit; chronologische sortering gebruikt de vroegste fase.

**Koppelingen zijn tweerichtings en deels auto-berekend:** je legt een koppeling aan één kant vast
(bijv. een interventie in `tension.interventions`), de omgekeerde richting (interventie → spanningen)
wordt automatisch afgeleid bij het renderen. Zie `teamlaag.js` (`applyTeamLayer`, stap 6) en de
modal-opbouw in de hoofd-HTML.

> Bovenaan `content.js` staat een uitgebreid **HOE-TE-BEWERKEN**-commentaarblok. Houd dat accuraat.

---

## 5. De UI / web-app (`Ruimte_voor_participatie.html`)

- **Drie inhoudelijke modules** in de bovenbalk (switcher): **Waarden → Spanningen → Interventies**.
  Elke module is een grid van klikbare kaarten; klikken opent een **modal** met gekoppelde kaarten.
- **Verhalen is GEEN module** maar een **onderlegger**: praktijkcases waaraan spanningen en
  interventies gekoppeld zijn. Bereikbaar via een **pill** rechtsboven (naast *Handleiding* en
  *Begrippen*) en via links in de kaarten/modals.
- **Pills rechtsboven:** `? Handleiding`, `B Begrippen`, `V Verhalen`, plus **NL/EN**-schakelaar.
- **Begrippen** = een glossary met **accordion** (uitklapbare termen), gegroepeerd in sets met
  gekleurde accenten + cursieve intro per set, bronnen, en "overpeinzingen". Tekst in de tool
  krijgt automatische links naar het betreffende begrip (eerste vermelding per blok).
- **Modulegrafiek** (in de Handleiding, "Wat is dit?"): Waarden → Spanningen → Interventies →
  **Leervragen** (eindpunt), met de **Verhalen-onderlegger** eronder.
- **Handleiding** = een **60-minuten draaiboek** (Wat is dit? · De kernvraag · Voorbereiding ·
  Opstelling · Draaiboek 60 min · Na het gesprek). Kernvraag als ruggengraat:
  *"Is er voldoende ruimte voor deze participatie?"* De teksten zijn bewust gelijk gehouden aan
  een losse Word-handleiding (die buiten de repo leeft — pas beide bij als je de tekst wijzigt).
- **Filters:** Waarden op perspectief-gevoel (kleur), Spanningen & Interventies op **fase**;
  Interventies ook op **strategie**.
- **Kaart-tellingen** in de switcher worden **automatisch uit de data** gegenereerd.

**Strategieën (interventie-categorieën).** Intern blijven de keys `powering | puzzling | mediating`
(o.a. in `content.js` en CSS). De **getoonde NL-labels** zijn (sinds sep 2026, volgorde omgedraaid):
**Afstemmen** (mediating) · **Verbinden** (puzzling) · **Doorzetten** (powering). Alleen het
label (`categoryLabel` in de HTML) veranderde; de keys niet. Bron: Nederhand, Van der Steen &
Van Twist (2018), *Local Government Studies*, DOI 10.1080/03003930.2018.1546172.

---

## 6. Teamlaag = "lokale branches per team" (kernfeature)

Het idee: er is één **root-versie** (beheerd door Jelle in `content.js`), en teams/professionals
maken een **eigen versie** zonder code of server. Dit is gebouwd als een **overlay**.

### 6.1 Model
`content.js` (basis) + `team.json` (overlay). De overlay (`teamlaag.js → applyTeamLayer`) kan:
- **toevoegen**: eigen waarden/spanningen/interventies + eigen **verhalen** (met koppelingen);
- **verbergen**: basiskaarten weglaten (origineel blijft herleidbaar — dit is "verwijderen");
- **aanpassen**: velden van basiskaarten lokaal wijzigen (met "toon origineel");
- **koppelen**: extra links tussen bestaande kaarten.

Teamkaarten krijgen een **teamprefix-id** (`x-t1`, …) zodat ze nooit botsen met nieuwe basiskaarten,
en een subtiele markering (◆). Het volledige JSON-schema staat in `team.voorbeeld.json` en in
`docs/ontwerp-lokale-uitbreiding.md §4`.

### 6.2 Hoe een versie geladen wordt (`teamlaag.js`, boot)
- `?team=<url>` — laad een `team.json` van een URL;
- `?team=draft` — de werkversie uit `localStorage` (editor);
- geen parameter — `team.json` naast de pagina (leeg in de basis) **óf**, als de browser de
  vlag `rvp-team-actief` heeft, de eigen werkversie uit `localStorage`;
- `?beheer` — opent de **editor** (`teameditor.js`), werkt op de werkversie, en zet `rvp-team-actief`.

`localStorage`-sleutels: `rvp-team-draft` (werkversie), `rvp-team-dirty`, `rvp-team-actief` (opt-in
vlag zodat de eigen versie op de gewone pagina verschijnt terwijl de **publieke basis schoon blijft**
voor gewone bezoekers).

### 6.3 Editor (`teameditor.js`, via `?beheer`)
Formulieren met knoppen **+ Waarde / + Spanning / + Interventie / + Verhaal**, per kaart
*aanpassen/verbergen/koppelen*, **Exporteer teamversie** (download `team.json`), **Importeer…**,
**Printkaarten (PDF)**, **Opnieuw beginnen**, **Beheer sluiten**. Validatie: ids, verweesde
koppelingen, waarschuwing > 15 waarden (blokkeert niet).

### 6.4 Toegankelijke instap (nov 2026, voor niet-technische testers)
Onderaan elke pagina een knop **"Teamversie"** die een **dialoog** opent — zonder URL's of jargon:
- **nog geen versie:** *Nieuwe teamversie beginnen* · *Een opgeslagen versie openen* (kies een
  `team.json`-bestand; wordt **client-side** ingelezen, geen server);
- **actieve versie:** *Kaarten bewerken* · *Opslaan naar bestand* · *Terug naar de basisversie*.
De eigen versie blijft daarna automatisch staan (via `rvp-team-actief`). Zie de functies
`setupTeamDialog()` in de HTML en `teamNieuw/teamOpenBestand/teamOpslaan/teamTerugNaarBasis` in
`teamlaag.js`.

### 6.5 Publiceren/delen
Twee routes (ontwerpdoc §5): **(a)** eigen kopie van de site (op GitHub Pages/intranet) met je
eigen `team.json` ernaast; **(b)** gedeelde site + `?team=<url>` naar een online `team.json`.
Fase 4 (centrale opslag + inloggen, samen bewerken) is bewust **nog niet** gebouwd.

### 6.6 Speelkaarten & handouts t.o.v. de teamlaag
`speelkaarten.html` leest de teamlaag (eigen kaarten meegeprint, verborgen weg, aangepaste teksten).
**`handout_verhalen.html` / `handout_begrippen.html` lezen de teamlaag NOG NIET** (geparkeerd; zie §8).

---

## 7. Distributie via OpenResearch Amsterdam (ORA)

Gewenste richting: de tool beschikbaar maken via **openresearch.amsterdam**. **Belangrijke bevinding
(nov 2026):** ORA is een **publicatieplatform** voor artikelen/collecties/dossiers (CMS Ginger/
Zotonic, accounts per partnerorganisatie, redactie-/goedkeuringsstap). Het **host géén interactieve
web-apps**. Daarom: publiceer op ORA een **artikel/dossier dat naar de (extern gehoste) tool linkt**
(de tool blijft op GitHub Pages o.i.d.). Jelle heeft een ORA-account, dus geen account-traject nodig.
HvA stond niet in de partnerlijst die gevonden werd (Inholland wel) — relevant als accounttoegang
ooit opnieuw geregeld moet worden; contact: openresearch@amsterdam.nl.

**Status testronde:** twee professionals testen de teamversie **individueel** (ieder een eigen
`team.json`), met de toegankelijke instap en `docs/testinstructie-teamversie.md`.

---

## 8. Conventies, valkuilen en openstaande punten

### Valkuilen / must-knows
- **CACHE-BUSTING — bump bij elke deploy die JS wijzigt.** `content.js`, `content_en.js`,
  `teamlaag.js` en `teameditor.js` worden geladen met `?v=<versie>` (nu `?v=261124`) in
  `Ruimte_voor_participatie.html` én `speelkaarten.html`. Zonder bumpen kregen testers een
  **oude `teamlaag.js` bij nieuwe HTML** → o.a. een lege Teamversie-dialoog. **Verhoog de
  `?v`-waarde telkens als je die JS-bestanden wijzigt.** Let op: het `?v` bust alleen de externe
  JS; de **HTML-bestanden zelf cachen los** (browser + CDN), dus na een HTML-wijziging is een
  **hard-refresh** (Ctrl+Shift+R) of incognito nodig om 'm te zien.
- **ENCODING — bewerk de HTML/JS nooit via PowerShell `Get-Content`/`Set-Content`.** Die lezen/
  schrijven standaard als Windows-1252, niet UTF-8, en verminken multibyte-tekens (`—` → `â€"`,
  `×` → `Ã—`) in o.a. `Ruimte_voor_participatie.html` en `speelkaarten.html`. Gebruik de Edit-tool,
  of Node (`fs.readFileSync(f,'utf8')` / `fs.writeFileSync(f, s, 'utf8')`). Controleer na een
  bulk-bewerking op mojibake (`grep -nE "Ã|Â|â€"`).
- **CSS: overlays/dialogen met `display:flex`/`block` altijd een `[hidden]`-guard geven**, bv.
  `.tdlg-overlay[hidden] { display: none; }`. Een author-regel `display:flex` overschrijft de
  browser-standaard `[hidden]{display:none}`, waardoor het element permanent zichtbaar blijft en
  `el.hidden = true` in JS niets doet (dit veroorzaakte de altijd-zichtbare, lege Teamversie-dialoog).
- **Verwijderen = verbergen.** Harde delete van basiskaarten bestaat bewust niet (herleidbaar
  voor onderzoek).
- **Teamkaarten: alleen Nederlands.** De basis-UI is NL/EN; eigen teamkaarten niet vertaald.
- **Foto bij (team)verhaal: via link (URL)**, geen upload (bewuste keuze; upload zou base64 in de
  json betekenen en het bestand opblazen).
- **Fasen zijn multi-value** (spatie-gescheiden) — behandel `phase` altijd als lijst.
- **Strategie-keys vs labels** niet door elkaar halen (zie §5).
- **Git-commit via PowerShell:** een `git commit -m @'…'@` here-string met `?`/quotes brak eerder;
  gebruik liever `git commit -F <bestand>` met het bericht in een bestand.
- **Handleiding-tekst** is bewust gelijk aan een losse Word-handleiding (buiten de repo) — synchroon houden.

### Onderzoeks-/compliance-afspraken
- **Geen voorbeelden uit de testsessies** in de kaartinhoud (test-/sessiemateriaal blijft buiten de tool).
- **Claim-grens:** de tool kán helpen *anticiperen* op inbedding; het kan **niet** aantonen dat
  inbedding daardoor verbetert. Bouw features richting rijkere anticipatie, niet richting
  downstream-effect-claims.
- **Teamlagen zijn waardevolle onderzoeksdata** (welke kaarten voegen adviseurs toe/verbergen ze?) —
  maak vooraf afspraken over inzage en toestemming.
- AI-ondersteuning bij UI/ontwerp is toegestaan mits gedeclareerd (Taylor & Francis-richtlijn); niet
  gebruiken om onderzoeksdata/-beelden te manipuleren.

### Openstaand / geparkeerd
- **Handouts de teamlaag laten meelezen** (vooral `handout_verhalen.html` — de teamlaag ondersteunt
  eigen verhalen). Matige omvang.
- **ORA-artikel** schrijven met link naar de tool.
- **Flyer/PDF (D1)** en **groepsvariant (D2)** — geparkeerd.
- **Uitnodigingstekst casushouder** (schrijft Jelle zelf).
- **Testprint van de duplex-uitlijning** (fysiek).
- **Simone wording-sessie** (A3/A7: waarden vs belangen/normen, alledaagse taal).
- **Fase 4 teamlaag** (centrale opslag + inloggen) alleen als fase 1-3 in de praktijk niet volstaat.

---

## 9. Snel aan de slag (voor de volgende ontwikkelaar/agent)

1. **Inhoud wijzigen:** bewerk `content.js` (en `content_en.js` voor EN). Houd ids/`nr` stabiel.
   Herlaad de site. Tel-/koppelingslogica werkt automatisch.
2. **UI/logica wijzigen:** vrijwel alles zit in `Ruimte_voor_participatie.html` (één bestand).
   Teamlaag-gedrag in `teamlaag.js`, editor in `teameditor.js`, printkaarten in `speelkaarten.html`.
3. **Lokaal testen:** serveer de map via http en open `Ruimte_voor_participatie.html`. Test ook
   `?beheer` (editor) en `?team=team.voorbeeld.json` (overlay). Check de browserconsole op fouten.
4. **Deployen:** commit op `prototype-v3`, **bump `?v=` als JS wijzigde**, merge ff naar `main`,
   push `main` en `prototype-v3`. Controleer live in een **incognitovenster** (omzeilt cache).
5. **Geheugen/achtergrond:** er zijn projectgeheugen-notities (buiten de repo) onder
   `…\.claude\projects\…\memory\` — o.a. `project_inbeddingswerk*.md` met ontwerp, v3-besluiten en
   handoff-context. Niet nodig om te bouwen, wel nuttig voor achtergrond.

---

## 10. Beknopte geschiedenis

- **v1** — papieren prototype: 90-min sessie, 4 stappen, boomvormig canvas + kaartdecks.
- **v2** — canvas eruit (hergebruikt het bestaande participatieplan); webpagina + optionele
  papieren kaarten; vier modules combineerbaar/los. Live sinds medio 2026 (branch/tag `prototype-v2`).
- **v3** (okt-dec 2026, LIVE) — na testrondes: inhoud herzien (15 waarden, t14, i21-i25, i9/i15 eruit),
  perspectief-split verzacht, strategie-labels Afstemmen/Verbinden/Doorzetten, fasen
  aanloop/doorloop/afloop (+ multi-fase), Begrippen-tab, verhalen als onderlegger (3 modules + pill),
  dubbelzijdige **speelkaarten**, **teamlaag** (overlay + editor + toegankelijke instap),
  content_en.js (NL/EN), handouts, cache-busting. Ronde 2-tests (effect i.p.v. bruikbaarheid) lopen.
