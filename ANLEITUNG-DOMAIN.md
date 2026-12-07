# Webseite online stellen: GitHub Pages + eigene .ch-Domain

Kosten: Hosting gratis (GitHub Pages, öffentliches Repo). Bezahlt wird nur die Domain, pro Jahr. Aktuellen Preis beim Anbieter prüfen, z.B. [Infomaniak .ch-Preise](https://www.infomaniak.com/de/domains/preise/ch).

## 1. Platzhalter ersetzen (vor dem Livegang)
In `index.html` suchen und ersetzen:
- E-Mail `raul.ancora.antonio@gmail.com` prüfen (falls falsch: überall ersetzen)
- `FORMSPREE_ID` → deine Formular-ID (siehe 1a)
- `STRASSE UND NR. EINSETZEN`, `PLZ ORT EINSETZEN` → deine Adresse (Impressum, Pflicht nach Art. 3 Abs. 1 lit. s UWG)

## 1a. Kontaktformular einrichten (einmalig, ca. 5 Min.)
1. Auf [formspree.io](https://formspree.io) gratis registrieren, mit der E-Mail, auf der du Anfragen erhalten willst. E-Mail bestätigen.
2. **New Form** → Name z.B. «KI ohne Angst».
3. Formspree zeigt eine Adresse wie `https://formspree.io/f/abcdwxyz`. Der letzte Teil (`abcdwxyz`) ist die ID.
4. In `index.html` `FORMSPREE_ID` durch diese ID ersetzen.
5. Nach dem Livegang einmal selbst eine Testanfrage senden. Die erste Anfrage muss in Formspree eventuell bestätigt werden.

Der Gratisplan hat ein Monatslimit an Anfragen. Aktuelle Limits: [Formspree Account Limits](https://help.formspree.io/articles/account-management/account-limits). Für dein Volumen reicht das.

## 2. GitHub Pages einschalten
1. Repo → **Settings → Pages**
2. *Source*: **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → Save
3. Nach 1–2 Minuten läuft die Seite unter `https://babraul.github.io/ki-ohne-angst/`

## 3. Domain kaufen
1. Bei einem Schweizer Registrar (z.B. Infomaniak, Hostpoint) die Wunschdomain suchen, z.B. `ki-ohne-angst.ch`
2. Nur die **Domain** kaufen. Kein Hosting, kein Webseiten-Baukasten dazu buchen.
3. Automatische Verlängerung prüfen (sonst ist die Domain nach einem Jahr weg).

## 4. DNS beim Registrar eintragen
Im DNS-Bereich der Domain (bei Infomaniak: *Domain → DNS-Zone*). Bestehende A-/AAAA-Einträge für `@` vorher löschen.

| Typ | Name | Wert |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | babraul.github.io |

Quelle: [GitHub Docs, Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## 5. Domain in GitHub verbinden
1. Repo → **Settings → Pages → Custom domain**: `ki-ohne-angst.ch` eintragen → Save. GitHub legt dabei die Datei `CNAME` im Repo an.
2. Warten, bis der DNS-Check grün ist (Minuten bis 24 Std.).
3. **Enforce HTTPS** anhaken (wird erst anklickbar, wenn das Zertifikat bereit ist, kann bis 24 Std. dauern).

## 6. Domain absichern (empfohlen)
GitHub-Profil → **Settings → Pages → Add a verified domain**. GitHub zeigt einen TXT-Eintrag, den du beim Registrar ergänzt. Verhindert, dass jemand anderes deine Domain mit seinem Repo verknüpft.

## Änderungen später
Datei auf github.com im Repo öffnen → Stift-Symbol → bearbeiten → *Commit changes*. Nach 1–2 Minuten ist die Seite aktualisiert.
