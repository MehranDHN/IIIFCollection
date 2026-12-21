# Fihrist-to-LCSH Reconciliation

Lookup performed: 2026-12-18 against id.loc.gov SKOS JSON records.

## Summary

- Reviewed 1709 `mdhn:Heading` resources: 1659 have an LOC subject-authority ID (`sh*` or `sj*`); 50 have other or local identifiers and are listed separately below.
- 1627 LOC subject IDs matched an existing typed `mdhn:LCSHSubject`; 32 missing terms were added to `lcsh_rdf_subset.ttl`.
- Added `skos:exactMatch` links from all 1659 LOC-subject-linked Fihrist headings to their local LCSH resources, preserving their direct LOC links.
- LOC supplied Wikidata links for 565 concepts: 619 `skos:closeMatch` assertions and 0 `skos:exactMatch` assertions. No Wikidata exact matches were returned; all 619 links added are `skos:closeMatch wd:Q...`.
- 13 LOC records could not be parsed as a SKOS Concept; these existing terms were left intact and no Wikidata links were inferred.

Only explicit Wikidata `skos:exactMatch` and `skos:closeMatch` properties in the LOC JSON were used. Label similarity alone was not treated as an exact authority match.

## LCSH terms added

| LOC subject ID | Fihrist heading | LOC preferred label | Wikidata links from LOC |
|---|---|---|---|
| `sh00007420` | Sufi poetry, Chagatai | Sufi poetry, Chagatai | none |
| `sh2002012045` | Melchites--Prayers and devotions | Prayers and devotions | none |
| `sh2009116122` | Astronomy--India—History | Astronomy--India--History | none |
| `sh85003744` | Almanacks | Almanacs | skos:closeMatch wd:Q171341 |
| `sh85013727` | Bible translations | Bible--Versions | none |
| `sh85018977` | Calligraphy, Islamic | Islamic calligraphy | none |
| `sh85025581` | Church calendar | Church calendar | none |
| `sh85041100` | Education of Princes | Education of princes | none |
| `sh85044272` | Epic literature | Epic literature | none |
| `sh85045106` | Ethics—Iran | Ethics--Iran | none |
| `sh85063599` | Hymnals | Hymns | none |
| `sh85068396` | Islam--Doctrines | Islam--Doctrines | skos:closeMatch wd:Q12818349 |
| `sh85068397` | Education, Islamic | Islamic education | skos:closeMatch wd:Q55610541 |
| `sh85068444` | Futuḥ | Islamic Empire | skos:closeMatch wd:Q1052942, wd:Q131401, wd:Q17995028 |
| `sh85072971` | Koran--Language, style | Qurʼan--Language, style | none |
| `sh85072972` | Qurʼan--Manuscripts | Qurʼan--Manuscripts | none |
| `sh85072973` | Koran--Memorizing | Qurʼan--Memorizing | none |
| `sh85089592` | Names | Names | skos:closeMatch wd:Q82799 |
| `sh85090266` | Natural religion | Natural theology | skos:closeMatch wd:Q1129353 |
| `sh85107299` | Medical prognosis | Prognosis | skos:closeMatch wd:Q592442 |
| `sh85109230` | Afghan language | Pushto language | skos:closeMatch wd:Q58680 |
| `sh85116252` | Ecclesiastical rites and ceremonies | Sacraments | skos:closeMatch wd:Q49703 |
| `sh85120261` | Christian sermons | Sermons | skos:closeMatch wd:Q1250390 |
| `sh85134665` | Christian Theology | Theology | skos:closeMatch wd:Q216545 |
| `sh87002399` | Miscellanea | Miscellanea | none |
| `sh91004187` | Hadith--Hermeneutics | Hadith--Hermeneutics | none |
| `sh92001579` | Arabic language--Inflection--Early works to 1800 | War stories, Arabic | none |
| `sh96011927` | Bible. O.T. | Bible. Old Testament | none |
| `sh97008481` | Manuscripts--Bibliography | Manuscripts--Catalogs | none |
| `sh98006605` | Sudan--History--1821-1881 | Sudan--History--1821-1881 | none |
| `sh99001669` | Authors, Muslim--Biographical dictionaries | Biography--Dictionaries | skos:closeMatch wd:Q1787111 |
| `sj96006229` | Tamerlane, 1336-1405 | Tamerlane, 1336-1405 | none |

## Review notes

- `sh2002012045` has LOC preferred label "Prayers and devotions", also used by existing `sh99001725`. The authority IDs differ, so it was added as a separate term rather than merged by label.
- `sh92001579` is a notable label discrepancy: the Fihrist heading is "Arabic language--Inflection--Early works to 1800", while the current LOC SKOS record labels it "War stories, Arabic". The ID-based link is recorded, but this should be manually reviewed.
- The explicitly referenced `sh99001725` was already present and linked. Its LOC record has a FAST close match, but no Wikidata exact/close match; no Wikidata assertion was added.

## LOC lookup exceptions

