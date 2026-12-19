# Plan volgende sessie: nieuwe site op Vercel

Nog niets gebouwd; dit is het voorstel om mee te beginnen.

## Aanbevolen opzet

- **Framework: Astro** (statische site). Vier pagina's met vaste teksten hebben geen database of CMS nodig. Astro levert pure HTML met weinig JavaScript, is supersnel, en wordt standaard door Vercel ondersteund.
- **Teksten:** de Markdown-bestanden in `content/pages/` worden de bron. Aanpassen kan dan in GitHub zelf, zonder WordPress.
- **Afbeeldingen:** via Astro's beeldoptimalisatie (automatisch AVIF/WebP in de juiste maten). De 16 MB-portretten worden zo een paar honderd kB.
- **Lettertypes:** Roboto Flex en Source Serif Pro lokaal meeleveren (`assets/fonts/`), geen Google Fonts-verzoek (sneller en privacyvriendelijker).
- **Contactformulier:** klein Vercel-functietje dat via een maildienst (bijv. Resend) naar lara@talentwijz.nl mailt, met een spamfilter (honeypot of Cloudflare Turnstile). Alternatief zonder code: Formspree of Web3Forms. Keuze in de volgende sessie.
- **URL's gelijk houden:** `/`, `/over/`, `/diensten/`, `/contact/`, zodat bestaande links en Google-resultaten blijven werken.

## Verbeterpunten om mee te nemen

- Per pagina een eigen titel en meta-beschrijving, Open Graph-beeld voor delen op LinkedIn.
- Alt-teksten bij alle afbeeldingen.
- Structured data (LocalBusiness: TalentWijz, Leende) voor Google.
- Logo als SVG (navragen bij ontwerper).
- Teksten kort nalopen op typfouten en ontbrekende punten.
- Eventueel privacyvriendelijke statistieken (Vercel Web Analytics).
- Toegankelijkheid: contrast, focus-stijlen, toetsenbordnavigatie.

## Livegang (DNS bij mijndomein)

1. Vercel-project koppelen aan deze GitHub-repo.
2. Domeinen `talentwijz.nl` en `www.talentwijz.nl` toevoegen in Vercel (Settings → Domains).
3. Vercel toont dan de precieze records: een **A-record** voor `talentwijz.nl` en een **CNAME** voor `www`. Die zet je bij mijndomein in het DNS-beheer. Waarden per project, dus pas op dat moment overnemen.
4. **MX-, SPF-, DKIM- en DMARC-records niet aanraken**, die zijn voor de e-mail.
5. Vercel regelt het SSL-certificaat automatisch.

## Wat ik dan van je nodig heb

- Of je wijzigingen in de teksten of diensten wilt (nu is het moment).
- Of het design een opfrisbeurt binnen de huidige stijl moet worden, of echt iets nieuws.
- Toegang tot Vercel (account of team) en tot het DNS-beheer bij mijndomein, of dat je die stappen zelf doet.
