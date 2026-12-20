# 🎯 SAT Extreme Challenge — Punctuation + Grammar

<p align="center">
  <a href="https://github.com/Flynntaggart26/sat-punctuation-masterclass"><img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository"></a>
  <a href="https://flynntaggart26.github.io/sat-punctuation-masterclass/"><img src="https://img.shields.io/badge/Live-Demo-1a365d?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Live Demo"></a>
</p>

<br />
<br />

### 🌐 Live Site: https://flynntaggart26.github.io/sat-punctuation-masterclass/

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-single--file-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-styled-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>

<br />
<br />

## 📖 Project Overview

The **SAT Punctuation Masterclass** is a comprehensive interactive workbook designed for students aiming to excel in the Digital SAT Reading & Writing section. With **60 meticulously crafted questions** spanning Hard → Very Hard → Extreme difficulty levels, this tool helps students push past R&W 750+ by mastering punctuation and grammar conventions tested on the SAT.

**Live Demo**: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>

## ✨ Features

- **60 Comprehensive Questions**: Covering both Part A (Punctuation, Q1-30) and Part B (Grammar, Q31-60)
- **Progressive Difficulty**: Hard (Q1-10/Q31-40), Very Hard (Q11-20/Q41-50), Extreme (Q21-30/Q51-60)
- **Interactive**: Click options, reveal annotated answers with explanations
- **Difficulty Badges**: Color-coded (Hard=red, Very Hard=purple, Extreme=black)
- **Show/Hide All Answers** toggle
- **Student Info Header**: name, date, target R&W 750+, 70 min time limit
- **Print/PDF Mode**: Optimized for printing
- **Worksheet Generator**: `generate_worksheet.py` regenerates from question bank

## 📊 Question Breakdown

### **Part A: Punctuation (Questions 1–30)**

| Difficulty | Question Range | Topics Covered |
|------------|----------------|----------------|
| **Hard** | Q1–10 | Sentence boundaries, colon lists, singular possessive, dependent + independent clauses, FANBOYS, its/it's, serial comma, nonessential pairs, dash as colon, conjunctive adverbs |
| **Very Hard** | Q11–20 | Colon explanation, matching dashes, essential appositive, plural possessive, sentence boundary, no punctuation (comparison), matching dash (which), colon result, that vs. which, compound predicate, subject-verb long interrupter, nonessential name (both sides) |
| **Extreme** | Q21–30 | Colon trap (verb/prep), pronoun (each/its), subordinator trap, intro absolute phrase, dash close with internal comma, super-semicolons, boundary with demonstrative |

### **Part B: Grammar (Questions 31–60)**

| Difficulty | Question Range | Topics Covered |
|------------|----------------|----------------|
| **Hard** | Q31–40 | Subject-verb agreement, neither/nor agreement, number/a number, tense consistency, future perfect, pronoun clarity, each/agreement, who vs. which, dangling modifier, parallelism |
| **Very Hard** | Q41–50 | Correlatives, illogical comparison, transition, transition (cause), one of + that (agreement), conditional/subjunctive, modifier placement, concision, idiom (capable of), pronoun number (species data) |
| **Extreme** | Q51–60 | Inverted agreement + interrupter, tense + voice in sequence, logical comparison + possessive, transition (concession chain), parallelism in comparison, amount vs. number / fewer vs. less, between/among + pronoun case, dangling + tense hybrid, affect/effect, concision + redundancy hybrid |

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Structure and semantic markup |
| **CSS3** | Styling, responsive design, print optimization, color variables |
| **Vanilla JavaScript** | Interactive functionality (toggle answers, option selection, print mode) |
| **Python** | `generate_worksheet.py` for regenerating workbook from question bank |
| **GitHub Pages** | Hosting the live demo |

## 🚀 Quick Start

### **Online Usage**
1. Visit the live site: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>
2. No installation required — works instantly in any modern browser

### **Offline Usage**
1. Download or clone this repository
2. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge)
3. No build step or dependencies required

### **Regenerating/Modifying the Workbook**
1. Edit the `QUESTIONS` list in `generate_worksheet.py`
2. Run: `python generate_worksheet.py`
3. Output: `SAT_Punctuation_Masterclass.html` (can be renamed to `index.html` for GitHub Pages)

## 📸 Screenshots

<!-- Question Interface Screenshot (Streamlined Topbar) -->
<p align="center">
  <img src="https://via.placeholder.com/600x400/1a365d/ffffff?text=Question+Interface+Streamlined" alt="Question Interface" width="600"/>
</p>

<p align="center">
  <sub>Fig 1: Streamlined question interface with reduced-size topbar buttons (Show all answers + Print/PDF only, no redundant Hide button)</sub>
</p>

<!-- Answer Reveal Screenshot -->
<p align="center">
  <img src="https://via.placeholder.com/600x400/2b6cb0/ffffff?text=Answer+Reveal+Example" alt="Answer Reveal" width="600"/>
</p>

<p align="center">
  <sub>Fig 2: Answer reveal with annotated explanation and rule details</sub>
</p>

<!-- Answer Key Screenshot -->
<p align="center">
  <img src="https://via.placeholder.com/600x400/f8fafc/1a365d?text=Answer+Key+Example" alt="Answer Key" width="600"/>
</p>

<p align="center">
  <sub>Fig 3: Printable answer key table with question numbers, answers, and explanations</sub>
</p>

<!-- Mobile Responsive Screenshot -->
<p align="center">
  <img src="https://via.placeholder.com/350x500/1a365d/ffffff?text=Mobile+View" alt="Mobile View" width="350"/>
</p>

<p align="center">
  <sub>Fig 4: Responsive design on mobile devices (≤640px) with compact navigation</sub>
</p>

## 📦 Installation

Since this is a static HTML workbook, there's no traditional installation:

```bash
# Clone the repository
git clone https://github.com/Flynntaggart26/sat-punctuation-masterclass.git

# Or download as ZIP from GitHub
# Open index.html in your browser
```

## 📖 Usage

### **Starting the Workbook**
1. Open `index.html` in your browser
2. Fill in your student info (name, date, target, time)
3. Navigate through questions using the interactive interface
4. Click options to select your answer
5. Use "Show answer" to reveal explanations
6. Use "Show all answers" / "Hide all answers" to toggle visibility
7. Click "Print / PDF" for printer-friendly output

### **Generating a New Worksheet**
```bash
python generate_worksheet.py
# Output: SAT_Punctuation_Masterclass.html
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, fork the repo, and create pull requests for:

- Additional questions (punctuation or grammar)
- Improved explanations
- Bug fixes
- Feature enhancements
- Better documentation

## 📄 License

This project is **free for personal study use**. 

Feel free to use this workbook for individual SAT preparation. For commercial use or redistribution, please contact the repository owner.

## 📞 Contact

- **GitHub**: <https://github.com/Flynntaggart26>
- **Live Site**: <https://flynntaggart26.github.io/sat-punctuation-masterclass/>

---

<p align="center">
  <sub>Built with ❤️ for Digital SAT preparation</sub>
</p>