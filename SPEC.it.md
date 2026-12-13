---
seo_title: "Specifica ARI 0.1: il formato di manifest per agenti AI"
description: "Specifica ARI 0.1 in italiano: campi del manifest, regole per i componenti critici, invarianti, attestazioni dei registry e firme post-quantistiche."
kind: spec
title: Specifica
lang: it
permalink: /specifica/
alt: /SPEC.html
---

# Specifica ARI

<p class="name"><b>A</b>ttested, <b>R</b>evocable, <b>I</b>nvariant-bound</p>

Versione 0.1, bozza. È una richiesta di commenti: campi e significati possono ancora cambiare prima della 1.0. Il testo è pensato per essere pubblicato con licenza CC BY 4.0, lo schema e gli strumenti con Apache-2.0.

Questa è una traduzione. **Fa fede la [versione inglese](SPEC.md).** Le parole chiave MUST, MUST NOT, SHOULD, SHOULD NOT e MAY restano in inglese e vanno lette come descritto nella RFC 2119: MUST è un obbligo, SHOULD una raccomandazione forte, MAY una possibilità.

## 1. Perché esiste ARI

### 1.1 Il problema

Gli agenti AI hanno reso economico costruire software. Non l'hanno reso affidabile. Oggi chiunque può ottenere un'applicazione funzionante in un pomeriggio, ma le parti che decidono se è sicura sono quelle che un agente sbaglia più facilmente, e di poco: chi può entrare, chi può vedere quali dati, come si gestiscono segreti e chiavi, come si verificano i pagamenti. Sono anche le parti che chi la usa è **meno in grado di controllare**. Ne seguono cinque problemi.

**Fondamenta deboli.** Quando un agente scrive o collega da solo le funzioni centrali, il risultato spesso funziona nella demo e cede nel mondo reale. Dati leggibili da chiunque, un segreto finito nel codice, un controllo dei permessi saltato su un percorso. Chi non ha esperienza di sicurezza non vede questi difetti, e chi ce l'ha non riesce a rivedere tutto quello che producono i suoi agenti. Raramente il difetto sta in una libreria nota. Sta nel modo in cui l'agente ha messo insieme i pezzi.

**Nessuna base per la fiducia.** Un agente non sa giudicare la reputazione. Negli ecosistemi di pacchetti il codice ottimo, quello abbandonato e quello malevolo stanno uno accanto all'altro, e niente in un pacchetto qualunque dice all'agente quale sia quale. In più, qualsiasi cosa un agente legga può contenere istruzioni nascoste per manovrarlo, e la sola scansione non le intercetta in modo affidabile. Oggi un agente o si fida alla cieca o rigenera tutto.

**Codice senza ciclo di vita.** Il codice generato non ha un responsabile, né un periodo di supporto, né traccia di dove venga usato. Quando si scopre una vulnerabilità, o quando un algoritmo crittografico arriva alla fine della sua vita sicura, come sta per succedere agli algoritmi a chiave pubblica vulnerabili ai computer quantistici, nessuno sa quali applicazioni siano coinvolte. Ogni progetto se la cava da solo, tardi o mai. E un'applicazione sicura oggi può diventare insicura dopo il prossimo prompt, senza che nessuno se ne accorga.

**Frammentazione.** Generare è più facile che cercare e valutare, così ogni progetto finisce con la sua versione della stessa funzione critica. Migliaia di implementazioni appena diverse, ognuna con i suoi bug. Correggerne una non corregge le altre.

**Spreco.** Ogni rigenerazione si paga in calcolo. Ogni poche settimane arriva un modello più capace, e ognuno invita a generare di nuovo le stesse funzioni e a dimostrare ancora, progetto per progetto, che sono corrette. L'abbondanza deve restare proporzionata alle risorse che la sostengono. I token costano poco a chi li spende, ma l'energia, l'acqua e l'hardware dietro i grandi modelli hanno un costo climatico e materiale reale, e ricostruire e riverificare ciò che esiste già è **la parte più evitabile di quel costo**.

Questi problemi pesano di più nelle funzioni critiche, dove un errore espone dati o denaro, ma non si fermano lì. Qualsiasi componente che un agente porta in un progetto può essere fragile, di origine ignota, senza manutenzione o rigenerato per la millesima volta: un client HTTP, una libreria per le date, un esportatore PDF, un componente di interfaccia.

