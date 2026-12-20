# sat-punctuation-masterclass

<p align="center">
  <a href="https://github.com/Flynntaggart26"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://huggingface.co/Flynntaggart26"><img src="https://img.shields.io/badge/Hugging%20Face-Model-FF6C37?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face"></a>
</p>

<br />

# ðŸŽ¯ Digital SAT Punctuation & Grammar Workbook: 60 Hard â†’ Very Hard â†’ Extreme Questions

<p align="center">
  <a href="https://flynntaggart26.github.io/sat-punctuation-masterclass/"><img src="https://img.shields.io/badge/Live-Demo-1a365d?style=for-the-badge" alt="Live Demo"></a>
</p>

<br />

## ðŸ“– Project Overview

The **Digital SAT Punctuation & Grammar Workbook** is a comprehensive interactive tool designed for students aiming to excel in the Digital SAT Reading & Writing section. This workbook contains **60 carefully crafted questions** spanning **Hard â†’ Very Hard â†’ Extreme difficulty levels**, targeting students who want to push past R&W 750+.

**Live Demo**: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>

**Offline Use**: Download `index.html` and open in any modern browser. No installation or network required.

## ðŸ“ 60 Questions â€” 2 Parts

### Part A: Punctuation (Questions 1â€“30)

| Difficulty | Question Range | Topics Covered |
|------------|----------------|----------------|
| **Hard** | Q1â€“10 | Sentence boundaries, colon lists, singular possessive, FANBOYS, its/it's, serial comma, nonessential clauses, dashes |
| **Very Hard** | Q11â€“20 | Colon explanation, matching dashes, essential appositive, plural possessive, sentence boundary, no punctuation (comparison), that vs. which |
| **Extreme** | Q21â€“30 | Colon trap (verb/prep), pronoun (each/its), subordinator trap, intro absolute phrase, dash close with internal comma |

### Part B: Grammar (Questions 31â€“60)

| Difficulty | Question Range | Topics Covered |
|------------|----------------|----------------|
| **Hard** | Q31â€“40 | Subject-verb agreement, neither/nor agreement, number/a number, tense consistency, future perfect |
| **Very Hard** | Q41â€“50 | Correlatives, illogical comparison, transition, one of + that, conditional/subjunctive, concision |
| **Extreme** | Q51â€“60 | Inverted agreement + interrupter, tense + voice in sequence, logical comparison + possessive |

## âœ¨ Features

- **60 Comprehensive Questions**: Covering both Part A (Punctuation, Q1â€“30) and Part B (Grammar, Q31â€“60)
- **Progressive Difficulty**: Hard â†’ Very Hard â†’ Extreme across both parts
- **Interactive Interface**: Click options, reveal annotated answers with explanations
- **Difficulty Badges**: Color-coded (Hard=red, Very Hard=purple, Extreme=black)
- **Show/Hide All Answers**: Toggle all explanations
- **Student Info Header**: name, date, target R&W 750+, 70 min time limit
- **Print/PDF Mode**: Optimized for printing
- **Worksheet Generator**: `generate_worksheet.py` regenerates from question bank

## ðŸ› ï¸ Technology Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and semantic markup |
| **CSS3** | Styling, responsive design, print optimization |
| **Vanilla JavaScript** | Interactive functionality (toggle answers, option selection, print mode) |
| **Python** | `generate_worksheet.py` for regenerating workbook from question bank |
| **GitHub Pages** | Hosting the live demo |

## ðŸš€ Quick Start

### Online Usage
1. Visit the live site: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>
2. No installation required â€” works instantly in any modern browser

### Offline Usage
1. Download or clone this repository
2. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge)
3. No build step or dependencies required

### Regenerating/Modifying the Workbook
1. Edit the `QUESTIONS` list in `generate_worksheet.py`
2. Run: `python generate_worksheet.py`
3. Output: `SAT_Punctuation_Masterclass.html` (can be renamed to `index.html` for GitHub Pages)

## ðŸ“š Educational Lessons & Topics

### Punctuation Lessons (Part A)

