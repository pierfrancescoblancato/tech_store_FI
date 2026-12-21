# Electronics Store Management (C)

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

### Description

A console program written in C to manage the products of an electronics store. It stores up to 100 products in a fixed-size array and offers a text menu to add, view, search and update products, register sales, restock, and compute warehouse statistics. Input is validated, and product status follows stock levels.

It was developed as a team exam project (assignment no. 4, "Electronics store management").

#### Team

| Contributor | Functions |
|-------------|-----------|
| Mirko Di Natale | `clearBuffer`, `pause`, `printMenu`, N1 insert, N6 status, N12 average price |
| Pierfrancesco Blancato | `readInt`, `readRange`, `intToFloat`, N2 show all, N5 quantity, N10 count by category |
| Marco Ventimiglia | N3 search, N3.5 print product, N7 register sale |
| Matteo Ventimiglia | N4 update price, N11 longest warranty |
| Gioele Marcinnò | N8 add stock, N9 total value |

### Features

| # | Menu option | What it does |
|---|-------------|--------------|
| 1 | Insert new product | Adds a product (ID, name, brand, category, price, quantity, warranty). The ID must be unique. |
| 2 | Show all products | Prints a formatted table of all products |
| 3 | Search product by code | Shows the full details of one product |
| 4 | Update price | Changes the price of a product |
| 5 | Update available quantity | Sets a new quantity and updates the status |
| 6 | Update product status | Sets a product as available or not available |
| 7 | Register sale | Subtracts stock only if enough is available and prints the total |
| 8 | Add stock | Adds new goods to an existing product |
| 9 | Total warehouse value | Sum of price × quantity for all products |
| 10 | Count by category | Counts products in a category (case-insensitive) |
| 11 | Longest warranty | Finds the product with the longest warranty |
| 12 | Average price | Average price per item, weighted by quantity in stock |
| 13 | Exit | Closes the program |

### Tech stack

C · GCC

### Project structure

Everything is in a single file, `tech_store_fi/completeExam.c`, organised in sections:
- **Base I/O utilities**: `clearBuffer`, `pause`, `readInt`, `readRange`, `intToFloat`
- **Shared helpers**: `isWarehouseEmpty`, `findAndValidate`, `updateStatusByQuantity`, `printStatusLabel`, `readProductCode`
- **Menu**: `printMenu`
- **Feature functions**: one per menu option (N1 to N12)
- **Main loop**: `runApplication` and `main`

`functionByBlancatoP.c` is an earlier standalone test file with one contributor's functions and hardcoded sample data. The final program is `completeExam.c`.

### Requirements

GCC (or another C compiler) on Linux or macOS.

### Installation and usage

```bash
git clone https://github.com/pierfrancescoblancato/tech_store_FI.git
cd tech_store_FI/tech_store_fi
gcc completeExam.c -o completeExam
./completeExam
```
If your compiler reports `strcasecmp` as undeclared, add `#include <strings.h>` at the top of the file.

### How it works

#### Data model

```c
typedef struct {
    int   id;
    char  name[50];
    char  brand[50];
    char  category[50];
    float price;
    int   quantity;
    int   warranty;   // months
    bool  status;     // true = available, false = not available
} Product;
```
The number of stored products is tracked by a counter (`currentCount`).

#### Usage notes

- **Prices are entered in cents** with no dots or commas (e.g. `1250` for 12.50 EUR).
- Name, brand and category are read with `%49s`, so they **cannot contain spaces**. Use `ThinkPad` or `ThinkPad_T14`, not `ThinkPad T14`.
- Product IDs range from 1 to 99999, quantities up to 99999, warranty up to 999 months.
- Status is updated automatically: quantity 0 means "Not Available".
- The program uses `system("clear")` and ANSI escape codes, so it is meant for Linux/macOS terminals. On Windows, replace `clear` with `cls`.

### Notes and known issues

- Data is kept in memory only and is lost when the program closes.
- `addStock` does not check that the new quantity stays within `MAX_QUANTITY`.
- The price is stored as `float`, which can introduce small rounding errors. Integer cents would be more precise.
- When status is set to "Available" in option 6, the program asks for a new quantity. If you enter 0, the product ends up "Not Available" again.

### License

Educational project.

---

## 🇮🇹 Italiano

### Descrizione

Programma da console in C per gestire i prodotti di un negozio di elettronica. Memorizza fino a 100 prodotti in un array di dimensione fissa e offre un menu testuale per inserire, visualizzare, cercare e modificare i prodotti, registrare vendite, caricare merce e calcolare statistiche sul magazzino. Gli input sono validati e lo stato del prodotto segue la giacenza.

È stato sviluppato come progetto d'esame di gruppo (traccia n. 4, "Gestione di un negozio di elettronica").

#### Team