Sopra tutto questo ci sono altri due pesi. Le norme sulla sicurezza dei prodotti chiedono a chi li fa di conoscere le proprie dipendenze, avere un contatto per le vulnerabilità e garantire supporto per un periodo dichiarato, cosa che pochi piccoli produttori riescono a fare da soli. E chi mantiene i componenti da cui tutti dipendono raramente viene ricompensato.

### 1.2 Cosa fa ARI

ARI è un formato di manifest. Non esegue codice e non ospita pacchetti. Dà a ogni componente una descrizione leggibile dalle macchine che trasforma questi problemi in **proprietà verificabili**. Il nome elenca le tre proprietà.

| Problema | Proprietà ARI | Come la realizza il manifest |
|---|---|---|
| Nessuna base per la fiducia | **Attested** (attestato) | Chi pubblica si limita a dichiarare. Livelli di fiducia, prove di verifica e stato di revoca li emette un registry, come attestazioni firmate legate al digest del manifest. Tutto è fissato tramite digest, le firme sono cripto-agili e nessun campo contiene istruzioni da seguire per gli agenti. |
| Codice senza ciclo di vita | **Revocable** (revocabile) | Ogni componente indica responsabili, periodo di supporto, contatto per le vulnerabilità, dipendenze (SBOM) e la crittografia che usa. Un registry può quindi ritirarlo, avvisare tutti gli utenti e indicare la correzione o il sostituto. |
| Fondamenta deboli | **Invariant-bound** (vincolato a invarianti) | L'integrazione è un contratto. I punti di estensione dichiarati sono l'unico posto dove personalizzare, gli invarianti fissano garanzie che devono continuare a valere, le modifiche vietate proteggono il nucleo e i test di verifica dimostrano il risultato. L'agente non deve capire il componente, deve solo rispettare il contratto. |
| Frammentazione e spreco | conseguenza | Un vocabolario condiviso di capability permette all'agente di chiedersi se qualcosa esiste già prima di generarlo. Un componente attestato, revocabile e vincolato a invarianti costa meno ed è più sicuro da riusare che da riscrivere, quindi il riuso viene da sé. Lo si costruisce e verifica una volta, le prove si condividono come attestazioni, e ogni progetto che lo riusa verifica solo il codice nuovo che ci mette intorno. |

Gli altri pesi si alleggeriscono strada facendo. Le informazioni richieste dalle norme sono già lì in forma standard e, siccome le integrazioni si possono tracciare, si possono trovare i componenti più usati e ricompensare chi li mantiene.

Il riuso è anche una questione di proporzione. Rendere affidabile un componente con analisi, test avversariali e audit costa. Con ARI quel costo **si paga una volta** e si distribuisce su tutti i progetti che riusano il componente, mentre generare e ricontrollare lo stesso codice in ogni progetto lo moltiplica. Anche il momento dell'uso resta economico. Le capability vengono da un vocabolario fisso e i manifest sono strutturati, quindi trovare un candidato è una ricerca diretta e non una lunga conversazione con un modello, e un componente verificato non va riverificato quando arriva un modello più nuovo. L'obiettivo è che **la strada più sicura per un agente sia anche quella che consuma meno calcolo**.

### 1.3 Cosa descrive un manifest

Un manifest ARI descrive un **componente software** riusabile: una libreria, un modulo, un client per un servizio esterno, un componente di interfaccia o qualsiasi altra unità di codice che un agente potrebbe portare in un progetto. Permette a un **agente AI** di fare quattro cose. Trovare il componente quando gli serve quella capability, invece di generare codice nuovo. Integrarlo correttamente senza doverlo capire come farebbe una persona. Verificare dopo l'integrazione di non averne rotto le garanzie. Sapere quando il componente viene revocato o superato, e cosa fare a quel punto.

Il manifest è scritto per le macchine. Le persone lo leggono per rivederlo.

### 1.4 Tutti i componenti, regole più severe per quelli critici

ARI vale per qualsiasi componente. Il formato è lo stesso per tutti. Cambia quanto un registry chiede prima di fidarsi.

Un componente è **critico** quando almeno una delle sue `capabilities` appartiene a un dominio critico (`auth`, `authz`, `secrets`, `crypto`, `payments`, `audit`, oppure le capability `data.access-control` e `data.encryption-at-rest`), o quando i suoi `security.dataCategories` comprendono `credentials`, `personal`, `financial`, `health` o `biometric`.

