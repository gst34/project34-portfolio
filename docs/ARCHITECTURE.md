# Architettura · La Stella

## Collegamento stabile, destinazione modificabile

NFC e QR aprono lo stesso collegamento Project34 associato al locale. Il servizio cerca la destinazione corrente, registra l'apertura e restituisce un redirect temporaneo. Il pannello permette di aggiornare la destinazione anche quando il supporto è già sul bancone.

```mermaid
flowchart LR
  A["Stella · NFC o QR"] --> B["Servizio Project34"]
  B -->|"Registra l'apertura"| C["Cloudflare D1"]
  B -->|"Reindirizza il telefono"| D["Pagina recensioni Google"]
  E["Pannello di gestione"] -->|"Aggiorna la destinazione"| C
```

Far passare ogni apertura dal servizio mantiene modificabile la destinazione e rende possibile contarne l'uso. Rende anche la disponibilità del servizio essenziale per gli oggetti già distribuiti.

## Verifiche da preservare a ogni modifica

| Controllo | Risultato atteso |
| --- | --- |
| Aggiornare la destinazione di un locale | Il tag e il QR esistenti continuano a funzionare e aprono la nuova destinazione. Il redirect è temporaneo e privo di cache. |
| Aprire il collegamento di un locale attivo | Viene registrata un'apertura prima del redirect. La metrica rappresenta eventi di apertura. |
| Generare una scansione di prova | I riepiloghi delle aperture reali mantengono lo stesso conteggio. |
| Collaudare una modifica | Le prove usano risorse e dati separati dalla produzione. |

Per le statistiche servono locale, orario e categoria generica del dispositivo. Il servizio evita di conservare identificatori del visitatore. Un'apertura ripetuta può quindi contribuire più volte al totale.

[Torna alla vetrina](../README.md)
