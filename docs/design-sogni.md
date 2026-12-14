# Documento di design — Mod dei Sogni (nome provvisorio)

> Mod Fabric per Minecraft Java. Tono: **mistico e horror elegante**.
> Regola d'oro: la paura nasce dal **familiare che è sbagliato**, mai da jumpscare, urla o sangue.

---

## 1. Come si entra e come funziona il sogno

- **Appena il giocatore si addormenta**, si "risveglia" subito nella **dimensione del sogno**, sdraiato sullo stesso letto.
- Il sogno è una copia della zona intorno al letto, con **raggio di 150 blocchi** (area di circa 300 × 300 blocchi).
- **Niente di ciò che succede nel sogno resta nel mondo reale**: blocchi rotti, oggetti spostati, tutto sparisce al risveglio.

### Nota tecnica sul raggio di 150 blocchi
- Copiare tutto in un colpo sarebbe pesante (circa 360 chunk). Soluzione: **copia "pigra"**, cioè ogni chunk del sogno viene copiato dal mondo reale solo quando il giocatore si avvicina abbastanza da vederlo.
- Così il sogno si apre subito e il raggio di 150 blocchi non è un problema.

## 1b. Il bordo del sogno (niente claustrofobia)

- **Nebbia viola lontana**: il bordo non si vede mai, il mondo sembra infinito.
- **Avvertimento** (da circa 130 blocchi dal letto): il terreno inizia a tremare con piccole particelle e suoni sordi. È un segnale onesto, non una trappola.
- **Oltre i 150 blocchi**: i blocchi sotto i piedi del giocatore **cadono nel vuoto** e il giocatore precipita.
- **Atterraggio**: il giocatore cade **dritto sul suo letto** nel sogno, senza danni.
- **Il cartello**: accanto al letto compare un cartello. La frase cambia a ogni caduta, sempre più inquietante:
  1. "Dove vai? Non è finita qui."
  2. "Di nuovo?"
  3. "Il letto ti aspetta sempre."
  4. "Smetti di scappare."
- Il cartello (come tutto il resto) non esiste nel mondo reale.

## 2. Il cielo e la luce

| Elemento | Comportamento | Note tecniche |
|---|---|---|
| Ora | Sempre notte | Tempo bloccato nella dimensione del sogno |
| Luna | Sempre piena, alone **leggermente violaceo** | Colore del cielo/nebbia personalizzato |
| Luce lunare | Illumina **pochissimo** | Luce ambientale della dimensione quasi a zero |
| Blocchi luminosi | Illuminano **2 volte di meno** (es. torcia 14 → 7) | Modifica del livello di luce solo nel sogno |

## 3. La stanza che non finisce

- **Condizione:** il giocatore dorme in una **stanza chiusa** (la mod controlla che lo spazio attorno al letto sia delimitato da muri, pavimento e soffitto).
- **Effetto:** uscendo dalla porta ci si ritrova di nuovo nella stessa stanza. All'infinito.
- **Uscita:** il loop si spezza solo **rompendo un blocco** della stanza e uscendo dal buco.
- **Al risveglio:** la rottura non esiste.
- **Se la stanza non è chiusa:** il sogno parte direttamente fuori, senza loop.
- _Idea di rinforzo (facoltativa):_ a ogni giro del loop la stanza cambia un dettaglio (un quadro in meno, il letto spostato di un blocco, una candela in più).

## 4. Gli animali

- Leggermente **luminosi**, con un alone morbido fatto di particelle (NON l'effetto "Glowing" di Minecraft, che disegna un contorno bianco attraverso i muri e sembra economico).
- **Stanchi, quasi esausti:** si muovono lentissimi, testa bassa, si fermano spesso, ogni tanto emettono versi più gravi e lenti.
- Non scappano e non reagiscono al giocatore.

## 5. Il mare: plancton bioluminescente

- Nell'acqua, soprattutto vicino alla superficie e lungo le rive, piccole **luci azzurro-ciano** che si accendono a chiazze.
- Si **intensificano** quando il giocatore nuota o cammina vicino all'acqua (come il plancton vero che si illumina quando viene mosso).
- Contrasto voluto con la luna violacea: il viola sopra, il ciano sotto. È l'unica luce "viva" e bella del sogno.

## 6. Il suono

- **Dischi musicali:** suonano **lentissimi e gravi** (in Minecraft abbassare il tono rallenta anche la velocità: è esattamente l'effetto voluto).
- **Niente silenzio totale né eco dei passi** (scartati).
- **Musica di sottofondo favolosa e mistica** (fonte da decidere, vedi sezione 6b).

## 6b. La musica del sogno — opzioni

| Opzione | Come | Pro | Contro |
|---|---|---|---|
| **A. Musica generata in gioco** | La mod compone dal vivo note lente con gli strumenti di Minecraft (campana, carillon, arpa), con toni bassi e pause lunghe | Gratis, legalmente pulita, unica, non si ripete mai | Suono più "minimale" |
| **B. Brano con licenza libera (CC0)** | Un brano mistico preso da siti come OpenGameArt o Freesound | Suono più ricco e orchestrale | Bisogna controllare bene la licenza; si ripete |
| **C. Musica composta da te** | Con un programma gratuito (es. LMMS o BandLab) | 100% originale, la firma della mod | Richiede tempo e un po' di orecchio |

## 7. I dettagli sbagliati (tutti)

### Oggetti della casa
- **Quadri capovolti** (all'ingiù).
- **Cartelli** con frasi diverse da quelle scritte dal giocatore, come se qualcuno rispondesse. Esempi:
  - "Sei tornato."
  - "Non era così, prima."
  - "Chi ha chiuso la porta?"
  - "Dormi ancora."
  - Il testo originale del giocatore, ma **scritto al contrario**.
- **Casse** che contengono oggetti che il giocatore **non ha mai avuto** (pochi, strani, mai utili: una bussola rotta, un libro vuoto, una mappa).
- **Libri** scritti dal giocatore: pagine bianche, oppure una sola riga ripetuta.
- **Letti**: tutti già "occupati" tranne quello da cui sei partito.

### Strumenti e interfaccia
- **Coordinate** (schermata F3) che mostrano "???".
- **Mappe** che disegnano posti che non esistono.
- **Bussola** che punta sempre verso il letto da cui sei entrato.
- **Orologio** che gira al contrario.
- Il **nome del giocatore** nella lista dei giocatori scritto con una lettera sbagliata.

### Mondo
- Il **fumo** dei fuochi da campo scende invece di salire.
- Le **porte** si richiudono piano dopo che le apri.
- Le **foglie** non fanno rumore quando le rompi.

## 8. Domande aperte (da decidere)

1. ~~Il sogno che marcisce~~ → scartato.
2. **Come ci si sveglia?** (cadere dal bordo riporta al letto, quindi serve un altro modo: es. dormire nel letto del sogno, dopo un tempo fisso, all'alba che non arriva mai...)
3. ~~Il bordo del sogno~~ → deciso (vedi 1b).
4. ~~Silenzio totale ed eco dei passi~~ → scartati, al loro posto musica mistica.
5. ~~La Presenza~~ → rimandata alla versione 2.
6. **Fonte della musica:** A, B o C (vedi 6b)?

## 9. Strati futuri (versione 2+)

- La Presenza: un tuo eco che ti osserva da lontano e sparisce se lo guardi.
- Echi dei ricordi (momenti importanti rivissuti come fantasmi).
- Cielo di stelle-ricordo (remix delle costellazioni).
- Cielo specchiato con la base capovolta.
- Elementi magici legati al sogno (da progettare).
