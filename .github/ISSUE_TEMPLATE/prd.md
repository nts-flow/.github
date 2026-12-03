---
name: "📄 PRD (feature of website-onderdeel)"
about: "Volledige PRD voor een nieuwe feature, pagina of website-onderdeel, zelfde opbouw als bij Fayora."
title: "PRD-XXX — <Onderwerp>: <wat de klant of bezoeker er straks aan heeft>"
labels: ["prd"]
projects: ["nts-flow/1"]
---

<!--
Titel: PRD-<volgnummer> — <onderwerp>: <resultaat in gewone taal>
Kies daarna rechts een label "thema: …" en zet Priority en Size op het bord.
Haal secties die niet van toepassing zijn weg; laat geen lege kopjes staan.
-->

<Klant> - <Onderdeel> - <één zin: wat deze PRD oplevert>

**Prioriteit:** <Urgent / High / Medium / Low> (omvang <XS / S / M / L / XL>). <Waarom nu?>
**Klant:** <naam klant> (<website, bv. signsofbeauty.nl>)
**Team:** <wie bouwt wat>
**Deadline:** <dd-mm-jjjj of "geen">
**Doelomgeving:** <repo en map, bv. `nts-flow/signsofbeauty-website` → `src/pages/`>
**Afhankelijk van:** <PRD-nummer(s) of "niets">
**Blokkeert:** <wat er niet door kan zonder deze PRD, of "niets">

## 🎯 Feature Overview

**Bron:** <gesprek met de klant, cold call, feedback, eigen idee — met datum>

<Wat is het probleem of de kans, en voor wie? Schrijf het zoals je het de klant zou uitleggen.>

**Wat we willen:** <één of twee zinnen over het eindresultaat>

## 📊 Situatie-analyse

| Wat | Nu | Na PRD-XXX |
| --- | --- | --- |
| <onderdeel> | ❌ <hoe het nu is> | ✅ <hoe het straks is> |

## Scope

1. **<Onderdeel 1>.** <Wat er precies gebouwd of veranderd wordt.>
2. **<Onderdeel 2>.** <…>

## Buiten scope

- <Wat bewust niet in deze PRD zit, en waar het wel komt (eigen PRD, later, nooit).>

## 👤 User Stories

### Essential (MVP)
- Als <bezoeker / klant / eigenaar van de zaak> wil ik <…>, zodat <…>.

### Advanced
- Als <…> wil ik <…>.

## 🏗️ Technical Architecture

### Componenten

```
# Nieuw
src/<pad>/<Bestand>          # <wat het doet>

# Aangepast
src/<pad>/<Bestand>          # <wat er verandert>
```

### Reuse Checklist

- <Welke bestaande componenten, stijlen, sjablonen of scripts hergebruiken we?>
- <Nieuwe dependency, CMS-veld, hostinginstelling of domeinwijziging nodig? Zo nee: zeg "geen".>

## 🔧 Implementation Components

1. **<Stap 1>.** <Concreet: welk bestand, welke component, welke tekst.>
2. **<Stap 2>.** <…>

## 🎨 Design & Content

- **Design:** <link naar Figma / schets / voorbeeldsite, of "volgt de huisstijl van de klant">
- **Teksten en beeld:** <wie levert ze aan (klant of wij) en wanneer>
- **SEO:** <paginatitel, meta-omschrijving, zoekwoorden, redirects — of "n.v.t.">

## 📊 Success Metrics

- <Meetbaar resultaat, bv. "contactformulier verstuurt naar het juiste adres", "Lighthouse-score ≥ 90 op mobiel", "klant keurt goed">

## 🧪 Testing Strategy

- **Handmatig:** <welke pagina's op desktop en telefoon nalopen>
- **Browsers:** Chrome, Safari (iPhone), <…>
- **Checks:** <links, formulieren, laadtijd, toegankelijkheid>

## ✅ Opleveren aan de klant

- [ ] Preview-link gedeeld met de klant
- [ ] Feedback van de klant verwerkt
- [ ] Klant heeft akkoord gegeven
- [ ] Live gezet en gecontroleerd

## 📚 Documentation Requirements

- <README, handleiding voor de klant (bv. hoe pas ik openingstijden aan), of "geen">

## 🔗 Afhankelijkheden

- <PRD-nummer (#issue): wat daaruit nodig is>
