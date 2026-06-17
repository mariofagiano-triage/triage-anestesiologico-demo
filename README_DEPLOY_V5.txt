# ============================================================
# Nome file: README_DEPLOY_V5.txt
# Percorso previsto: repository GitHub triage-anestesiologico-demo
# Versione: V5
# Progetto: TRIAGE_ANESTESIOLOGICO_DEMO_WEB
# Moduli collegati: app_V5.py, requirements.txt, Procfile
# Dipendenze essenziali: Flask, gunicorn, Render
# ============================================================

TRIAGE ANESTESIOLOGICO DEMO WEB V5
==================================

Demo pubblica con dati finti, pensata per convincere collaboratori e direzione.

NON contiene dati sanitari reali.
NON usa Dropbox reale.
NON usa rete clinica.
NON è una versione clinica definitiva.

FUNZIONI V5
===========

1. Schermata iniziale con due accessi:
   - Accesso anestesista
   - Accesso direzione/admin

2. Workflow anestesista passo-passo:
   - elenco pazienti
   - scheda paziente
   - PDF simulato
   - ASA
   - decisione
   - motivazione guidata
   - riepilogo
   - salvataggio demo

3. PDF sempre consultabile:
   - pulsante flottante "PDF" nelle schermate operative
   - apertura in overlay
   - chiusura con ritorno alla schermata in cui l'anestesista era rimasto

4. Motivazioni dinamiche:
   - elenco motivi iniziale
   - se viene selezionato "Altro", si può scrivere un nuovo motivo
   - nella demo il motivo resta disponibile durante la sessione
   - nella versione reale verrà salvato in database

5. Dashboard direzione/admin:
   - pazienti inviati
   - valutati
   - integrazioni
   - rinvii
   - distribuzione ASA
   - motivi frequenti
   - tempi medi per anestesista

FILE DA CARICARE SU GITHUB
==========================

Caricare nella root del repository:

app_V5.py
requirements.txt
Procfile
README_DEPLOY_V5.txt

PUBBLICAZIONE SU RENDER
=======================

1. Entrare su Render.
2. New +.
3. Web Service.
4. Collegare il repository GitHub.
5. Selezionare il repository triage-anestesiologico-demo.

Impostazioni Render:

Name:
triage-anestesiologico-demo

Environment:
Python 3

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app_V5:app

Instance:
Free

Dopo il deploy Render genererà un link pubblico tipo:
https://triage-anestesiologico-demo.onrender.com

NOTE IMPORTANTI
===============

Questa demo è fatta per convincere collaboratori e direzione.
Non deve essere usata con dati reali.

La versione clinica futura dovrà aggiungere:
- login vero
- ruoli
- link sicuri
- scadenza link
- audit log
- database persistente
- sicurezza e privacy
- eventuale integrazione Dropbox reale
- confronto con responsabile IT clinica
