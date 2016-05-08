Kasutasime optimeerimiseks Google PageSpeed, Pingdom ja Google Chrome'i arendaja tööriistu. Lisaks kasutasime Google Developers andmebaasist erinevaid õpetusi ja juhiseid.

## Algne seisund

### Login (http://lucy-messaging.herokuapp.com/login.html)
PageSpeed hinnangud:
* Mobile - 85/100
* Desktop - 90/100

Lehe laadimiseks kulunud aeg: 690 ms  
Lehe laadimiseks vajalike HTTP päringute arv: 8

Alla laetud elemendid (5):  
1. login.html (660 B, 173 ms (millest 153 ms võtab DNS))  
2. stylelogin.css (848 B, 12 ms)  
3. fb_sdk.js (856 B, 20 ms)  
4. fb_login.js (2.3 kB, 13 ms)  
5. sdk.js (55.7 kB, 90 ms)  

### Pealeht (http://lucy-messaging.herokuapp.com)
PageSpeed hinnangud:
* Mobile - 72/100
* Desktop - 87/100

Lehe laadimiseks kulunud aeg: 269 ms  
Lehe laadimiseks vajalike HTTP päringute arv: 7

Alla laetud elemendid (6):  
1. index.html (3 kB, 179 ms (millest 157 ms võtab DNS))  
2. stylemain.css (7.2 kB, 14 ms)  
3. stylemainsize.css (2.3 kB, 22 ms)  
4. maps.googleapis.com/maps/api/js (23 kB, 29 ms)  
5. websocket.js (11.7 kB, 13 ms)  
6. mainpage.js (2 kB, 30 ms)  


## Optimeerimine
### Login
* Eliminate render-blocking JavaScript and CSS in above-the-fold content (stylelogin.css)

    Ei võtnud kasutusele, sest see tähendaks terve CSS faili või sellest mingi kriitlise osa HMTL dokumenti lisamist, mis läheb vastuollu standardiga.
* Enable compression (fb_login.js)

    Ei võtnud kasutusele, sest Heroku ei oma sisseehitatud võimalusi failide pakkimiseks, vaid ootab, et raamistik ise teeks seda. Spark raamistik aga ei sisalda pakkimise funktsionaalsust. Pakkimine oleks ilmselt võimalik mõne kolmanda osapoole mooduli abil, mis suunaks kõik andmed enda kaudu ja vajadusel pakendaks neid, kuid selline lähenemine ei tundunud meile mõistlik ei töökindluse ega privaatsuse vaatepunktist. Samuti ei annaks see suurt võitu, sest seda faili cache'itakse niikuinii veebilehitsejas efektiivselt, seega transporditakse seda päris harva.
* Leverage browser caching (stylelogin.css, fb_login.js, fb_sdk.js)

    Võtsime kasutusele, nüüd hoitakse neid staatilisi faile veebilehitseja vahemälus kuni 1 nädal. See suurendas PageSpeed skoori 1-2 punkti võrra ja laadimisaega mõnekümne ms võrra (kui ressursid on vahemälus). Samuti vähendas HTTP päringute arvu vastavalt nii palju kui mitu ressurssi vahemälus on.
* Minify JavaScript (fb_login.js)

    Võtsime kasutusele, nüüd saadetakse kliendile minimeeritud versioonid kõikidest js failidest. See suurendas PageSpeed skoori 1 punkti võrra ja laadimisaega paari ms võrra.

### Pealeht
* Eliminate render-blocking JavaScript and CSS in above-the-fold content (Google Mapsi API, stylemain.css ja stylemainsize.css)

    Google Mapsi APIt me parandada ei saa. Ka enda CSS faile ei muutnud, sest see tähendaks terve CSS faili või sellest mingi kriitlise osa HMTL dokumenti lisamist, mis läheb vastuollu standardiga.
* Enable compression (stylemain.css, websocket.js, index.html, stylemainsize.css, mainpage.js)

    Ei võtnud kasutusele, sest Heroku ei oma sisseehitatud võimalusi failide pakkimiseks, vaid ootab, et raamistik ise teeks seda. Spark raamistik aga ei sisalda pakkimise funktsionaalsust. Pakkimine oleks ilmselt võimalik mõne kolmanda osapoole mooduli abil, mis suunaks kõik andmed enda kaudu ja vajadusel pakendaks neid, kuid selline lähenemine ei tundunud meile mõistlik ei töökindluse ega privaatsuse vaatepunktist. Samuti ei annaks see suurt võitu, sest peaaegu kõiki faile cache'itakse niikuinii veebilehitsejas efektiivselt, seega transporditakse neid päris harva.
* Leverage browser caching (stylemain.css, websocket.js, stylemainsize.css, mainpage.js)

    Võtsime kasutusele, nüüd hoitakse neid staatilisi faile veebilehitseja vahemälus kuni 1 nädal. See suurendas PageSpeed skoori 1-2 punkti võrra ja laadimisaega mõnekümne ms võrra (kui ressursid on vahemälus). Samuti vähendas HTTP päringute arvu vastavalt nii palju kui mitu ressurssi vahemälus on.
* Minify CSS (stylemain.css, stylemainsize.css)

    Võtsime kasutusele, nüüd saadetakse kliendile minimeeritud versioonid kõikidest CSS failidest. See suurendas PageSpeed skoori 1 punkti võrra ja laadimisaega mõne ms võrra.
* Minify HTML (index.html)

    Võtsime kasutusele, nüüd saadetakse kliendile minimeeritud versioonid kõikidest HMTL failidest. See suurendas PageSpeed skoori 1 punkti võrra ja laadimisaega mõne ms võrra.

## Pärast optimeerimist

### Login
PageSpeed hinnangud:
* Mobile - 87/100
* Desktop - 92/100

Lehe laadimiseks kulunud aeg (ilma cache'ita): 607 ms  
Lehe laadimiseks vajalike HTTP päringute arv (ilma cache'ita): 8

Alla laetud elemendid (5):  
1. login.html (652 B, 92 ms)  
2. stylelogin_min.css (644 B, 14 ms)  
3. fb_sdk_min.js (533 B, 20 ms)  
4. fb_login_min.js (1.5 kB, 13 ms)  
5. sdk.js (56.3 kB, 91 ms)  

### Pealeht
PageSpeed hinnangud:
* Mobile - 74/100
* Desktop - 90/100

Lehe laadimiseks kulunud aeg (ilma cache'ita): 266 ms  
Lehe laadimiseks vajalike HTTP päringute arv (ilma cache'ita): 7

Alla laetud elemendid (6):  
1. index.html (2.3 kB, 26 ms)  
2. stylemain_min.css (4.3 kB, 13 ms)  
3. stylemainsize_min.css (1.3 kB, 20 ms)  
4. maps.googleapis.com/maps/api/js (23 kB, 31 ms)  
5. websocket_min.js (6 kB, 18 ms)  
6. mainpage_min.js (1.4 kB, 17 ms) 