La criticità viene **derivata** da questi campi da registry e gate. Chi pubblica non la dichiara mai, così un componente non può abbassare da solo la propria classe di rischio. Chi pubblica sottostimando capability o categorie di dati per sfuggire alle regole più severe MUST essere trattato come autore di un manifest falso.

Per i componenti critici, i registry:

1. MUST richiedere `provenance` con almeno una firma classica e una post-quantistica;
2. MUST richiedere che `integration.verification.requiredAfterIntegration` sia `true`;
3. MUST richiedere almeno un invariante con severità `must`;
4. SHOULD richiedere un `threatModel`;
5. SHOULD permettere agli utenti di fissare un livello minimo di fiducia per i componenti critici, separato da quello per gli altri.

Per gli altri componenti queste restano raccomandazioni. Ogni componente, critico o no, deve comunque avere **almeno un invariante**. Anche una semplice utility può dichiarare una garanzia, per esempio "non accede né alla rete né ai file".

ARI parte dai componenti critici perché è lì che gli errori costano di più e la fiducia conta prima. Il formato però non si limita a quelli.

### 1.5 Cosa ARI non è

ARI non è un package manager. L'installazione passa dagli ecosistemi esistenti, come npm, PyPI e Maven. Non è nemmeno un protocollo con cui gli agenti parlano tra loro o chiamano strumenti mentre lavorano: descrive codice che un agente *incorpora*, non servizi che *invoca*.

Un manifest non rende affidabile un componente. Lo fanno solo verifica e attestazione. ARI non dice nemmeno come un componente è fatto dentro, solo cosa dichiara e garantisce al suo confine.

ARI non certifica affermazioni ambientali. Se un registry pubblica stime del calcolo o delle emissioni evitate grazie al riuso, sono dati del registry e MUST indicare il metodo usato.

### 1.6 Il nome

ARI sta per Attested, Revocable, Invariant-bound: attestato, revocabile, vincolato a invarianti. L'interazione uomo-macchina ha reso i computer usabili dalle persone. ARI vuole rendere il software affidabile per gli agenti che ci costruiscono sopra.

## 2. Principi di progetto

### 2.1 Chi pubblica dichiara, i registry attestano

Un manifest dice cos'è un componente e di cosa ha bisogno. Non dice mai quanto ci si possa fidare. Livelli di fiducia, risultati delle verifiche, prove dei penetration test e stato di revoca li emette il registry come **attestazioni** firmate separate, legate al digest del manifest (sezione 8). Chi pubblica non può certificarsi da solo.

### 2.2 Struttura invece di prosa

Gli agenti leggono questo file, quindi il testo libero è una superficie d'attacco per la prompt injection. Ogni comportamento che conta è espresso come **campo strutturato**. I campi di testo sono brevi e sono solo dati. I consumatori, agenti e strumenti, MUST NOT seguire istruzioni contenute in un campo di testo. I registry SHOULD rifiutare i manifest i cui campi di testo contengono istruzioni imperative rivolte agli agenti.

### 2.3 Tutto fissato dal contenuto

Revisioni del sorgente, artefatti, specifiche, SBOM e attestazioni sono riferiti tramite **digest crittografico**, non solo tramite URL. Un URL può spostarsi. Un digest non può mentire.

### 2.4 Agilità crittografica

Le firme sono una lista, e ognuna dichiara il proprio algoritmo. Un manifest può portare **firme classiche e post-quantistiche affiancate**, e gli algoritmi si possono sostituire senza cambiare il formato. Anche la crittografia che il componente *usa* è dichiarata (sezione 5.8).

### 2.5 Neutralità rispetto alle piattaforme

Niente nel formato dipende da una specifica piattaforma di hosting del codice. I repository sono semplici URI e le identità sono verificabili con qualsiasi provider, per esempio tramite Sigstore OIDC.

### 2.6 Nucleo bloccato, bordi aperti

Un componente dichiara cosa un agente può cambiare, i suoi **punti di estensione**, e cosa non deve mai cambiare, i suoi **invarianti** e le **modifiche vietate**. La personalizzazione avviene solo ai bordi.

### 2.7 Calcolo proporzionato

Trovare, controllare e integrare un componente SHOULD costare molto meno calcolo che generarlo. I campi sono strutturati, brevi e presi da vocabolari controllati, così registry e gate possono confrontarli e verificarli senza un modello grande, e **una verifica fatta una volta si riusa** invece di ripeterla.