| LOC subject ID | Result |
|---|---|
| `sh132602601` | HTTP Error 404: Not Found |
| `sh2008108177` | No SKOS Concept |
| `sh2009025012` | No SKOS Concept |
| `sh2009025072` | No SKOS Concept |
| `sh2009122805` | No SKOS Concept |
| `sh85025117` | No SKOS Concept |
| `sh8508007` | HTTP Error 404: Not Found |
| `sh85112607` | No SKOS Concept |
| `sh85112676` | No SKOS Concept |
| `sh85116671` | No SKOS Concept |
| `sh88000185` | No SKOS Concept |
| `sh93049218` | HTTP Error 404: Not Found |
| `sh96006229` | HTTP Error 404: Not Found |

## Headings without an LOC subject-authority ID

These 50 headings do not have an LOC `/authorities/subjects/` exact match and were not added as `mdhn:LCSHSubject` records.

| Fihrist resource | Label |
|---|---|
| `fihrist:subject_151412918` | An Nabk |
| `fihrist:subject_151447486` | of Sadad/ Sadad (Siria) |
| `fihrist:subject_2001058037` | the city of Taghrit (Tekrit) |
| `fihrist:subject_2006086501` | Convent of Mar Eugenius, commoly called the Dair az-Za'farān |
| `fihrist:subject_84042967` | Zakho- Zākhū (Iraq)- on the Khabur |
| `fihrist:subject_85272750` | Amid- Diyarbakır (Turkey) |
| `fihrist:subject_n2004114871` | Gazarta |
| `fihrist:subject_n2007024725` | Mogul Empire |
| `fihrist:subject_n2007072669` | Ahmadnagar (Kingdom) |
| `fihrist:subject_n2007077899` | Kashmir |
| `fihrist:subject_n2007204421` | Tafsir |
| `fihrist:subject_n50002533` | Shahjahan, Emperor of India, ca. 1592-1666 |
| `fihrist:subject_n50005853` | Mosul |
| `fihrist:subject_n50015000` | Timur, 1336-1405 |
| `fihrist:subject_n50034146` | Humayun, Emperor of Hindustan, 1508-1556 |
| `fihrist:subject_n50038449` | Aurangzeb, Emperor of Hindustan, 1618-1707 |
| `fihrist:subject_n50039100` | ʻAlī ibn Abī Ṭālib, Caliph, ca. 600-661 |
| `fihrist:subject_n50063254` | Nādir Shāh, Shah of Iran, 1688-1747 |
| `fihrist:subject_n79039626` | Tehran (Iran) |
| `fihrist:subject_n79046204` | Qurʼan |
| `fihrist:subject_n79077529` | Delhi (India) |
| `fihrist:subject_n79130881` | Muḥammad, Prophet, d. 632 |
| `fihrist:subject_n80002413` | Akbar, Emperor of Hindustan, 1542-1605 |
| `fihrist:subject_n80025804` | Hyderabad (India) |
| `fihrist:subject_n80066882` | Shīrāz (Iran) |
| `fihrist:subject_n80067544` | Awrangābād (Khujastah Maqām) |
| `fihrist:subject_n81108322` | Herat |
| `fihrist:subject_n82024842` | Genghis Khan, 1162-1227 |
| `fihrist:subject_n82083647` | Iṣfahān (Iran) |
| `fihrist:subject_n82123496` | Ḥātim al-Ṭāʼī |
| `fihrist:subject_n83047451` | Ajmer District (India) |
| `fihrist:subject_n83230024` | Selim I, Sultan of the Turks, 1470-1520 |
| `fihrist:subject_n84143316` | Jahangir, Emperor of Hindustan, 1569-1627 |
| `fihrist:subject_n84226939` | Aḥmad Shāh Durrānī, Amir of Afghanistan, approximately 1723–1772 |
| `fihrist:subject_n84741628` | Local history |
| `fihrist:subject_n85018150` | Golconda (India) |
| `fihrist:subject_n85105600` | Malatya (Turkey) |
| `fihrist:subject_n85388599` | Tonk (Princely State) |
| `fihrist:subject_n86732150` | Persian Folk Tales |
| `fihrist:subject_n86867455` | Nasreddin Hoca (Anecdotes) |
| `fihrist:subject_n88154037` | ʻAlāʼ al-Dīn, Sultan of Delhi, -1315 |
| `fihrist:subject_n88249472` | Darband |
| `fihrist:subject_n89104943` | Bijāpur (Karnataka, India) |
| `fihrist:subject_n89199055` | Mumtaz Mahal, Empress, consort of Shahjahan, Emperor of India, -1631 |
| `fihrist:subject_n89277488` | Akbar Shah |
| `fihrist:subject_no2006083647` | Alqosh |
| `fihrist:subject_no2007105406` | ʻAdī ibn Ḥātim, -approximately 687 |
| `fihrist:subject_no2021044099` | Golconda (Sultanate) |
| `fihrist:subject_sn00048958` | Būṣīrī, Sharaf al-Dīn Muḥammad ibn Saʻīd, 1213?-1296? Hamzīyah fī madḥ Khayr al-Barīyah |
| `fihrist:subject_subject_sh85129652` | Sufi poetry |
