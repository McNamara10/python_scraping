# Web Scraping di una Libreria Online

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/McNamara10/python_scraping/blob/main/Scraping_delle_pagine_di_una_libreria_online.ipynb)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![requests](https://img.shields.io/badge/requests-HTTP-green)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup4-Parsing-green)
![pandas](https://img.shields.io/badge/pandas-CSV-150458?logo=pandas&logoColor=white)

Progetto didattico di **Data Engineering** — raccolta automatica dei dati di 1000 libri dal sito demo [books.toscrape.com](https://books.toscrape.com/) tramite web scraping in Python.

---

## Obiettivo

Estrarre in modo automatico e strutturato i dati di tutti i libri presenti nel sito (titolo, valutazione, prezzo, disponibilità) e salvarli in un file CSV pronto per l'analisi.

---

## Stack tecnologico

| Libreria | Ruolo |
|----------|-------|
| `requests` | Richieste HTTP con Session riutilizzabile e retry logic |
| `BeautifulSoup` | Parsing HTML e navigazione del DOM |
| `pandas` | Strutturazione e salvataggio dei dati in CSV |
| `urllib.robotparser` | Verifica del file `robots.txt` prima dello scraping |
| `time` / `random` | Rate limiting con pause randomizzate tra le richieste |

---

## Funzionalità principali

- **Verifica etica**: controlla il file `robots.txt` tramite `RobotFileParser` prima di iniziare
- **Session HTTP**: usa `requests.Session` per riutilizzare la connessione TCP tra le 50 pagine
- **Retry logic**: ogni pagina ha fino a 3 tentativi con pausa automatica in caso di errore
- **Rate limiting**: pausa randomizzata tra 1 e 3 secondi per rispettare il server
- **Fault tolerance**: salvataggio progressivo su file CSV temporaneo (checkpoint per pagina)
- **Data quality check**: verifica finale che il conteggio corrisponda ai 1000 libri attesi
- **Dati puliti**: prezzi convertiti in `float`, valutazioni in `int`, pronto per l'analisi

---

## Output

Il file `books.csv` contiene 1000 righe con le seguenti colonne:

| Colonna | Tipo | Esempio |
|---------|------|---------|
| Titolo del libro | string | `A Light in the Attic` |
| Valutazione in stelle | int (1-5) | `3` |
| Prezzo del libro | float (£) | `51.77` |
| Disponibilità | string | `In stock` |

---

## Struttura del progetto

```
├── Scraping_delle_pagine_di_una_libreria_online.ipynb   # Notebook principale
├── .gitignore
└── README.md
```

---

## Come eseguire il progetto

### Prerequisiti

```bash
pip install requests beautifulsoup4 pandas
```

### Esecuzione

Aprire il notebook `Scraping_delle_pagine_di_una_libreria_online.ipynb` ed eseguire le celle in ordine.

Lo scraper:
1. Verifica il `robots.txt` del sito
2. Naviga tutte le 50 pagine del catalogo
3. Estrae i dati di ogni libro
4. Salva il file `books.csv` nella stessa cartella

---

## Riferimenti

- [requests — documentazione ufficiale](https://docs.python-requests.org/)
- [BeautifulSoup — documentazione ufficiale](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [urllib.robotparser — Python docs](https://docs.python.org/3/library/urllib.robotparser.html)
- [Robots Exclusion Protocol](https://www.robotstxt.org/)
- [pandas — Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
