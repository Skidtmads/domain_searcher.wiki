# Domænesøger.dk

En moderne cross-platform applikation udviklet i Flutter til både **Android** og **Windows**. Appen gør det hurtigt og overskueligt at tjekke tilgængeligheden af `.dk`-domæner i realtid, gemme din søgehistorik i skyen og sætte påmindelser i Google Kalender, når et ønsket domæne er ved at udløbe.

## Funktioner

* **Realtids WHOIS-opslag:** Forbinder direkte til `whois.punktum.dk` via TCP-socket for at hente øjeblikkelig status og udløbsdato for ethvert `.dk`-domæne.
* **Google Kalender-påmindelser:** Tilføj en påmindelse i din Google Kalender med ét klik, sat til 30 dage før et optaget domæne udløber. Understøtter både native Google-login på Android og OAuth-browserflow på Windows.
* **Prissammenligning:** Sammenlign hurtigt oprettelsespriser på tværs af populære udbydere (Simply.com, One.com, Curanet/DanDomain og Namecheap) med direkte links til bestilling.
* **Biometrisk sikkerhed (Android):** Understøtter oplåsning og hurtigt login med telefonens indbyggede fingeraftrykslæser kombineret med krypteret lagring af loginoplysninger i Android Keystore.
* **Synkroniseret søgehistorik:** Alle dine søgninger gemmes automatisk på din brugerprofil via Cloud Firestore, så din historik altid er opdateret på tværs af enheder.
* **Responsivt mørkt design:** Stilrent mørkt tema med understøttelse af både stående og liggende visning (landscape mode) samt indbygget infomenu om domæner og appen.

## Teknologier

* **Framework:** Flutter & Dart
* **Backend & Auth:** Firebase Core, Firebase Authentication, Cloud Firestore
* **API & Netværk:** Google Calendar API (`googleapis`), Google Sign-In, Punktum.dk WHOIS (Port 43)
* **Sikkerhed & Pakker:** `local_auth`, `flutter_secure_storage`, `url_launcher`, `flutter_launcher_icons`

## Kom godt i gang

Hvis du vil køre projektet lokalt:

1. **Klon projektet:**
   ```bash
   git clone [https://github.com/DIT-BRUGERNAVN/domain_searcher.git](https://github.com/DIT-BRUGERNAVN/domain_searcher.git)
   cd domain_searcher
