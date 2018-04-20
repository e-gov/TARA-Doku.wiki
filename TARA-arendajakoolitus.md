Koolituse eesmärk on valmistada arendaja ette TARA liidese tegemiseks nii, et:
- TARA saab asutuses kasutusele võetud parimal viisil
- arendus on kiire ja probleemideta
- järgitakse kõiki turvanõudeid

Kestus: 2 x 90 min

#### Sissejuhatus
- Koolituse eesmärk
- Korraldus

PRAKTIKA I: Autentimise läbitegemine näite-klientrakenduses
  - [https://tarademo.herokuapp.com](https://tarademo.herokuapp.com) või [https://tarawelcome.herokuapp.com](https://tarawelcome.herokuapp.com)

#### 1 Autentimisteenus TARA (ülevaade)
- Kellele? (Avaliku sektori asutustele)
- TARA-ga lahendatavad probleemid?
  - siseriikliku kasutaja autentimine e-teenuses
  - välismaalase autentimine e-teenuses (eIDAS)
- TARA kasu
  - erinevad autentimismeetodid (täieneb)
  - välismaalase eIDAS-autentimine

#### 2 TARA kasutuselevõtu protsess
- Sammud
  - Kavandamine, Äriline otsus, Liitumistaotlus, Tehniline liidestamine, Testimine, Toodangus käivitamine
- Arendaja roll ja nõutav kompetents
- TARA dokumentatsioon

#### 3 TARA liidese kavandamine
- e-teenuste valik TARA-ga liidestamiseks
- seos asutuse senise autentimislahendusega
- skoop `eidasonly`

#### 4 Liitumistaotlus (Holger)
- tehnilised andmed, mis tuleb esitada

PRAKTIKA II: Liitumistaotluse koostamine
  - tehniliste parameetrite määramine

#### 5 TARA kasutusvoog
- OpenID Connect ja OAuth 2.0 
- autentimispäring
- tagasipöördumispäring
- identsustõendi päring
- seansi moodustamine

#### 6 TARAs liikuvatest andmetest detailselt
- Autentimispäring

PRAKTIKA III: Autentimispäringu koostamine ja saatmine

- Tagasipöördumispäring
- Identsustõend
  - `profile_attributes` 
  - välismaalase andmed ja nende tähendus

#### 7 TARA liidese turvalisuse tagamine
- OpenID Connect turvamehhanismid
- Salasõna käitlemine
- Võltspäringu vastane kaitse (`state`)
- Identsustõendi kontrollimine
  - allkiri, tõendi väljaandja, adressaat, ajaline kehtivus

#### 8 Liidese programmeerimine
- Arendustöö maht
- Millist teeki või vahendit kasutada?
- Näiterakendusi?
  - https://e-gov.github.o/TARA-Doku/Naited
  - Näiterakenduste koodi lahtivõtmine ja tutvustamine (kuulajate soovil)

#### 9 Liidese testimine

#### 10 Arendaja tagasiside
- Milliseid omadusi TARA-lt veel sooviksite? (diskussioon)
 