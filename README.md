# Ερωτηματολόγιο Οδοντιατρικής (στατικό webapp)

Στατικό web app (HTML/CSS/JavaScript) για:
- προβολή όλων των ερωτήσεων
- προσομοίωση εξέτασης 150 ερωτήσεων (50 από κάθε μάθημα)

## Μαθήματα
- Οδοντική Χειρουργική (`dental_surgery`)
- Περιοδοντολογία (`periodontology`)
- Ενδοδοντολογία (`endodontics`)

## Αρχεία
- `index.html`: UI
- `styles.css`: εμφάνιση
- `app.js`: λογική εφαρμογής
- `data/questions.json`: τράπεζα ερωτήσεων
- `data/questions-data.js`: offline έκδοση δεδομένων για άμεσο άνοιγμα με `file://`
- `tools/parse-questions.mjs`: parser από το αρχικό αρχείο κειμένου

## Εκτέλεση
Ανοίξτε απευθείας το `index.html` σε browser (desktop ή κινητό). Το app δουλεύει offline μέσω του `data/questions-data.js` χωρίς server.

Προαιρετικά, αν αλλάξετε το `data/questions.json`, αναδημιουργήστε το offline αρχείο:

```bash
cd /Users/amegkrampian/Workspace/exams/questionary-webapp
node -e "const fs=require('fs');const d=JSON.parse(fs.readFileSync('data/questions.json','utf8'));fs.writeFileSync('data/questions-data.js','window.QUESTIONS_DATA = '+JSON.stringify(d)+';\\n');"
```

## Σχήμα ερώτησης
Κάθε αντικείμενο στην `questions` έχει μορφή:

```json
{
  "id": 1,
  "courseId": "dental_surgery",
  "courseTitle": "ΟΔΟΝΤΙΚΗ ΧΕΙΡΟΥΓΙΚΗ",
  "courseQuestionNumber": 1,
  "question": "Κείμενο ερώτησης...",
  "options": ["Επιλογή A", "Επιλογή B", "Επιλογή C", "Επιλογή D", "Επιλογή E"],
  "correctIndex": null,
  "explanation": "",
  "source": ""
}
```

## Συμπλήρωση σωστών απαντήσεων
Το πεδίο `correctIndex` παίρνει τιμές:
- `0` για A
- `1` για B
- `2` για C
- `3` για D
- `4` για E

Μέχρι να συμπληρωθεί, παραμένει `null` και η εφαρμογή εμφανίζει ότι η σωστή απάντηση δεν έχει τεκμηριωθεί.

## Αναδημιουργία dataset από source αρχείο

```bash
node tools/parse-questions.mjs "<path-στο-source-αρχείο>"
```

Παράδειγμα για το παρόν workspace:

```bash
find /Users/amegkrampian/Workspace/exams -maxdepth 1 -mindepth 1 -type f -print0 | { IFS= read -r -d '' src; node tools/parse-questions.mjs "$src"; }
```
