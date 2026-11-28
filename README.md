# Project34 · La Stella

**Un invito alle recensioni che si nota.** La Stella è un supporto da banco con NFC e QR. Aiuta bar, ristoranti e altre attività con un banco o una reception a indirizzare i clienti alla propria pagina recensioni Google, dove possono scegliere se raccontare la loro esperienza.

![Render di La Stella, un supporto giallo a forma di stella cava su fondo scuro](media/la-stella.webp)

*Render del concept di La Stella.*

## L'idea

A fine visita basta avvicinare il telefono alla Stella o inquadrare il QR. Entrambi aprono un collegamento Project34 che porta alla pagina Google dell'attività. Se la destinazione cambia, il gestore può aggiornarla dal pannello e continuare a usare lo stesso supporto.

La dashboard conta le **aperture del collegamento**. La pubblicazione della recensione avviene su Google e resta una scelta del cliente. Le statistiche sono aggregate e il servizio evita di conservare identificatori dei visitatori.

## Cosa ho sviluppato

| Parte | Funzione | Tecnologie |
| --- | --- | --- |
| **Sito Project34 e La Stella** | Presentazione dell'idea, pagina prodotto, spiegazione del gesto NFC/QR e domande frequenti. | React, TypeScript, Vinext |
| **Servizio di redirect** | Collega ogni supporto a una destinazione aggiornabile e registra le aperture. | JavaScript, Node.js per lo sviluppo, Express 5, Cloudflare Workers e D1 (SQLite) |
| **Pannello di gestione** | Configurazione dei locali, QR stampabili, cronologia, riepiloghi delle aperture ed esportazione CSV. | HTML, CSS e JavaScript con rendering lato server |
| **Verifica** | Test automatici sul redirect, sulla gestione dei locali e sulla distinzione tra aperture reali e di prova. | Node.js `node:test`, ambienti Cloudflare separati |

### Anteprima del sito

![Homepage Project34 con il titolo «Il valore del tuo lavoro. Anche online.»](media/sito-project34.jpg)

## Il prossimo obiettivo

Voglio provare La Stella con un piccolo gruppo di esercenti. La prima verifica è capire se il gesto si spiega da solo e se chi gestisce il locale è interessato a una dimostrazione. Valuterò le richieste di informazioni, le demo svolte e le obiezioni ricorrenti per decidere come migliorare la proposta.

*Un progetto di Alessandro · Project34.*