**Hard Level (Q1â€“10):**
- **Sentence boundaries**: Understanding independent clauses and how to join them properly
- **Colon lists**: Using colons to introduce lists after complete sentences
- **Singular possessive**: Forming possessives with singular nouns (e.g., "curator's")
- **FANBOYS**: Using coordinating conjunctions (for, and, nor, but, or, yet, so) to join ICs
- **Its/It's**: Distinguishing between possessive "its" and contraction "it's"
- **Serial comma**: Using Oxford commas in three-item lists
- **Nonessential clauses**: Setting off nonessential information with commas
- **Dashes**: Using single dashes as colon equivalents for emphasis

**Very Hard Level (Q11â€“20):**
- **Colon explanation**: Using colons when an IC introduces an explanation or list
- **Matching dashes**: Ensuring dashes open and close properly, even with internal commas
- **Essential appositive**: Understanding when appositives are essential vs. nonessential
- **Plural possessive**: Forming possessives with plural nouns (e.g., "writers'")
- **Sentence boundary (no punctuation)**: Knowing when no punctuation is correct (comparisons with "more... than...")
- **Matching dash (which)**: Using dashes with "which" nonessential clauses
- **Colon result**: Using colons after ICs to introduce consequences
- **That vs. Which**: Restrictive vs. nonrelative clauses

**Extreme Level (Q21â€“30):**
- **Colon trap (verb/prep)**: Never using colons/dashes after verbs like "require," "want," "need"
- **Pronoun (each/its)**: "Each" is singular despite plural antecedents
- **Subordinator trap**: Starting with however/consequently/moreover creates comma splices; only "although" subordinates
- **Intro absolute phrase**: Phrases like "Its keys escrowed..." take commas, not semicolons
- **Dash close with internal comma**: Dash-opened parentheticals must close with dash, even with inner commas

### Grammar Lessons (Part B)

**Hard Level (Q31â€“40):**
- **Subject-verb agreement**: "Array of gauges" - singular subject, singular verb
- **Neither/nor agreement**: Verb agrees with nearest subject (proximity rule)
- **Number/a number**: "The number" is singular; "a number" is plural
- **Tense consistency**: Past-perfect needed for actions completed before another past event
- **Future perfect**: "Will have calibrated" by a future deadline

**Very Hard Level (Q41â€“50):**
- **Correlatives**: "Not only X but also Y" with matched forms
- **Illogical comparison**: Comparing like to like (spectrograms to spectrograms)
- **Transition**: "However" for contrast; "Moreover" for continuation; "For example" for instances
- **One of + that agreement**: "One of the reviews that confirm" - plural "that" refers to plural "reviews"
- **Conditional/subjunctive**: "If ... had been" for counterfactuals
- **Modifier placement**: Participles must attach to capable agents
- **Concision**: Remove redundant phrases ("annual yearly," "redundant duplication")

**Extreme Level (Q51â€“60):**
- **Inverted agreement + interrupter**: "Each cask" is singular; parentheticals don't change number
- **Tense + voice in sequence**: Lie/lay/lain vs. lay/laid/laid distinctions
- **Logical comparison + possessive**: "Exceeds that (ridership)" - elliptical comparison
- **Transition (concession chain)**: "Nevertheless" after concession
- **Parallelism in comparison**: Gerunds in series: "dredging, replanting, reestablishing"

## ðŸ’¡ How to Use This Workbook

### For Students
1. **Online**: Visit the live site for instant access
2. **Offline**: Open `index.html` in your browser
3. **Track Progress**: Fill in your student info (name, date, target R&W 750+, 70 min)
4. **Answer Questions**: Read the passage, select an option, click to reveal the answer
5. **Learn from Explanations**: Review the annotated answers to understand rules
6. **Print for Practice**: Use the print/PDF mode for paper-based practice

### For Teachers/Coaches
- Use as in-class practice material
- Assign specific difficulty levels based on student needs
- Print answer keys for grading
- Customize questions using `generate_worksheet.py`
- Track student progress through completed questions

## 📄 License

This project is **free for personal study use**.

- **Allowed**: Individual SAT preparation, educational use, personal study
- **Not Allowed**: Commercial redistribution without permission

For commercial use or redistribution, please contact the repository owner via GitHub.

## 📞 Contact

- **GitHub**: <https://github.com/Flynntaggart26>
- **Live Site**: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>
- **LinkedIn**: <https://linkedin.com/in/Flynntaggart26>
- **Hugging Face**: <https://huggingface.co/Flynntaggart26>

---

<p align="center">
  <sub>Built with ❤️ for Digital SAT preparation</sub>
</p>
