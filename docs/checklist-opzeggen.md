# Checklist: hosting opzeggen bij mijndomein

De publieke inhoud van de site (teksten, afbeeldingen, stijl, lettertypes) staat veilig in deze repo. Wat hieronder staat kan alleen jij doen, omdat het een login vereist.

## Vóór het opzeggen

- [ ] **E-mail controleren (belangrijkst).** Kijk in het mijndomein-account of het e-mailadres lara@talentwijz.nl onder het *domein* of een los e-mailpakket valt, en **niet** onder het hostingpakket. Bij sommige pakketten zit mail in de webhosting; dan stopt de mail mee bij opzeggen. Twijfel je: vraag het mijndomein-support expliciet ("blijft mijn e-mail werken als ik alleen de webhosting opzeg?").
- [ ] **DNS-instellingen vastleggen.** Maak een screenshot of export van alle DNS-records van talentwijz.nl (vooral MX, SPF/TXT, DKIM, DMARC, A en CNAME). Zo kun je mail herstellen als er iets misgaat, en weten we straks wat we voor Vercel aanpassen.
- [ ] **WordPress-export maken.** Log in op https://talentwijz.nl/wp-admin → *Extra → Exporteren → Alle inhoud* → download het XML-bestand. Daarin staan ook de bouwblokken van de pagina's, wat de publieke kopie niet heeft.
- [ ] **Volledige backup downloaden** via het mijndomein-controlepaneel (bestanden + database). Bewaar die lokaal of in een privé-map, **niet** in deze publieke repo: de database bevat wachtwoord-hashes en mogelijk persoonsgegevens.
- [ ] **Contactformulier:** noteer in WordPress (*Contact → Contactformulieren → Mail*) naar welk adres berichten gaan, en of er nog onbeantwoorde berichten zijn. Formulierberichten worden alleen gemaild, niet op de site bewaard.
- [ ] **Eventuele andere zaken op de hosting** nalopen: losse bestanden via FTP, andere (sub)domeinen, databases of mailboxen die niet bij deze site horen.
- [ ] Vraag na of het opzeggen ingaat per direct of aan het eind van de contractperiode, zodat je weet wanneer de site offline gaat.

## Bij het opzeggen

- [ ] Zeg **alleen het hostingpakket** op. Domeinregistratie en e-mail blijven.
- [ ] Controleer daarna dat het **DNS-beheer** van talentwijz.nl bij mijndomein beschikbaar blijft; daar zetten we straks de Vercel-records in.

## Na het opzeggen

- [ ] Stuur een testmail van en naar lara@talentwijz.nl.
- [ ] De site is offline tot de nieuwe site op Vercel live staat. Dat is afgesproken en geen probleem.
- [ ] Als het A-record nog naar de oude server wijst, toont talentwijz.nl een foutpagina; dat lost zich op zodra we de Vercel-records zetten.

## Niet nodig om te bewaren

- reCAPTCHA-sleutels: voor de nieuwe site maken we nieuwe aan (of gebruiken een alternatief).
- WordPress-thema en plugins: worden niet hergebruikt.
