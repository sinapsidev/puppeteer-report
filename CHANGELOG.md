# Change Log
=========
09-12-2026 *(1.37.0)*
-----------------------------
- feat(made-by): aumenta dimensione logo a 25px (Refs: Rich. 2026/726)
- fix posizionamento `made by`
- feat(made-by): aggiunge il parametro `madeBy` nel body della richiesta (Refs: Rich. 2026/726)
- feat(logo-sinapsi)!: aggiunge dicitura con logo Sinapsi di default (Refs: Rich. 2026/726)

1.36.0 28/10/2026
-----------------------------
- fix(immagine-report): sistema la generazione del report con immagine (Refs: Rich. 2026/935)
- fix(style-source): imposta il dominio di produzione come origine per lo stylesheet (Refs: Int. 2026/2482)

1.34.0 27-04-2026
- fix(eliminazione-file-temporanei): Implementa l'eliminazione di file temporanei (Refs: Int. 2026/1964)

1.33.0 - 09/02/2026
- Feat: gestione id record multipli in anteprima stampa e stampa report(Rif.Int.: 2025/ 4394)
- feat: gestione dati viste multipli id records (Rif.Int.: 2025/ 4394)
- fix: corretto comportamento dello scope duplicato tra directives
- feat: gestione campi scheda per id records (Rif.Int.: 2025/ 5095)
- fix: applicazione stili nel footer (Rif.Int.: 2025/4927 e 2025/4928)
- feat: correzione directive per allegare immagini della galleria documenti (Rif.Int. 2026/ 34)

1.32.0 - 28/10/2025
- fix: reports: ripristino ripetizione header e contenuto in interruzione pagine (Rif. Int. 2025/ 4393)

1.31.0 - 28/10/2025
- fix(#4330): sistema  stili in pagine report

1.30.0 - 22/10/2025
- Feat: possibilità di inserire stile css proveniente da client (Rif.Int. 2025/ 4116)

1.29.0 - 26/06/2025
- aggiorna Jenkinsfile per ECR

1.28.0 - 04/04/2025
- test add argument --disable-gpu

1.27.0 - 30/01/2025

- aggiunge path nei config di puppeteer

1.26.0 - 06/08/2024

- fix printMode

1.25.0 - 02/07/2024

- fix lettura id record da ng-repeat per galleria documenti

1.24.0 - 25/06/2024

- permette di filtrare una vista per galleria con id record custom

1.23.0 - 11/06/2024

- fix: sistema immagini report (Rif Int 2024/2067)

1.22.0 - 28/05/2024

- fix: evita che elementi finiscano sotto il footer

1.21.0 - 15/05/2024

- Cambia url preview

1.20.0 - 09/05/2024

- Aggiunta app client direttamente dentro puppeteer

1.19.0 - 09/05/2024

- Aggiunto cluster di puppeteer
- Aggiunte opzioni puppeteer
- Aggiunto monitoring parametrico
- Aggiunge gestione "avoid-break" per interruzione di pagina
- rimossa v2 parametrica

1.18.0 - 23/04/2024

- applica break-inside: avoid al div che wrappa i vari elementi

1.17.0 - 19/04/2024

- sistema gestione timezone (Rif Int 2024/1466)
- aggiunge gestione async

  1.16.0 - 09/04/2024

- aggiunge try/catch in set timezone

  1.15.0 - 08/04/2024

- downgrade puppeteer
- Aggiunto Logging network url
- Aggiunta autenticazione tra servizi

  1.14.0 - 03/04/2024

- Aggiunto pool di browsers
- aggiunto timeout in uscita

  1.13.0 - 02/04/2024

- Migliorati log e gestione timeout

  1.12.2 - 26/03/2024

- Aggiunto finally per chiusura browser
- aggiornato node
- updated puppeteer

  1.10.2 - 23/06/2023

- aggiunto timeout 0 in config printToPDF

  1.10.0-1.10.1 - 16/02/2023

---

- gestione loginv2

  1.9.0 - 27/07/2022

---

- stampa report come immagini

  1.8.0 - 29/06/2022

---

- gestione campi editabili

  1.7.0 - 25/05/2022

---

- fix loginV2

  1.6.0 - 30/11/2021

---

- refactoring
- aggiunta test unitari
- gestione loginV2

  1.5.0 - 23/09/2021

---

- migliorato caricamento immagini

  1.4.0 - 21/09/2021

---

- fix selettori per migliorare tempi caricamento e timeout

  1.3.0 - 09/09/2021

---

- fix a capo testo da logica
- gestione numeri di pagina
- fix tabelle con bordo

  1.2.0 - 20/07/2021

---

- fix a capo testo da logica

  1.1.0 - 17/06/2021

---

- nuova gestione login servizio

  1.0.1 - 27/05/2021

---

- imposta temporaneamente a Europe/Rome il timezone per risolvere problema di stampa date

  1.0.0 - 20/07/2020

---

- Release iniziale per deploy su Nexus Docker
