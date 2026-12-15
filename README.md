# study-flow

A Smart Study, Exam & DSA Revision Hub built in **Java**, combining Data Structures & Algorithms (DSA) with a Database (DBMS).

## Planned Features
- **Exam & Assignment Priority Scheduler (`PriorityQueue`):** Ranks upcoming deadlines by urgency, difficulty, and marks weightage.
- **DSA & Error Vault (`Trie` + `HashMap`):** Save coding notes, common bugs, and solutions with instant prefix autocomplete and tag filtering.
- **Spaced-Repetition Revision Queue:** Schedules weak DSA topics for revision sooner.
- **Database Persistence (v2):** Stores tasks and notes in SQLite using SQL & JDBC.

## Project Structure
```text
study-flow/
├── .gitignore
├── README.md
└── src/
    └── Main.java
```

## How to Run
```powershell
javac -d out src/Main.java
java -cp out Main
```