## 3. Il file

Il file si chiama `ari.yaml`, oppure `ari.json`, e sta nella radice del sorgente del componente, o nella radice di ogni pacchetto in un monorepo. È codificato in UTF-8. Lo YAML MUST restare nel sottoinsieme compatibile con JSON, senza ancore, tag o tipi personalizzati.

Il file MUST essere valido rispetto a `schema/ari.schema.json` per la versione dichiarata in `ari`. Le chiavi di primo livello che iniziano con `x-` sono estensioni, e i consumatori che non le capiscono MUST ignorarle.

## 4. Struttura di primo livello

| Campo | Obbligatorio | Scopo |
|---|---|---|
| `ari` | sì | Versione di questa specifica (`"0.1"`). |
| `id` | sì | Identificatore globale `namespace/name`. Il namespace è un nome DNS di cui chi pubblica dimostra il controllo. |
| `version` | sì | Versione semantica del componente. |
| `summary` | sì | Descrizione di una riga, al massimo 280 caratteri. Solo dati. |
| `capabilities` | sì | Cosa fornisce il componente, dal vocabolario delle capability (sezione 6). |
| `source` | sì | Da dove viene il codice, fissato per revisione e digest. |
| `provenance` | no* | Attestazioni di build e firme. |
| `runtime` | sì | Linguaggi, versioni e piattaforme supportate. |
| `interface` | sì | Cosa espone il componente e come si configura. |
| `integration` | sì | Come un agente deve installarlo, estenderlo e verificarlo. |
| `security` | sì | Permessi, dati trattati, crittografia usata, contatto per le vulnerabilità. |
| `dependencies` | sì | SBOM e dipendenze dirette. |
| `maintenance` | sì | Responsabili, periodo di supporto, politica di compatibilità, deprecazione. |

\* I registry richiedono `provenance` per qualsiasi livello di fiducia sopra lo 0.

## 5. Riferimento dei campi

### 5.1 `id` e `version`

`id` MUST rispettare la forma `namespace/name` in minuscolo, per esempio `example.dev/session-core`. `version` MUST essere una stringa SemVer 2.0 valida. Un `id@version` pubblicato è **immutabile**: ogni modifica richiede una nuova versione.

### 5.2 `capabilities`

Una lista di voci `{ id, coverage }`.

| Campo | Significato |
|---|---|
| `id` | Una capability del vocabolario della sezione 6, oppure una che inizia con `x-` se sperimentale. |
| `coverage` | `full` se il componente fornisce l'intera capability, altrimenti `partial`. |

I registry usano le capability per rispondere alla domanda dell'agente, **"esiste già qualcosa per questo?"**, prima che venga generato codice.

### 5.3 `source`

| Campo | Significato |
|---|---|
| `repository` | URI del repository del sorgente, su qualsiasi piattaforma. |
| `revision` | Hash completo del commit, 40 o 64 caratteri esadecimali. |
| `artifacts` | Artefatti distribuibili, ognuno con `name`, `uri`, `digest` e `mediaType`. |
| `license` | Espressione di licenza SPDX. |

### 5.4 `provenance`

| Campo | Significato |
|---|---|
| `slsaBuildLevel` | Livello di build SLSA dichiarato, da 0 a 3. Il registry lo verifica, e la sola dichiarazione non dà nulla. |
| `attestations` | Lista di `{ type, uri, digest }`, per esempio provenance SLSA o in-toto. |
| `signatures` | Lista di `{ algorithm, family, uri, identity }`, dove `family` è `classical` o `post-quantum`. |

Chi pubblica SHOULD fornire almeno una firma post-quantistica, come ML-DSA o SLH-DSA, accanto a una classica.

### 5.5 `runtime`

| Campo | Significato |
|---|---|
| `languages` | Lista di `{ name, versions }` con intervalli di versione. |
| `platforms` | Per esempio `linux`, `macos`, `windows`, `browser`, `edge`. |

### 5.6 `interface`

| Campo | Significato |
|---|---|
| `exports` | Cosa espone il componente, come `{ name, kind }`. `kind` è `function`, `class`, `module`, `http-endpoint`, `cli` o `event`. |
| `specs` | Definizioni d'interfaccia leggibili dalle macchine, `{ format, uri, digest }`: OpenAPI, JSON Schema, dichiarazioni TypeScript, Protobuf, WIT. |
| `configuration.schema` | URI e digest di uno JSON Schema per la configurazione. |
| `configuration.secrets` | Lista di `{ name, rotation }`. `rotation: true` significa che il segreto si può ruotare senza interruzioni. |

