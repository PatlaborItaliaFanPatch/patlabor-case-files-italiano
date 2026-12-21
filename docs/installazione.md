# Installazione

## Requisiti

- PC Windows.
- Copia originale di *PATLABOR the Case Files*.
- Pacchetto `PATLABOR-Case-Files-Italiano-v1.zip` scaricato dalla sezione Releases.

La patch è stata testata sulla **versione base PC**. Con la **patch recente** del gioco e su **Steam** non è ancora verificata.

## Procedura

1. Chiudi completamente il gioco.
2. Estrai lo ZIP in una cartella temporanea.
3. Apri la cartella di installazione del gioco.
   - Su Steam: **Libreria → PATLABOR the Case Files → tasto destro → Gestisci → Sfoglia i file locali**.
4. Entra in `Patlabor\Content\Paks\`.
5. Copia `Patlabor-Windows_P.pak` direttamente dentro `Paks`.
   - Non metterlo in `~mods`: nella prova effettuata non veniva letto.
6. Avvia il gioco e seleziona lingua **English**. I testi localizzati appariranno in italiano al posto dell'inglese.

## Disinstallazione / rollback

1. Chiudi il gioco.
2. Rimuovi `Patlabor-Windows_P.pak` da `Patlabor\Content\Paks\`.
3. Riavvia: i testi torneranno in inglese.

La patch non sostituisce file originali.

## Se qualcosa non funziona

- Controlla che il pak sia direttamente in `Content\Paks`, non in `~mods`.
- Controlla che la lingua selezionata sia **English**.
- Se il problema è iniziato dopo un aggiornamento del gioco, rimuovi il pak e segnala versione del gioco, piattaforma e screenshot seguendo [compatibilita-e-feedback.md](compatibilita-e-feedback.md).
- Su Steam, dopo aver rimosso il pak, puoi verificare l'integrità dei file del gioco dalle proprietà Steam.

## Checksum

SHA-256 di `Patlabor-Windows_P.pak`:

```text
11737e80cd8af05c78cd5422c214ba251910e9a6e932a5ea1c15350b2c4559e9
```
