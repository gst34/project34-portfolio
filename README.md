# Project34 · La Stella

**Un invito alle recensioni che si nota.** Ho progettato La Stella come supporto da banco con NFC e QR per aiutare bar, ristoranti e attività con reception a invitare i clienti a raccontare la propria esperienza su Google.

**[Visita il sito di La Stella](https://la-stella-project34.imac-spa-7941.chatgpt.site/la-stella/)** · [Come funziona](#dal-bancone-a-google) · [Cosa ho sviluppato](#cosa-ho-sviluppato) · [Architettura](docs/ARCHITECTURE.md) · [Piano pilota](docs/PILOT.md)

<img src="media/la-stella.webp" alt="Render di La Stella, un supporto giallo a forma di stella cava su fondo scuro" width="680">

*Render del concept di La Stella.*

## Dal bancone a Google

1. A fine visita, il cliente avvicina il telefono alla Stella o inquadra il QR.
2. Il telefono apre il collegamento Project34 e raggiunge la pagina recensioni Google del locale. Il cliente sceglie se scrivere una recensione.
3. Dal pannello si può aggiornare la destinazione Google mantenendo valido il collegamento già scritto sul tag e stampato sul QR.

La scelta tecnica centrale è **dare al supporto un collegamento stabile e rendere modificabile la destinazione**. Il locale può continuare a usare la stessa Stella quando cambia la sua pagina Google.

## Cosa ho sviluppato

| Componente | Risultato | Tecnologie |
| --- | --- | --- |
| **Sito** | Presentazione del progetto e pagina prodotto con il percorso NFC/QR, il render e le FAQ. | React, TypeScript, Vinext |
| **Servizio di redirect** | Destinazione configurabile per locale e registrazione delle aperture prima del reindirizzamento. | JavaScript, Express 5, Cloudflare Workers, D1 (SQLite) |
| **Pannello di gestione** | Configurazione dei locali, QR stampabili, cronologia, riepiloghi ed esportazione CSV. | HTML, CSS e JavaScript con rendering lato server |

La dashboard misura le **aperture del collegamento**. Le recensioni vengono pubblicate su Google e le aperture ripetute possono generare più eventi. La build 0.5 è stata collaudata in staging e ha superato **87 test automatici**, inclusi i controlli su redirect, gestione dei locali e separazione delle scansioni di prova. [Decisioni tecniche e verifiche da preservare](docs/ARCHITECTURE.md)

## Anteprima del sito

[![Homepage di Project34 con il titolo «Il valore del tuo lavoro. Anche online.»](media/sito-project34.jpg)](https://la-stella-project34.imac-spa-7941.chatgpt.site/)

## Il prossimo obiettivo

Voglio capire se, al bancone, il gesto NFC/QR si spiega da solo e se gli esercenti vedono abbastanza valore da chiedere una demo. Il pilota parte da queste due domande e usa ciò che emerge per decidere cosa sviluppare. [Come funziona il pilota](docs/PILOT.md)

*Un progetto di Alessandro · Project34.*
