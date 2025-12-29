# 🎬 Week 1: The Oscar Heist 🏆

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner%20to%20Advanced-orange)
![Duration](https://img.shields.io/badge/Duration-7%20Days-blue)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL-336791)

## 🎭 The Story

*Maya Chen, an investigative data journalist for "The Hollywood Analytics," receives an encrypted USB drive at her doorstep. Inside: a spreadsheet of Oscar-nominated films with cryptic notes: "The fix is in. Follow the money."*

*As she digs into decades of Academy Awards data, box office numbers, and production company financials, Maya uncovers a disturbing pattern. Certain films—despite mediocre reviews and poor box office performance—consistently win Oscars. These films share something in common: a network of producers, directors, and actors who repeatedly collaborate.*

*Is this coincidence, or is Hollywood's most prestigious award being systematically manipulated?*

**Your Mission:** Help Maya analyze the data, uncover the conspiracy, and expose the truth before the next Academy Awards ceremony.

---

## 📊 Datasets Required

This week uses three real-world datasets from Kaggle:

1. **TMDB Movies Dataset** (45,000+ movies)
   - Budget, revenue, release dates
   - Production companies, cast, crew
   - [Download from Kaggle →](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset)

2. **IMDb Top 1000 Movies**
   - Ratings, genres, directors
   - [Download from Kaggle →](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows)

3. **Academy Awards Dataset**
   - Historical Oscar winners and nominees (1927-2023)
   - [Download from Kaggle →](https://www.kaggle.com/datasets/unanimad/the-oscar-award)

**Setup Instructions:** See [SETUP.md](SETUP.md)

---

## 🗓️ Challenge Timeline

### Act 1: The Investigation Begins

#### [Day 1: The First Clue](challenges/day-01-first-clue/) 🔍
**Difficulty:** ⭐ Beginner  
**Concepts:** SELECT, WHERE, ORDER BY, Basic Aggregations  
**Story:** Maya discovers high-budget films that lost money but still won Oscars.

#### [Day 2: The Oscar Connection](challenges/day-02-oscar-connection/) 🎭
**Difficulty:** ⭐⭐ Beginner-Intermediate  
**Concepts:** JOINS, GROUP BY, HAVING  
**Story:** Connecting box office failures to Oscar nominations reveals a pattern.

---

### Act 2: Following the Money

#### [Day 3: The Studio System](challenges/day-03-studio-system/) 🏢
**Difficulty:** ⭐⭐⭐ Intermediate  
**Concepts:** Multiple JOINS, CTEs, CASE statements  
**Story:** Which production companies have suspiciously high "Oscar efficiency"?

#### [Day 4: The A-List Algorithm](challenges/day-04-alist-algorithm/) ⭐
**Difficulty:** ⭐⭐⭐ Intermediate  
**Concepts:** Window Functions (RANK, LAG, LEAD), PARTITION BY  
**Story:** A network of actors appears in multiple Oscar films every year.

---

### Interval: The Revelation

#### [Day 5: The Smoking Gun](challenges/day-05-smoking-gun/) 💥
**Difficulty:** ⭐⭐⭐⭐ Intermediate-Advanced  
**Concepts:** Recursive CTEs, Self-joins, Network Analysis  
**Story:** Maya uncovers a coordinated network of filmmakers gaming the system.

---

### Act 3: The Climax

#### [Day 6: The December Advantage](challenges/day-06-december-advantage/) 📅
**Difficulty:** ⭐⭐⭐⭐ Advanced  
**Concepts:** Date Functions, PIVOT, Statistical Analysis  
**Story:** All suspicious films release in November-December. Coincidence?

#### [Day 7: The Prediction Algorithm](challenges/day-07-prediction-algorithm/) 🎯
**Difficulty:** ⭐⭐⭐⭐⭐ Advanced  
**Concepts:** Complex CTEs, Weighted Scoring, Predictive Modeling  
**Story:** Build an algorithm to predict next year's Oscar nominees.

---

### Epilogue

#### [Bonus: The Guardian System](challenges/epilogue-guardian-system/) 🛡️
**Difficulty:** ⭐⭐⭐⭐⭐⭐ Expert  
**Concepts:** Views, Stored Procedures, Triggers, Automation  
**Story:** Create a system to detect Oscar manipulation in real-time.

---

## 🎯 Learning Objectives

By completing this week, you'll master:

- ✅ Basic SQL queries and filtering
- ✅ Multiple table joins (INNER, LEFT, SELF)
- ✅ Aggregate functions and grouping
- ✅ Window functions and analytics
- ✅ Common Table Expressions (CTEs)
- ✅ Date/time manipulation
- ✅ Pattern detection and fraud analysis
- ✅ Query optimization techniques
- ✅ Database views and stored procedures

---

## 🚀 Getting Started

### Prerequisites
- SQL environment (PostgreSQL recommended)
- Basic SQL knowledge helpful but not required
- Kaggle account (free) for datasets

### Quick Start
```bash