# ki-tg.ch online stellen: GitHub Pages + Hostpoint

Kosten: Hosting gratis (GitHub Pages, öffentliches Repo). Bezahlt wird nur die Domain, pro Jahr. Aktuellen Preis beim Anbieter prüfen, z.B. [Infomaniak .ch-Preise](https://www.infomaniak.com/de/domains/preise/ch).

## 1. Platzhalter ersetzen (vor dem Livegang)
In `index.html` suchen und ersetzen:
- E-Mail `raul.ancora.antonio@gmail.com` prüfen (falls falsch: überall ersetzen)
- `WEB3FORMS_KEY` → dein Access Key (siehe 1a)
- `STRASSE UND NR. EINSETZEN`, `PLZ ORT EINSETZEN` → deine Adresse (Impressum, Pflicht nach Art. 3 Abs. 1 lit. s UWG)

## 1a. Kontaktformular einrichten (einmalig, 1 Minute, gratis, kein Konto)
1. Auf [web3forms.com](https://web3forms.com) die Adresse `raul.ancora.antonio+Anfragenzuschule@gmail.com` eingeben und «Create Access Key» klicken.
2. Der Access Key kommt per Mail (eine lange Zeichenkette). An Claude schicken oder in `index.html` `WEB3FORMS_KEY` damit ersetzen.
3. Nach dem Livegang eine Testanfrage senden.

Der Key ist öffentlich im Seitencode sichtbar, das ist bei Web3Forms so vorgesehen: Anfragen gehen trotzdem nur an deine Adresse. Gratisplan laut Web3Forms: 250 Anfragen ([Vergleich](https://web3forms.com/alternatives/formspree-alternative)). API: [docs.web3forms.com](https://docs.web3forms.com/getting-started/api-reference)

## 2. GitHub Pages einschalten
1. Repo → **Settings → Pages**
2. *Source*: **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → Save
3. Nach 1–2 Minuten läuft die Seite unter `https://babraul.github.io/ki-ohne-angst/`

## 3. Domain: ki-tg.ch bei Hostpoint (gekauft)
Die Datei `CNAME` mit `ki-tg.ch` liegt schon im Repo.

## 4. DNS bei Hostpoint eintragen
1. Im [Hostpoint Control Panel](https://admin.hostpoint.ch) einloggen → Domains → **ki-tg.ch** → DNS-Einstellungen (Zonen-Editor). Die genauen Menünamen können abweichen.
2. Bestehende A- und AAAA-Einträge für die Domain selbst (`@` oder leer) und für `www` löschen. Hostpoint setzt dort oft eine Parkseite.
3. Neu eintragen:

| Typ | Name | Wert |
|---|---|---|
| A | @ (leer) | 185.199.108.153 |
| A | @ (leer) | 185.199.109.153 |
| A | @ (leer) | 185.199.110.153 |
| A | @ (leer) | 185.199.111.153 |
| AAAA | @ (leer) | 2606:50c0:8000::153 |
| AAAA | @ (leer) | 2606:50c0:8001::153 |
| AAAA | @ (leer) | 2606:50c0:8002::153 |
| AAAA | @ (leer) | 2606:50c0:8003::153 |
| CNAME | www | babraul.github.io. |

Quelle: [GitHub Docs, Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

Falls Hostpoint beim Speichern meckert, dass die Domain eine Weiterleitung oder ein Hosting-Paket hat: dieses zuerst in den Domain-Einstellungen entfernen.

## 5. Domain in GitHub verbinden
1. Repo → **Settings → Pages → Custom domain**: prüfen, dass `ki-tg.ch` drinsteht (kommt aus der CNAME-Datei), sonst eintragen → Save.
2. Warten, bis der DNS-Check grün ist (Minuten bis 24 Std.).
3. **Enforce HTTPS** anhaken (erst anklickbar, wenn das Zertifikat bereit ist, bis 24 Std.).

## 6. Domain absichern (empfohlen)
GitHub-Profil → **Settings → Pages → Add a verified domain**. GitHub zeigt einen TXT-Eintrag, den du beim Registrar ergänzt. Verhindert, dass jemand anderes deine Domain mit seinem Repo verknüpft.

## Änderungen später
Datei auf github.com im Repo öffnen → Stift-Symbol → bearbeiten → *Commit changes*. Nach 1–2 Minuten ist die Seite aktualisiert.
