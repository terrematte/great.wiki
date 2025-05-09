# 🧠 The GREAT API Usage

This API allows generating formal logic exercises and exporting them into LaTeX/PDF.

---

## 🔹 1. `/generate.php`

Generates logic exercises based on your parameters.

### 📥 Request (JSON POST)
```json
{
  "num_exercises": 3,
  "num_premises": 3,
  "conectives": ["and", "or"],
  "atoms": ["P", "Q"],
  "compl_min": 2,
  "compl_max": 3,
  "num_valid": 5,
  "num_invalid": 5,
  "restrictions": ["no_superfluous_premises_allowed"]
}
```

- `conectives`: List of logical connectives to use in formulas. Supported values:  
  - `"and"` ( ∧ ), `"or"` ( ∨ ), `"imp"` ( → ), `"biimp"` ( ↔ ), `"not"` ( ¬ )

- `compl_min` / `compl_max`: Integer values controlling the complexity of generated formulas. *(`compl_max` must be greater than or equal to `compl_min`)*

- `restrictions`: Optional list of logic constraints to apply during generation. Available options:  
  - `"same_proportion"` – Balance between valid and invalid exercises  
  - `"no_superfluous_premises_allowed"` – All premises must contribute to the conclusion  
  - `"must_be_relevant"` – Only meaningful premises are used  
  - `"premise_conjunction_must_be_contingent"` – Avoid tautologies in premises  
  - `"refutable_provable"` – Exercises must be either provable or refutable  
  - `"only_provable"` – Only include provable (valid) exercises

---

### 📤 Response (JSON)
```json
{
  "exercises": {
    "valid": [
      {
        "premises": ["( P & Q )", "( Q | P )", "( P & ( Q | Q ) )"],
        "conclusion": "( Q & P )",
        "is_valid": true
      }
    ],
    "invalid": [
      {
        "premises": ["( P & Q )", "( P | Q )", "( Q & ( Q | Q ) )"],
        "conclusion": "( P | P )",
        "is_valid": false
      }
    ],
    "discarded_valid": [],
    "discarded_invalid": [],
    "discarded_not_fit": []
  },
  "stats": {
    "num_gen_valid": 11,
    "num_gen_invalid": 0,
    "num_discarded_valid": 0,
    "num_discarded_invalid": 2,
    "num_discarded_not_fit": 0,
    "num_req_valid": 11,
    "num_req_invalid": 0,
    "num_gen": 11,
    "num_discarded": 2,
    "num_req": 11
  },
  "request": {
    "num_students": 3,
    "num_exercises": 11,
    "num_premises": 3,
    "conectives": ["and", "or"],
    "atoms": ["P", "Q"],
    "compl_min": 2,
    "compl_max": 5,
    "num_valid": 11,
    "num_invalid": 0
  },
  "time": 0.447
}
```

---

## 🔹 2. `/exporting/export_formula.php`

Converts exercises from `/generate.php` into `.tex`, `.utf8` or `.tsv` formats.  
PDF output is available (via base64, for .tex conversion) but will be refactored in future updates.  
**Note:** To enable this feature, include two additional parameters in the request: `"convert_to"` and `"parameters"`.  
Refer to the **"INSERT NAME HERE"** section in the wiki for usage examples.

### 📥 Request
```
{
  "convert_to": "tex",
  "parameters": {
    "list_students": [
      "Mario",
      "Luigy",
      "Wario"
    ],
    "professor": "Bowser",
    "course": "Mario Kart Introduction",
    "semester": "2025.1",
    "code": "IMD1324",
    "graduate": "Tecnologia da Informação",
    "titulo": "Lista de exercícios 1"
  },
  "exercises": {
    "valid": [
      {
        "premises": ["( P & Q )", "( Q | P )", "( P & ( Q | Q ) )"],
        "conclusion": "( Q & P )",
        "is_valid": true
      }
    ],
    "invalid": [
      {
        "premises": ["( P & Q )", "( P | Q )", "( Q & ( Q | Q ) )"],
        "conclusion": "( P | P )",
        "is_valid": false
      }
    ],
    "discarded_valid": [],
    "discarded_invalid": [],
    "discarded_not_fit": []
  },
  "stats": {
    "num_gen_valid": 11,
    "num_gen_invalid": 0,
    "num_discarded_valid": 0,
    "num_discarded_invalid": 2,
    "num_discarded_not_fit": 0,
    "num_req_valid": 11,
    "num_req_invalid": 0,
    "num_gen": 11,
    "num_discarded": 2,
    "num_req": 11
  },
  "request": {
    "num_students": 3,
    "num_exercises": 11,
    "num_premises": 3,
    "conectives": ["and", "or"],
    "atoms": ["P", "Q"],
    "compl_min": 2,
    "compl_max": 5,
    "num_valid": 11,
    "num_invalid": 0
  },
  "time": 0.447
}
```

- `convert_to`: Choose from `"tex"`, `"utf8"`
- `parameters`: Optional customization parameters for the output file.

### 📤 Response (JSON)
```json
{
  "status": "success",
  "message": "Compiled files generated",
  "compiled_files": "JVBERi0xLjQKJe..."
  "source_codes": "\\documentclass{article} ...",
}
```

- `compiled_files`: Compiled source code into a file (PDF or other), encoded in base64. *(Note: will be refactored in future version)*
- `source_codes`: Raw source code (as a string).

---

## ✅ Tips
- Always ensure `compl_max >= compl_min`
- Use the source_codes export for editing

---

## 🧪 Expected Usage

1. Call `/generate.php` with config.
2. Format and send the output to `/exporting/export_formula.php`.
3. Use `source_codes` or decode `compiled_files` and save it locally.

