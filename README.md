# 🌍 MD Hellas - Corporate Website

Un progetto front-end per la simulazione del sito web di "MD Hellas", un'agenzia che si occupa di reclutamento, tirocini e mobilità europea.

Questo progetto è stato sviluppato interamente con **HTML5**, **CSS3 (Vanilla)** e un pizzico di **JavaScript** per l'interattività di base. L'obiettivo principale è stato creare un sito web statico multipagina completamente responsivo, accessibile e facile da navigare, mantenendo un codice pulito e ben strutturato.

## 🗂️ Struttura del Sito (Le Pagine)

Il progetto è composto da 6 pagine principali, ognuna progettata con uno scopo specifico:

* 🏠 **`index.html` (Home):** La vetrina principale del sito. Include una sezione "Hero" accattivante e una griglia a carte (Cards) che riassume i servizi principali offerti dall'azienda (Recruitment, Internships, European Programs).
* 🏢 **`OUR_COMPANY.html` (Our Company):** Racconta la storia e i servizi dell'azienda. Utilizza un layout con una *sidebar* laterale "appiccicosa" (sticky) per facilitare la navigazione tra le varie sezioni della pagina (Staff, Location, Facilities).
* 🤝 **`recruiments.html` (Recruitments):** Dedicata alle opportunità di lavoro. Presenta informazioni sia per i candidati che per i datori di lavoro, utilizzando griglie di immagini e liste puntate personalizzate per evidenziare i vantaggi.
* 🎓 **`internship.html` (Internships):** Una pagina ricca di contenuti che descrive i programmi di tirocinio in Grecia. Include gallerie di immagini (Image Grids) per mostrare gli alloggi e le escursioni. Anche qui è presente la comoda sidebar di navigazione interna.
* 📞 **`contact.html` (Contact):** La pagina dei contatti. Presenta una griglia con icone per i recapiti (telefono, email, orari), i dettagli della sede aziendale e un **iframe di Google Maps** integrato per mostrare la posizione esatta.
* 🔒 **`privacy.html` (Privacy Policy):** Una pagina testuale formattata con cura per la leggibilità. Ho inserito una tabella (`<table>`) per organizzare le categorie di dati personali, dimostrando la capacità di gestire dati tabulari in HTML in modo chiaro.

## 🛠️ Sotto il Cofano: Il Mio Codice

Come sviluppatore alle prime armi, mi sono concentrato sull'uso delle best practice moderne del web design, senza affidarmi a framework esterni come Bootstrap o Tailwind.

Ecco i punti salienti della mia base di codice:

### 1. HTML Semantico

Ho utilizzato i tag semantici di HTML5 (`<nav>`, `<header>`, `<main>`, `<section>`, `<aside>`, `<footer>`) per garantire che il codice fosse leggibile, accessibile agli screen reader e ottimizzato per la SEO.

### 2. Architettura CSS Moderna (`style.css`)

* **Variabili CSS (Custom Properties):** Ho definito una radice `:root` all'inizio del file CSS per gestire la palette di colori (es. `--color-primary`, `--color-accent`), i font, le ombreggiature e i margini. Questo rende il sito estremamente facile da mantenere e modificare in futuro.
* **Flexbox & CSS Grid:** Ho abbandonato i vecchi metodi di posizionamento in favore di Flexbox (utilizzato per la Navbar e i layout fluidi) e CSS Grid (utilizzato per creare le griglie responsive delle "Cards" e delle gallerie fotografiche).
* **Design Responsivo (Mobile-First):** Tramite le Media Queries (`@media`), il sito si adatta perfettamente a qualsiasi dispositivo (desktop, tablet e smartphone). Sotto i 900px, i layout a due colonne diventano a singola colonna e la barra laterale si sposta in alto.
* **Scroll Fluido:** Ho implementato lo `scroll-behavior: smooth` su HTML per garantire una navigazione piacevole quando l'utente clicca sui link della sidebar.

### 3. JavaScript Vanilla per l'UI

Ho mantenuto JavaScript al minimo essenziale, utilizzandolo per migliorare l'esperienza utente sui dispositivi mobili. In fondo a ogni pagina, un piccolo script gestisce l'evento `click` sul pulsante "Hamburger" (`#hamburger`), aggiungendo o rimuovendo una classe per mostrare o nascondere il menu a discesa della navbar.

1. Clona questo repository.
2. Apri il file `index.html` in qualsiasi browser web moderno.
3. (Opzionale) Usa l'estensione "Live Server" su VS Code per vedere le modifiche in tempo reale.
