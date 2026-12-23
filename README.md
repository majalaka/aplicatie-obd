# OBD Platforma — aplicația de telefon pentru adaptorul Bluetooth (fără ESP32)

Aplicația se conectează **direct prin Bluetooth** la un adaptor ELM327 BLE, de exemplu **KONNWEI KW901** (Bluetooth 5.0). Nu ai nevoie de ESP32 și de nicio altă componentă.

Ai tot ce face Car Scanner la varianta plătită, fără limite:
- date live: oricâte valori pe bord și oricâte pe același grafic;
- toți senzorii mașinii;
- coduri de eroare cu descriere în română, freeze frame și ștergere;
- readiness, VIN, consum, 0-100, înregistrare CSV, PID-uri personalizate și terminal.

Merge pe mașinile pe **CAN** și, prin adaptor, și pe mașinile mai vechi pe **K-line / KWP2000**.

## Ce telefon trebuie

| Telefon | Cum |
|---|---|
| **Android** | Browserul **Chrome**. Merge direct. |
| **iPhone** | Safari nu are Bluetooth pentru pagini web. Instalează browserul gratuit **Bluefy – Web BLE Browser** din App Store și deschide adresa aplicației în el. |

## Cum o pui pe telefon (o singură dată, ~5 minute)

Bluetooth-ul din browser funcționează doar pe o adresă **https://**. Cel mai simplu e să găzduiești aplicația gratuit pe **GitHub Pages**:

1. Fă-ți un cont pe **github.com** (gratuit).
2. Sus-dreapta **+** → **New repository** → nume, de exemplu `obd` → **Public** → **Create repository**.
3. Apasă **uploading an existing file** și trage cele 4 fișiere din folderul acesta: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`. Apoi **Commit changes**.
4. Mergi la **Settings → Pages**. La „Branch” alege **main** și **/ (root)**, apoi **Save**.
5. După 1-2 minute aplicația e la adresa **https://NUMELE-TĂU.github.io/obd/**.
6. Deschide adresa pe telefon în Chrome. Din meniul **⋮** alege **Instalează aplicația** (sau „Adaugă pe ecranul de pornire”). De acum se deschide ca o aplicație normală și **merge și fără internet** în mașină.

> Alternativă fără GitHub: orice găzduire care oferă https, de exemplu Netlify Drop sau Cloudflare Pages: urci folderul și primești o adresă https.

## Folosire

1. Bagă adaptorul în mufa OBD, pune contactul și apasă butonul **ON** de pe KW901.
2. **Nu** împerechea adaptorul din setările Bluetooth ale telefonului. Închide Car Scanner dacă rulează, pentru că adaptorul acceptă o singură conexiune.
3. În aplicație apasă **Conectează Bluetooth** și alege adaptorul din listă. Apare ca „KONNWEI”, „OBDII”, „IOS-Vlink” sau ceva asemănător.
4. Prima conectare durează câteva secunde, cât timp adaptorul caută protocolul mașinii.

**Viteza de citire:** un ELM327 Bluetooth dă cam 10-25 citiri pe secundă pe CAN. Ele se împart între valorile pe care le urmărești, deci cu cât sunt mai puține, cu atât se actualizează mai des. Pe K-line viteza e de ~4-8 citiri pe secundă (limita protocolului).

Dacă vrei doar să încerci interfața, apasă **Demo**. Simulează o mașină.

## Probleme frecvente

| Problemă | Soluție |
|---|---|
| Adaptorul nu apare în listă | E pornit (butonul ON)? E conectat la altă aplicație? Pe Android trebuie pornite **Bluetooth** și **Locația**. |
| „Browserul nu are Bluetooth” | Pe Android folosește Chrome. Pe iPhone folosește Bluefy. Adresa trebuie să înceapă cu https://. |
| „Nu găsesc canalul de date” | Adaptorul nu e BLE. Unele ELM327 ieftine au doar Bluetooth clasic și nu pot fi folosite din browser. KW901 e BLE. |
| „Mașina nu răspunde” | Contactul e pus? Încearcă **Mai mult → Setări → Protocol mașină** manual. |
