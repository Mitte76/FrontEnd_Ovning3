# FrontEnd – Övning 3: Det digitala parkeringsgaraget

## Syfte

Färdigställ SmartParking AB:s digitala garagekarta genom att förbättra HTML-strukturen, sökmotoroptimeringen och tillgängligheten. Övningen fokuserar på semantisk HTML5, SEO, WCAG och ARIA.

## Uppgift

- Ersätt anonyma `<div>`-element med passande semantiska element, till exempel `<header>`, `<nav>`, `<main>`, `<section>` och `<footer>`.
- Lägg till en beskrivande sidtitel och en metabeskrivning på cirka 150 tecken. Använd rubriker i en logisk ordning från `<h1>` och nedåt.
- Gör parkeringsrutorna möjliga att nå med tangentbordet utan JavaScript och visa tydligt vilken ruta som har fokus.
- Beskriv varje ruta med ett `aria-label` som anger om den är upptagen eller ledig. Dölj bil-emojin från skärmläsare med `aria-hidden="true"`.
- Justera vid behov kontrast och klickytor så att sidan klarar tillgänglighetsgranskningen.

## Testa

Öppna `övning3.html` i en webbläsare. Ingen installation eller byggprocess behövs.

Kör sedan Lighthouse i Chrome DevTools (F12), med kategorierna **Accessibility** och **SEO** valda för **Desktop**. Målet är **100 poäng i båda kategorierna**. Åtgärda eventuella problem och kör granskningen igen.

## Filer

- `övning3.html` innehåller garagekartans HTML och är huvudfilen som ska städas upp.
- `övning3.css` innehåller sidans layout och utseende; komplettera bland annat fokusindikeringen här.
- `Övning 3 Det digitala parkeringsgaraget.pdf` innehåller hela uppgiftsbeskrivningen och startkoden.
