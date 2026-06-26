# Text Information Extractor

A beginner-friendly Python project that extracts useful information from raw text using Regular Expressions (Regex).

## Features

- Extract Email Addresses
- Extract Phone Numbers
- Extract Dates
- Clean text using Regex
- Display extracted information in a structured format

---

## Technologies Used

- Python
- re (Regular Expressions)

---

## Regex Patterns Used

### Email

```python
[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}
```

Matches:

- kunal@gmail.com
- support@company.org

---

### Phone Number

```python
(?:\+91[-\s]?)?[6-9]\d{9}
```

Matches:

- 9876543210
- +91 9876543211

---

### Date

```python
\b(?:\d{2}[/-]\d{2}[/-]\d{4}|\d{4}-\d{2}-\d{2})\b
```

Matches:

- 25/06/2026
- 26-06-2026
- 2026-07-15

---

### Text Cleaning

```python
re.sub(r"\s+", " ", text)
```

Removes extra spaces.

---

## Project Structure

```
Day-05-Regex-Text-Extractor/
│
├── text_extractor.py
├── sample_text.txt
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run

```bash
python text_extractor.py
```

---

## Sample Output

```
============================================================
TEXT INFORMATION EXTRACTOR
============================================================

📧 Email Addresses
------------------------------
kunal@gmail.com
student.ai2026@college.edu
support@company.org

📱 Phone Numbers
------------------------------
9876543210
+91 9876543211

📅 Dates
------------------------------
25/06/2026
26-06-2026
2026-07-15

Summary
------------------------------
Total Emails : 3
Total Phones : 2
Total Dates  : 3
```

## Learning Objectives

- Understand the `re` module
- Use `findall()`
- Use `sub()`
- Learn regex pattern matching
- Process and clean text efficiently
