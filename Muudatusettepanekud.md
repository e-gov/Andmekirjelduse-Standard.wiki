Sellel lehel on koondatud andmekirjelduse standardile esitatud muudatusettepanekud ning nende menetlemise ja rakendamise hetkeseis.

## Muudatusettepaneku esitamine

Uue muudatusettepaneku või veaparanduse esitamine käib [GitHub Issues](https://github.com/e-gov/Andmekirjelduse-Standard/issues) kaudu. Juhend selle toimingu tegemiseks asub [siin](https://github.com/e-gov/Andmekirjelduse-Standard/wiki/Tagasiside-esitamine).


## Menetlemine

Muudatusettepanekute menetlemisel lähtutakse järgmisest töövoost:

1. ettepanek vaadatakse läbi ning vajaduse korral küsitakse täpsustusi;
2. ettepaneku kohta tehakse otsus;
3. heaks kiidetud muudatus viiakse esialgu standardi [mustandversiooni](https://e-gov.github.io/Andmekirjelduse-Standard/draft/);
4. avaldatud muudatus lisatakse [muudatuste ajalukku](CHANGELOG.md) ning kui selle kohta käis vastav Issue, siis see suletakse.

## Staatuste selgitused

| Staatus | Selgitus |
| - | - |
| **Hindamisel** | Ettepanek on hindamise faasis, otsusele pole veel jõutud. |
| **Kinnitatud** | Ettepanek on heaks kiidetud, kuid muudatust ei ole veel standardisse sisse viidud. |
| **Mustandis teostatud** | Muudatus on mustandversioonis tehtud, kuid ei ole veel ametlikus versioonis avaldatud. |
| **Avaldatud [versioon]** | Muudatus on avaldatud välja toodud standardi versioonis. |
| **Edasi lükatud** | Ettepanekut ei rakendata praegu, kuid selle juurde võidakse hiljem tagasi tulla. |
| **Tagasi lükatud** | Ettepanekut otsustati mitte rakendada. |
| **Tühistatud** | Ettepanek võeti tagasi või ei ole enam asjakohane. |

## Otsuste selgitused

| Otsus | Selgitus |
| - | - |
| **Otsustamata** | Ettepaneku kohta ei ole veel sisulist otsust tehtud. |
| **Heaks kiidetud** | Ettepanek rakendatakse kavandatud kujul. |
| **Osaliselt heaks kiidetud** | Ettepanek rakendatakse osaliselt või muudetud kujul. |
| **Edasi lükatud** | Ettepaneku rakendamine jäetakse mõnda järgmisesse arendusetappi või versiooni. |
| **Tagasi lükatud** | Ettepanekut ei rakendata. |
| **Tühistatud** | Ettepanek ei ole enam menetluses. |

Staatus näitab ettepaneku menetlemise etappi. Otsus näitab, millisele sisulisele järeldusele ettepaneku suhtes jõuti.

## Aktiivsed muudatusettepanekud

| ID | Esitatud | Esitaja või allikas | Koht standardis | Muudatusettepanek | Otsus | Staatus | Kavandatud lahendus või teostus | Kavandatud versioon | Viimati uuendatud |
| - | - | - | - | - | - | - | - | - | - |
| ME-2025-007 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "päritolu andmestiku pealkiri", viited ja definitsioon | Täpsustada source vs provenance kasutust. | Otsustamata | Hindamisel | Vajab laiemat arutelu. Täpsustada dcterms:source ja dcterms:provenance kasutamise erinevust ning hinnata atribuudi „päritolu andmestiku pealkiri“ definitsiooni ja viidete vastavust. Standardis muudatusi esialgu ei tehta. | Määramata | 2026-10-20 |
| ME-2025-014 | 2025-03-21 | Karina Kasemaa | 2.2, "levituse identifikaator" | ATV andmevahetuses on andmestiku juurest levituse identifikaator eemaldatud, sest seos andmestikuga tuvastatakse levituse edastamisel. | Osaliselt heaks kiidetud | Mustandis teostatud | Täpsustatud atribuudi definitsiooni, et tegemist on viitega levituse kirjeldusele, ning lisatud sisemine viide peatükile 2.3. Atribuuti esialgu ei eemaldata. Andmestiku ja levituse vahelise seose kirjeldamise ning andmevahetuses kasutatava seose suuna üle on vaja laiemat arutelu. | Järgmine | 2026-10-20 |
| ME-2025-015 | 2025-03-21 | Karina Kasemaa | 2.2, "märksõna URI", "valdkonna URI" | "Küsimus: Milleks seda üldse vaja? Märksõna tuvastaine käib nimetuse kaudu, kuna see on kohustuslik nagunii. Valdkonna puhul sama küsimus." | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-016 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "omanik" | "Seos tuvastatakse registrikoodi alusel?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-017 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "seotud tegevused" | "Lisaks seotud tegevuste kirjelduse ka inglise keeles, juhuks kui kasutaja tahab lisada täpset sõnastust  - automaattõlge ei pruugi olla piisav" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-018 | 2025-04-28 | Ele-Merike Pärtel | 2.3 Andmestiku levituse kirjeldus | "Lisada 1) „Levituse pealkiri“ (=dct_title), praktikas kasutame kohustusliku elemendina 2) „Viide seotud teenuse kirjeldusele“ dcat:accessService – RIHAKEses juba kasutame, tuleb ATVsse ka. " | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-019 | 2025-04-28 | Ele-Merike Pärtel | 2.3 "andmete status" | "EL ametliku tõlke vasted: "täielik, taunitav, töös, tagasi võetud". https://op.europa.eu/en/web/eu-vocabularies/concept-scheme/-/resource?uri=http://publications.europa.eu/resource/authority/distribution-status" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-020 | 2025-02-04 | Ele-Merike Pärtel | 2.3 "avalikustamise kestus" | "Uurida, kas see on õige – EL-il on loend, mille järgi sisestatakse 4 väärtust. https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/planned-availability" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-021 | 2025-03-21 | Karina Kasemaa | 2.3, "kohalduv õigusakt" | "Ettepanek: Palun ühtlustada andmestiku, levituse, teenuse juures selle elemendi kirjeldus. Paljudel tekib küsimus, et kas teenuse juures on see hoopis vabatekst, kuna näites on midagi muud. Levitusel ja teenusel on elemendi nimetus ainsuses – peaks olema mitmuses, kuna saab lisada mitu." | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-022 | 2025-04-28 | Ele-Merike Pärtel | 2.3 "levituse identifikaator" | "Puudub viide, DCAT-is puudub ka ID, aga siin nõutakse levituse URI https://joinup.ec.europa.eu/release/dcat-ap-how-use-identifiers-datasets-and-distributions" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-023 | 2025-04-28 | Ele-Merike Pärtel | 2.5 Andmeteenuse kirjeldus | "Puudu omanik (tuvastatakse saatja järgi). Kas on vaja teenuse katuselementi (mille all on kõik otspunktid?)" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-024 | 2025-03-21 | Karina Kasemaa | 2.5, "e-posti aadress" | Eemaldada | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-025 | 2025-03-21 | Karina Kasemaa | 2.5, "kontaktileht" | Eemaldada | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-026 | 2025-04-28 | Ele-Merike Pärtel | 2.5 "otspunkti kirjeldus" | "Kui üks teenus=üks otspunkt, siis 0..1? alternatiiv: standardis teenuse kirjeldus ja root otspunkt, kus all näidatakse kõik otspunktid" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-027 | 2025-04-28 | Ele-Merike Pärtel | 2.5 "viide otspunktile" | "Kui üks teenus=üks otspunkt, siis 0..1?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-028 | 2025-04-28 | Ele-Merike Pärtel | 2.7 "seotud loendi URI" | "Ei ole kuskilt võtta – kas on vajalik?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-029 | 2025-04-28 | Ele-Merike Pärtel | 2.7 "staatus" | "Ei ole standardis vajalik (ei pea kõigile kasutajatele näitama)" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-030 | 2025-04-28 | Ele-Merike Pärtel | 3.1 "omanik" | "Pigem võiks tuvastada saatva asutuse järgi" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-031 | 2025-04-28 | Ele-Merike Pärtel | 3.1 "seotud sõnastiku nimi" | "Seos tekib läbi terminite, kasutaja sõnastikke omavahel ei seosta. Sellisel kujul peaks eemaldama. Lisaks on sõnastikul UUID, mitte URI" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-032 | 2025-03-21 | Karina Kasemaa | 3.1, "seotud sõnastiku URI" | "Parandada. RIHAKE loob seose automaatselt läbi terminite vahelise seose" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-033 | 2025-03-21 | Karina Kasemaa | 3.2 Andmesõnastiku termini kirjeldus | "Küsimus: Kas termin ise on kohustuslik? Peab olema vähemalt üks termin sõnastikus?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-034 | 2025-04-28 | Ele-Merike Pärtel | 3.2 "seos ärisõnastiku terminiga" | "Kuna sama termin võib olla mitmes ärisõnastikus, siis on vaja siia tuua veel 2 alapunkti: 8.1 seotud ärisõnastik 8.2 seotud ärisõnastiku URI 8.3 seotud termin 8.4 seotud termini URI" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-035 | 2025-04-28 | Ele-Merike Pärtel | 3.3 "omanik" | "Pigem võiks tuvastada saatva asutuse järgi" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-036 | 2025-03-21 | Karina Kasemaa | 3.3 "seotud sõnastiku URI" | "Ei saa Uis valida. Seos tekib automaatselt läbi terminite seoste + seos tekib andmesõnastiku poolt" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-037 | 2025-03-21 | Karina Kasemaa | 3.3 Ärisõnastiku termini kirjeldus | "Küsimus: Kas termin ise on kohustuslik? Peab olema vähemalt üks termin sõnastikus?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-038 | 2025-04-28 | Ele-Merike Pärtel | 3.3 "seotud termin" | "P8 näitab, et seos võib olla mitme terminiga. P 8.1 täpsustab neist ühe termini seost, sealt peaks korduvus olema 1..1?" | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-19 |
| ME-2025-039 | 2025-08-28 | Standardi haldus | 1.3.1 Komponendid ja olemid; 1.3.7 Andmetabel; 1.3.8 Andmeelement; 2.6 Andmebaasi tabeli kirjeldus; 2.7 Andmeelemendi kirjeldus | Selgitada, kas andmetabel peab jääma andmekirjelduse standardis eraldi olemiks või tuleks tabelit käsitleda andmestiku või andmeelemendi tehnilise kirjelduse osana. | Otsustamata | Hindamisel | Täidetakse pärast lahenduse kokkuleppimist | Järgmine | 2026-08-28 |


