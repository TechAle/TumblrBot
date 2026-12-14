---
name: Tumblr Bot
tagline: Un blog che si aggiorna da solo
description: Bot Python con Selenium, login multi-account, post da un archivio di citazioni, like e reblog per tag, orari programmati e credenziali cifrate con Fernet. Il mio primo progetto grande, 900 righe.
highlight: Selenium · multi-account · Fernet
stack:
  linguaggi: [Python]
  automazione: [Selenium]
types: [tool, automation]
priority: 5
status: finished
start_date: 2019-08
end_date: 2020-10
---

Un bot che tiene vivo un blog Tumblr da solo, tra citazioni, like, reblog e orari programmati.

## Contesto

È il mio primo progetto "grande": novecento righe di Python scritte tra il 2019 e il 2020, quando ancora non sapevo cosa fosse un framework e Tumblr non offriva un'API accessibile a chi voleva solo automatizzare il proprio blog.

La scelta è stata quindi obbligata: pilotare il browser. Il bot apre Firefox, fa il login e usa l'interfaccia come farebbe una persona, solo molto più veloce.

## Il mio ruolo

Progetto personale, interamente mio: l'automazione del browser, la gestione degli account, lo scheduler, la cifratura dei dati e il piccolo scraper che raccoglie le citazioni da pubblicare.

## Cosa fa

- **Login multi-account**: legge gli account salvati, mostra l'elenco e permette di scegliere con quale entrare.
- **Captcha**: se Tumblr lo chiede, il bot si ferma e aspetta che venga risolto a mano, poi riprende.
- **Post**: pubblica citazioni pescate da un archivio di 366 frasi, raccolte da Wikiquote con `post_create.py`.
- **Like e reblog**: scorre le pagine dei tag che gli interessano e interagisce con i post.
- **Orari programmati**: una lista di orari (`HH:MM,azione`) dice cosa fare e quando; il ciclo confronta l'ora corrente e lancia l'azione giusta.
- **Richieste manuali**: un thread separato ascolta una coda, così si può chiedere un'azione mentre il bot sta già girando.

## Architettura

Un file principale da novecento righe, con una classe `TumblrBot` che contiene classi annidate: `Start_main` per login e avvio, `Settings_main` per il menu e la configurazione, `Bot_Class` per le azioni vere (like, reblog, post). Le funzioni di supporto gestiscono l'ordinamento dei tempi, i menu da terminale e la lettura/scrittura dei file.

I dati stanno in `Data/`: le credenziali e le informazioni personali sono cifrate con **Fernet**, e la chiave è in un file separato. Le citazioni sono in `Text/sentenc.txt`, un file di testo semplice.

## Scelte tecniche

- **Selenium perché non c'era alternativa**: senza API, l'unico modo per automatizzare era guidare il browser. Il costo è la fragilità: ogni cambio di interfaccia rompe lo script.
- **Credenziali cifrate**: le password non stanno in chiaro nel codice né nei file di configurazione. La chiave è separata, quindi copiare la cartella dei dati non basta per leggerli.
- **Le citazioni sono un file**: il bot non inventa contenuti, li pesca da un archivio; cambiare l'archivio cambia il blog senza toccare il codice.
- **Scheduler a stringhe**: un orario nel formato `HH:MM` e un'azione, confrontati ogni minuto. Semplice da leggere e da modificare, senza dipendenze.
- **Thread per le richieste manuali**: il ciclo principale non si blocca mentre aspetta un comando.

## Stato e limiti

Progetto concluso: Tumblr è cambiato, e un'automazione basata sull'interfaccia invecchia in fretta.

L'architettura non è ottimale, e con il senno di poi è la cosa più evidente: un file unico da novecento righe, con classi annidate e responsabilità mescolate. È uno dei miei primi progetti, e si vede; oggi lo dividerei in moduli e separerei l'automazione del browser dalla logica del blog.

Gli altri limiti, che sono la parte che mi ha insegnato di più: dipende dal DOM della pagina, quindi si rompe a ogni restyling; il captcha richiede un intervento umano; viola i termini d'uso della piattaforma, ed è il motivo per cui non lo userei oggi; e nel codice è rimasta una coppia di credenziali di esempio, che va tolta.