| Componente | Funzioni |
|------------|----------|
| Mirko Di Natale | `clearBuffer`, `pause`, `printMenu`, N1 inserimento, N6 stato, N12 prezzo medio |
| Pierfrancesco Blancato | `readInt`, `readRange`, `intToFloat`, N2 mostra tutti, N5 quantità, N10 conteggio per categoria |
| Marco Ventimiglia | N3 ricerca, N3.5 stampa prodotto, N7 registra vendita |
| Matteo Ventimiglia | N4 aggiorna prezzo, N11 garanzia più lunga |
| Gioele Marcinnò | N8 carico merce, N9 valore totale |

### Funzionalità

| # | Voce di menu | Cosa fa |
|---|--------------|---------|
| 1 | Inserisci nuovo prodotto | Aggiunge un prodotto (ID, nome, marca, categoria, prezzo, quantità, garanzia). L'ID deve essere univoco. |
| 2 | Mostra tutti i prodotti | Stampa una tabella formattata con tutti i prodotti |
| 3 | Cerca prodotto per codice | Mostra tutti i dati di un prodotto |
| 4 | Aggiorna prezzo | Modifica il prezzo di un prodotto |
| 5 | Aggiorna quantità disponibile | Imposta una nuova quantità e aggiorna lo stato |
| 6 | Aggiorna stato prodotto | Imposta il prodotto come disponibile o non disponibile |
| 7 | Registra vendita | Scala la giacenza solo se sufficiente e stampa il totale |
| 8 | Carica merce | Aggiunge merce a un prodotto esistente |
| 9 | Valore totale magazzino | Somma di prezzo × quantità di tutti i prodotti |
| 10 | Conta per categoria | Conta i prodotti di una categoria (senza distinzione tra maiuscole e minuscole) |
| 11 | Garanzia più lunga | Trova il prodotto con la garanzia più lunga |
| 12 | Prezzo medio | Prezzo medio per articolo, pesato sulla quantità in magazzino |
| 13 | Esci | Chiude il programma |

### Tecnologie

C · GCC

### Struttura del progetto

Tutto il codice è in un unico file, `tech_store_fi/completeExam.c`, organizzato in sezioni:
- **Utilità di input/output**: `clearBuffer`, `pause`, `readInt`, `readRange`, `intToFloat`
- **Funzioni di supporto**: `isWarehouseEmpty`, `findAndValidate`, `updateStatusByQuantity`, `printStatusLabel`, `readProductCode`
- **Menu**: `printMenu`
- **Funzioni delle opzioni**: una per ogni voce di menu (da N1 a N12)
- **Ciclo principale**: `runApplication` e `main`

`functionByBlancatoP.c` è un file di prova precedente, con le funzioni di un singolo componente e dati di esempio scritti nel codice. Il programma finale è `completeExam.c`.

### Requisiti

GCC (o un altro compilatore C) su Linux o macOS.

### Installazione e avvio

```bash
git clone https://github.com/pierfrancescoblancato/tech_store_FI.git
cd tech_store_FI/tech_store_fi
gcc completeExam.c -o completeExam
./completeExam
```
Se il compilatore segnala `strcasecmp` come non dichiarata, aggiungi `#include <strings.h>` in cima al file.

### Come funziona

#### Modello dei dati

```c
typedef struct {
    int   id;
    char  name[50];
    char  brand[50];
    char  category[50];
    float price;
    int   quantity;
    int   warranty;   // mesi
    bool  status;     // true = disponibile, false = non disponibile
} Product;
```
Il numero di prodotti presenti è gestito da un contatore (`currentCount`).

#### Note d'uso

- **I prezzi si inseriscono in centesimi**, senza punti né virgole (es. `1250` per 12,50 EUR).
- Nome, marca e categoria sono letti con `%49s`, quindi **non possono contenere spazi**. Usa `ThinkPad` o `ThinkPad_T14`, non `ThinkPad T14`.
- Gli ID vanno da 1 a 99999, le quantità fino a 99999, la garanzia fino a 999 mesi.
- Lo stato si aggiorna in automatico: quantità 0 significa "Non disponibile".
- Il programma usa `system("clear")` e codici ANSI, quindi è pensato per terminali Linux/macOS. Su Windows sostituisci `clear` con `cls`.

### Note e problemi noti

- I dati sono solo in memoria e si perdono alla chiusura del programma.
- `addStock` non controlla che la nuova quantità resti entro `MAX_QUANTITY`.
- Il prezzo è un `float`, che può causare piccoli errori di arrotondamento. Usare i centesimi come interi sarebbe più preciso.
- Quando nell'opzione 6 lo stato viene impostato su "Disponibile", il programma chiede una nuova quantità. Se inserisci 0, il prodotto torna "Non disponibile".

### Licenza

Progetto didattico.

---

## Contacts · Contatti

**Pierfrancesco Blancato**

- 📧 Email: [pierfrancescoblancato@gmail.com](mailto:pierfrancescoblancato@gmail.com)
- 💼 LinkedIn: [pierfrancesco-blancato](https://www.linkedin.com/in/pierfrancesco-blancato/)
- 🐙 GitHub: [pierfrancescoblancato](https://github.com/pierfrancescoblancato)
