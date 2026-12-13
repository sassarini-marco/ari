---
title: Manifesto
lang: it
permalink: /
alt: /en/
---

# ARI

<p class="name"><b>A</b>ttested, <b>R</b>evocable, <b>I</b>nvariant-bound</p>

<p class="lede">Un piccolo file che permette agli agenti software di riusare quello che esiste già, invece di riscriverlo.</p>

Costruire software non è mai costato così poco. Descrivi quello che vuoi e un agente lo scrive in un pomeriggio. Quello che non è diventato più economico è **sapere se ci si può fidare del risultato**.

Le parti che decidono se un'applicazione è sicura sono proprio quelle che un agente sbaglia più spesso, di poco: chi può entrare, chi può leggere quale dato, dove stanno le chiavi, come si conferma un pagamento. Sono anche le parti che chi le ha chieste è **meno in grado di controllare**. Un login che funziona nella demo e perde dati in produzione sembra identico a uno che regge.

## Continuiamo a ricostruire le stesse cose

Generare codice ormai è più facile che cercarlo. Così ogni progetto si ritrova la sua gestione delle sessioni, i suoi controlli sui permessi, il suo client HTTP con il suo bug nei tentativi di ripetizione. **Migliaia di copie quasi uguali**, nessuna mantenuta, nessuna conosciuta da altri. Quando in una salta fuori un difetto, correggerla **non corregge nient'altro**. Quando un algoritmo arriva alla fine della sua vita sicura, nessuno sa dire dove sia ancora in uso.

## E lo paghiamo ogni volta

Ogni poche settimane esce un modello più potente, e ognuno ci invita a generare di nuovo lo stesso codice e a dimostrare ancora una volta che è corretto. Quella dimostrazione si paga in token, e i token si pagano in **elettricità, acqua e chip**. A chi li spende sembrano gratis. Qualcun altro paga.

L'abbondanza ha sempre dovuto fare i conti con le risorse che la sostengono. Spenderle per ricostruire quello che esiste già, e per ricontrollarlo progetto dopo progetto, è **lo spreco più facile da fermare**.

## Cos'è ARI

ARI è un manifest che sta accanto a un componente e lo descrive per gli agenti che potrebbero usarlo. Dice cosa fa il componente, **dove si può estendere**, **cosa non va mai toccato**, quali garanzie devono continuare a valere dopo l'integrazione e quali test lo dimostrano. Dice chi lo mantiene, fino a quando, e chi contattare quando qualcosa si rompe.

Con quel file un agente può **cercare prima di generare**. Se trova qualcosa di adatto, lo usa con un contratto chiaro e deve verificare solo il codice che ci ha scritto intorno. Il lavoro costoso di controllare un componente **si fa una volta sola** e serve a tutti quelli che lo riusano.

## Tre proprietà

**Attested**, attestato. Chi pubblica descrive i propri componenti e non garantisce mai per sé. La fiducia viene dai registry, che testano il componente e firmano quello che hanno trovato, legandolo ai byte esatti del suo manifest.

**Revocable**, revocabile. Ogni componente ha un responsabile, un periodo di supporto e un contatto. Quando va ritirato, tutti quelli che lo usano possono essere avvisati insieme e indirizzati alla correzione.

**Invariant-bound**, vincolato a invarianti. L'integrazione è un contratto. L'agente personalizza solo ai bordi dichiarati e lascia stare il nucleo, e i test mostrano se lo ha fatto.

## "Ma i miei requisiti sono diversi"

Spesso sono impostazioni, e il componente accetta una configurazione. A volte stanno ai bordi, e il componente offre un hook o un adattatore proprio per quello. A volte il nucleo è davvero diverso, e allora la risposta è un altro componente per la stessa funzione, oppure uno nuovo che il prossimo potrà riusare. E a volte il requisito diverso è un controllo che qualcuno preferirebbe saltare. ARI **mette quel conflitto in chiaro** invece di lasciarlo passare.

Così la regola resta semplice:

> Prima cerca, poi scrivi solo quello che manca davvero.

## Cosa promettiamo

Il formato, la consultazione del registry e i verdetti restano **liberi e aperti**, con log che chiunque può riprodurre. Chiunque può gestire un altro registry. Nessuno paga per un verdetto, solo per il lavoro che serve ad arrivarci, e **chi certifica resta separato da chi vende**. Quando ci sarà una comunità, le regole di certificazione passeranno a una fondazione neutrale. La licenza **non cambierà** dopo che qualcuno ci avrà costruito sopra.

Non diremo di salvare il clima. Se un giorno pubblicheremo numeri sul calcolo risparmiato, pubblicheremo anche **come li abbiamo contati**.

## A che punto siamo

Questa è la bozza 0.1 e tutto quello che contiene è aperto alla discussione. Leggi la [specifica](SPEC.md) (in inglese), guarda lo [schema JSON](schema/ari.schema.json) e un [manifest di esempio](examples/session-core.ari.yaml), oppure partecipa su [GitHub](https://github.com/sassarini-marco/ari).