I segreti MUST arrivare dall'ambiente o da un archivio di segreti, **mai scritti nel codice**.

### 5.7 `integration`

Questa sezione è **il contratto** tra il componente e l'agente che lo integra.

| Campo | Significato |
|---|---|
| `install` | Voci `{ ecosystem, package, version }` per npm, PyPI, Maven, Cargo, Go, NuGet o OCI. |
| `extensionPoints` | Gli unici punti dove si può personalizzare il comportamento, come `{ name, kind, contract }`. `kind` è `hook`, `adapter`, `policy` o `config`, e `contract` rimanda alla definizione d'interfaccia che l'estensione deve rispettare. |
| `invariants` | Garanzie che MUST valere dopo l'integrazione, come `{ id, rule, severity, check }`. `rule` è un enunciato breve di al massimo 200 caratteri, trattato come dato. `severity` è `must` o `should`. `check` dice come si verifica l'invariante, come `{ kind, ref }` con `kind` uguale a `test`, `static` o `runtime`. |
| `forbiddenModifications` | Percorsi o simboli che il progetto che integra MUST NOT modificare, avvolgere o sostituire a runtime. |
| `verification.tests` | Test di integrazione che il **progetto che lo usa** deve superare, come `{ id, command, timeoutSeconds }`. |
| `verification.requiredAfterIntegration` | Se `true`, un'integrazione non è completa finché tutti i test non passano. |

**Obblighi dell'agente.** Un agente che integra un componente che dichiara questa sezione:

1. MUST installare la versione esatta e verificare i digest degli artefatti;
2. MUST personalizzare il comportamento solo attraverso gli `extensionPoints` dichiarati;
3. MUST NOT modificare nulla di quanto elencato in `forbiddenModifications`;
4. MUST eseguire `verification.tests` e comunicarne l'esito al registry quando l'utente ha attivato la segnalazione degli esiti;
5. MUST considerare fallita l'integrazione se un invariante `must` non regge, e tornare indietro o fermarsi.

### 5.8 `security`

| Campo | Significato |
|---|---|
| `permissions.network.egress` | Host che il componente contatta. |
| `permissions.filesystem` | Voci `{ path, access }`. |
| `permissions.environment` | Nomi delle variabili d'ambiente che legge. |
| `permissions.spawnsProcesses` | Booleano. |
| `dataCategories` | Dati che il componente tratta: `credentials`, `personal`, `financial`, `health`, `biometric`, `telemetry` o `none`. |
| `cryptography` | Inventario crittografico, una voce per ogni uso, come `{ purpose, algorithm, quantumSafe, agile }`. |
| `threatModel` | Facoltativo, `{ uri, digest }`. |
| `vulnerabilityDisclosure` | `{ contact, policy }`. |

Tutto ciò che non è dichiarato in `permissions` si considera **non necessario**, e sandbox e gate MAY imporlo.

In `cryptography`, `quantumSafe` dice se l'algoritmo è considerato resistente agli attacchi quantistici noti, e `agile` se si può sostituire via configurazione senza toccare il codice. I gate usano questo inventario per segnalare gli algoritmi in via di dismissione.

`vulnerabilityDisclosure` è obbligatorio, perché un componente che nessuno può raggiungere **non si può revocare in modo responsabile**.

### 5.9 `dependencies`

| Campo | Significato |
|---|---|
| `sbom` | `{ format, uri, digest }`, con `format` uguale a `cyclonedx` o `spdx`. |
| `direct` | Dipendenze dirette, come `{ ecosystem, name, version, digest }`. |

### 5.10 `maintenance`

| Campo | Significato |
|---|---|
| `maintainers` | `{ name, contact, identity }`, dove `identity` è un'identità di firma verificabile. |
| `supportUntil` | Data fino alla quale sono garantite le correzioni di sicurezza. |
| `compatibility` | `semver-strict`, `semver` o `none`. |
| `deprecated` | Facoltativo, `{ since, replacement, reason }`. |

Contatto per le vulnerabilità, periodo di supporto e SBOM sono informazioni che le norme sulla sicurezza dei prodotti, come il Cyber Resilience Act europeo, chiedono ai produttori di conservare. Dichiararle qui **aiuta gli utenti a documentare la conformità**. Non rende conforme nessuno, da solo.

