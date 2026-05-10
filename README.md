# 🎬 CinemaApp – Sistem de gestionare a filmelor

## 📌 Descriere proiect

CinemaApp este o aplicație desktop dezvoltată în Java (Swing) care se conectează la o bază de date Oracle și permite gestionarea unui sistem de tip platformă de filme.

Aplicația permite:
- gestionarea clienților
- vizualizarea filmelor
- adăugarea de voturi și comentarii
- afișarea statisticilor (top film, recomandări)
- execuția de operații complexe prin PL/SQL

---

## 🧱 Tehnologii utilizate

- Java (Swing – interfață grafică)
- Oracle Database
- PL/SQL (proceduri, triggere)
- JDBC (conectare Java – Oracle)
- Maven (structurare proiect)

---

## 🗄️ Structura bazei de date

Baza de date conține următoarele tabele:

- **Clienti** – informații despre utilizatori
- **Filme** – lista filmelor disponibile
- **Actori** – actori din filme
- **Distributie** – relație filme–actori
- **Vizualizari** – istoricul vizionărilor
- **Voturi** – notele acordate filmelor
- **Comentarii** – feedback utilizatori
- **VersiuniFilm** – formate și limbi disponibile

Baza de date este normalizată și respectă relații de tip:
- 1-N (Clienti → Voturi)
- N-M (Filme ↔ Actori prin Distributie)

---

## ⚙️ Funcționalități implementate

### ✔️ Operații CRUD
- adăugare client
- afișare filme
- adăugare vot
- afișare clienți

### ✔️ Funcționalități avansate
- calcul automat rating film (trigger PL/SQL)
- validare date (ex: durata vizualizării)
- setare automată dată comentariu

### ✔️ Statistici
- ⭐ Top film (cel mai vizionat)
- ⭐ Rating mediu pe filme
- ⭐ Popularitate filme

---

## 🤖 Algoritm PL/SQL (nivel avansat)

### 🎯 Recomandări filme

Aplicația include un algoritm PL/SQL care recomandă filme pe baza categoriei:

- selectează filme din aceeași categorie
- ordonează după rating descrescător
- afișează recomandări relevante pentru utilizator

---

## 🖥️ Interfață grafică

Aplicația folosește Java Swing și include:
- butoane pentru acțiuni principale
- tabel pentru afișarea datelor
- dialoguri pentru input utilizator
- afișare rezultate din baza de date

---

## 🔥 Trigger-e implementate

- `trg_update_rating` – actualizează automat rating-ul filmului
- `trg_validare_durata` – validează durata vizionării
- `trg_data_comentariu` – completează automat data comentariului

---

## 📊 Proceduri PL/SQL

- `get_rating_film` – returnează rating-ul unui film
- `top_film` – afișează cel mai vizionat film
- `recomandari_filme` – generează recomandări

---

## 👨‍💻 Autor

Proiect realizat pentru disciplina **Sisteme de Gestiune a Bazelor de Date**