## Avaldatud muudatusettepanekud

| ID | Esitatud | Esitaja või allikas | Koht standardis | Muudatusettepanek | Otsus | Staatus | Teostus või otsuse põhjendus | Avaldatud versioon |
| - | - | - | - | - | - | - | - | - |
| ME-2025-003 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "andmestiku seos teise andmestikuga" | Võimalusel lisada viide: DC-s on relation | Heaks kiidetud | Mustandis teostatud | Lisatud viide (2.2, atribuut "andmestiku seos teise andmestikuga") | Järgmine |
| ME-2025-006 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "andmete päritolu" | Võimalusel lisada viide: DC-s on source | Heaks kiidetud | Mustandis teostatud | Lisatud viide (2.2, atribuut "andmete päritolu") | Järgmine |
| ME-2025-008 | 2025-03-21 | Karina Kasemaa | 2.2, "päritolu andmestiku URI" | URI muuta UUID kujule, nagu see on ATV-s | Heaks kiidetud | Mustandis teostatud | Muudetud atribuuti (2.2 "päritolu andmestiku URI" -> "päritolu andmestiku UUID") | Järgmine |
| ME-2025-001 | 2025-03-21 | Karina Kasemaa | 2.2, "andmestiku identifikaator", näite veerg | ATVs on GUID asemel UUID kujul. Kas tuleks muuta? | Heaks kiidetud | Mustandis teostatud | Otsustatud asendada atribuudi „andmestiku identifikaator“ näite selgituses „GUID“ sõnaga „UUID“. | Järgmine |
| ME-2025-002 | 2025-03-21 | Karina Kasemaa | 2.2 ja 2.4, "andmete piirdaatumid" | Lisada näide „1993-11/“, et selgitada, et piirdaatumid ei pea olema päeva täpsusega ning lõppdaatum võib puududa. | Heaks kiidetud | Mustandis teostatud | Täiendatud andmestiku (2.2) ja andmestike sarja (2.4) piirdaatumite näiteid kuu täpsusega ja avatud lõpuga ajavahemikuga. Ühtlustatud mõlema atribuudi definitsioonis kuupäevade esitusviisi kirjeldus. | Järgmine |
| ME-2025-004 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "andmesõnastiku nimi" | Kohustuslikkus tekitab andmevahetuses piiranguid | Heaks kiidetud | Mustandis teostatud | Eemaldatud andmestiku kirjeldusest (2.2) atribuut „andmesõnastiku nimi“. Andmesõnastiku nimi on kirjeldatud eraldi andmesõnastiku kirjelduses (3.1). | Järgmine |
| ME-2025-005 | 2025-03-21 | Karina Kasemaa | 2.2, "andmesõnastiku nimi" | ATV andmevahetuses kasutatakse sõnastiku UUID-d, mitte nime. Ettepanek lisada vastav täpsustav märkus, kui nimeatribuut säilib. | Osaliselt heaks kiidetud | Mustandis teostatud | Eemaldatud andmestiku kirjeldusest (2.2) atribuut „andmesõnastiku nimi“. Nimi on kirjeldatud andmesõnastiku enda juures (3.1). Muudatus teostatud koos ettepanekuga ME-2025-004. | Järgmine |
| ME-2025-009 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "kasutusele võtmise kuupäev", määratlus | Kas „elektroonilise pidamise“ algusaeg on kõige õigem väljendus? | Tagasi lükatud | Tagasi lükatud | Otsustati säilitada senine määratlus „Andmestiku elektroonilise pidamise algusaeg“. Standardis muudatusi ei tehta. | - |
| ME-2025-010 | 2025-04-28 | Ele-Merike Pärtel | 2.2 ja 2.4, "kirjelduse muutmiskuupäev" | DCAT-i viide modified tähistab andmestiku enda muutmiskuupäeva, mitte andmekirjelduse muutmiskuupäeva. | Heaks kiidetud | Mustandis teostatud | Parandatud andmestiku (2.2) ja andmestike sarja (2.4) kirjelduse muutmiskuupäeva DCAT-i ja DCAT-AP viited, suunates need kataloogikirje (Catalog Record) muutmiskuupäevale. Lisatud märkus Eesti standardi erisuse kohta: kirjelduse muutmiskuupäeva käsitletakse vastava olemi juures, mitte eraldi kataloogikirje koosseisus. | Järgmine |
| ME-2025-011 | 2025-03-21 | Karina Kasemaa | 2.2, 2.3 ja 2.5, "kohalduv õigusakt" | Ühtlustada andmestiku, levituse ja andmeteenuse juures õigusakti kirjeldus, nimetus ja näited. | Osaliselt heaks kiidetud | Mustandis teostatud | Ühtlustatud atribuudi määratlused ja näited andmestiku, levituse ning andmeteenuse kirjelduses. Näited esitatakse õigusaktide URI-dena. Parandatud andmeteenuse DCAT-AP viide. Atribuudi nimetuses kasutatakse läbivalt ainsust. | Järgmine |
| ME-2025-012 | 2025-04-28 | Ele-Merike Pärtel | 2.2, 2.4 ja 2.5, "kontaktpunkt" | Miks saab kardinaalsuse järgi andmestikul olla mitu kontaktpunkti, kuid sarjal üks? | Heaks kiidetud | Mustandis teostatud | Ühtlustatud kontaktpunkti kardinaalsus kõigis kolmes olemis väärtusele 0..n. Muudetud andmestike sarja (2.4) ja andmeteenuse (2.5) kontaktpunkti kardinaalsust. Parandatud nende atribuutide DCAT-AP viited ning täpsustatud andmeteenuse kontaktpunkti definitsiooni. | Järgmine | 2026-10-20 |
| ME-2025-013 | 2025-04-28 | Ele-Merike Pärtel | 2.2, "kontakti telefoninumber"; kontaktpunkti näited peatükkides 2.2, 2.4 ja 2.5 | Täpsustada telefoninumbri esitusviisi, arvestades vCardi ontoloogiat ja Rootsi DCAT-AP eeskuju: kasutada rahvusvahelist numbrikuju koos riigikoodiga. | Heaks kiidetud | Mustandis teostatud | Täpsustatud telefoninumbri definitsiooni: kasutatakse plussmärgiga rahvusvahelist numbrikuju. Lisatud selgitus vCardi tel:-URI kasutamise kohta, parandatud atribuudi näide ning ühtlustatud kontaktpunktide näited peatükkides 2.2, 2.4 ja 2.5. | Järgmine |