## 6. Vocabolario delle capability (v0.1)

Gli identificatori di capability hanno la forma `domain.capability`. Il vocabolario è aperto: copre qualsiasi tipo di componente e cresce attraverso il processo pubblico di RFC. La versione 0.1 definisce per intero i domini critici e un primo insieme di domini generali.

### 6.1 Domini critici

I componenti con una qualsiasi di queste capability sono **critici** (sezione 1.4).

| Capability | Significato |
|---|---|
| `auth.identity` | Registrazione, accesso, conservazione delle credenziali |
| `auth.session` | Creazione, validazione, scadenza e revoca delle sessioni |
| `auth.mfa` | Autenticazione a più fattori |
| `auth.oauth-client` | Accesso delegato a provider di identità esterni |
| `authz.policy` | Decisioni di autorizzazione (ruoli, attributi, relazioni) |
| `secrets.store` | Conservazione e recupero dei segreti applicativi |
| `crypto.aead` | Cifratura simmetrica autenticata |
| `crypto.signature` | Firme digitali |
| `crypto.kem` | Scambio e incapsulamento di chiavi |
| `crypto.hash` | Hashing e hashing delle password |
| `data.access-control` | Regole di accesso per riga o per record sui dati salvati |
| `data.encryption-at-rest` | Cifratura dei dati salvati |
| `payments.checkout` | Flussi di incasso |
| `payments.webhook-verification` | Verifica delle notifiche dei provider di pagamento |
| `audit.log` | Log di audit a prova di manomissione |

### 6.2 Domini generali (primo insieme)

| Capability | Significato |
|---|---|
| `net.http-client` | Richieste HTTP in uscita, ripetizioni, timeout |
| `data.validation` | Validazione dell'input rispetto a schemi o regole |
| `data.serialization` | Codifica e decodifica (JSON, CSV, Protobuf e altri) |
| `storage.files` | Lettura e scrittura di file o di object storage |
| `messaging.email` | Invio di email |
| `messaging.queue` | Produzione e consumo di messaggi in coda |
| `observability.logging` | Log applicativi strutturati |
| `time.datetime` | Date, orari, fusi orari e calendari |
| `docs.pdf` | Generazione o lettura di documenti PDF |
| `ui.component` | Componenti di interfaccia riusabili |

Le nuove voci si aggiungono attraverso il processo pubblico di RFC e, finché non vengono accettate, usano il prefisso `x-`. Un nuovo dominio viene classificato come critico o generale quando viene accettato.

## 7. Esempio

Vedi [`examples/session-core.ari.yaml`](https://sassarini-marco.github.io/ari/examples/session-core.ari.yaml).

## 8. Cosa il manifest non contiene

Alcune informazioni le emettono **i registry, mai chi pubblica**, come attestazioni firmate il cui soggetto è il digest SHA-256 della forma JSON canonica del manifest.

| Attestazione | Contenuto |
|---|---|
| Livello di fiducia | 0 pubblicato e firmato, 1 analisi automatica superata, 2 test avversariali superati senza exploit riproducibili, 3 audit indipendente e manutenzione garantita. |
| Prove di verifica | Report delle analisi, riproduzioni di exploit, report di audit. |
| Stato di revoca | Se il componente è revocato, e perché. |
| Esiti delle integrazioni | Statistiche su come sono andate le integrazioni. |

Il formato delle attestazioni sarà definito in una specifica collegata.

## 9. Versioni di questa specifica

`ari` segue la forma `MAJOR.MINOR`. Le versioni minori aggiungono solo campi facoltativi, mentre quelle maggiori possono rompere la compatibilità. I consumatori MUST rifiutare manifest con una versione maggiore sconosciuta.

## 10. Domande aperte

1. Verifica del namespace: solo DNS, o anche identità delle piattaforme di codice?
2. `capabilities` dovrebbe permettere di dichiarare esplicitamente cosa il componente *non* fa, così che gli agenti non presumano più di quanto offre?
3. Forma JSON canonica per i digest. Il candidato attuale è JCS (RFC 8785).
4. Come esprimere gli invarianti in modo che i loro controlli siano portabili tra linguaggi?
5. La politica minima di firma per ogni livello di fiducia, e quando richiedere solo firme post-quantistiche.
