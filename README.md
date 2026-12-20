# Corsi Due Ponti Sporting Club

Orari dei corsi del Due Ponti Sporting Club in formato JSON, ricavati ogni giorno dal
planning ufficiale (PDF) pubblicato su <https://www.duepontisportingclub.it/#corsi>.

- **Dati:** [`corsi.json`](corsi.json) sul branch `master`
  (`https://raw.githubusercontent.com/Enzo9191/QR2Ponti_Corsi/master/corsi.json`)
- **Aggiornamento:** GitHub Actions ogni giorno alle 04:17 UTC ([workflow](.github/workflows/aggiorna-corsi.yml)).
  Il file cambia solo quando cambia il PDF sul sito.
- **Festività:** [`festivita.json`](festivita.json)
  (`https://raw.githubusercontent.com/Enzo9191/QR2Ponti_Corsi/master/festivita.json`), vedi sotto.
- **Lettura del PDF:** [`scripts/aggiorna_corsi.py`](scripts/aggiorna_corsi.py), parsing deterministico
  delle tabelle (nessuna AI).

## Stato e codici di errore

`corsi.json` contiene sempre l'ultima versione valida delle lezioni. Se la lettura fallisce,
`status.ok` diventa `false` e `status.code` indica il motivo:

| Codice | Significato |
|---|---|
| `CORSI-E01-SITO-NON-RAGGIUNGIBILE` | Il sito del club non risponde |
| `CORSI-E02-PDF-NON-TROVATO-SUL-SITO` | Nella sezione corsi non c'è più il link al PDF del planning |
| `CORSI-E03-DOWNLOAD-PDF-FALLITO` | Il PDF non si scarica |
| `CORSI-E04-PDF-NON-LEGGIBILE` | Il file non è un PDF leggibile |
| `CORSI-E10-TABELLA-MANCANTE-<TABELLA>` | Una tabella (es. `SALA-RAINBOW`) non c'è più o ha cambiato titolo |
| `CORSI-E11-GIORNI-NON-TROVATI-<TABELLA>` | Non trovo l'intestazione LUNEDI…SABATO |
| `CORSI-E12-ORARI-NON-TROVATI-<TABELLA>` | Non trovo le etichette orarie a sinistra |
| `CORSI-E13-TABELLA-INCOMPLETA-<TABELLA>` | Lette troppo poche lezioni in una tabella |
| `CORSI-E20-ORARIO-NON-VALIDO-<TABELLA>` | Una lezione senza orario riconoscibile |
| `CORSI-E21-ORARIO-FUORI-RANGE` | Orario impossibile (es. fine prima dell'inizio) |
| `CORSI-E22-NOME-CORSO-NON-VALIDO` | Nome corso vuoto o anomalo |
| `CORSI-E23-GIORNI-FITNESS-INSUFFICIENTI` | Lezioni fitness solo in pochi giorni |
| `CORSI-E30-CALO-ANOMALO-LEZIONI` | Molte meno lezioni rispetto alla versione precedente |
| `CORSI-E99-ERRORE-IMPREVISTO` | Errore non previsto (dettaglio in `status.message`) |

## Festività (`festivita.json`)

Il PDF contiene la frase *"CHIUSURA SOLO IN OCCASIONE DELLE FESTIVITA' : NATALE, 1° DELL'ANNO,
SANTO STEFANO, PASQUA E FERRAGOSTO"*. Lo script la legge e scrive i giorni di chiusura del
circolo: in quei giorni non si fanno corsi.

- `days`: le date già calcolate (anno corrente e successivo), es.
  `{"date": "2027-03-28", "weekday": 7, "id": "pasqua", "name": "Pasqua"}`.
  All'app basta controllare se la data è presente in `days`.
- `rules`: le regole da cui derivano le date (`fixed` = giorno/mese, `easter` = Pasqua + `easterOffset`
  giorni, `date` = data con anno). Servono se l'app vuole calcolare anni oltre quelli in `days`.
- `source.text`: la frase così com'è nel PDF.
- Le date vengono ricalcolate a ogni esecuzione: a capodanno compare da sola la coppia di anni nuova.

| Codice | Significato |
|---|---|
| `FEST-E01-FRASE-CHIUSURE-NON-TROVATA` | Nel PDF non c'è più la frase delle chiusure |
| `FEST-E02-FESTIVITA-SCONOSCIUTA-<NOME>` | Nella frase c'è una festività che lo script non conosce (va aggiunta a `HOLIDAY_PATTERNS`) |
| `FEST-E03-DATA-NON-VALIDA` | Una data esplicita impossibile (es. 31/02) |
| `FEST-E04-PDF-NON-LEGGIBILE` | Il file non è un PDF leggibile |
| `FEST-E05-NESSUNA-FESTIVITA` | Frase trovata ma senza festività |
| `FEST-E99-ERRORE-IMPREVISTO` | Errore non previsto (dettaglio in `status.message`) |

In caso di errore restano le ultime regole valide (con le date aggiornate) e `status.ok` è `false`.

## Esecuzione locale

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/aggiorna_corsi.py            # scarica dal sito
.venv/bin/python scripts/aggiorna_corsi.py --pdf file.pdf --force   # test su un PDF locale
```
