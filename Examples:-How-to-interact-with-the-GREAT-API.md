# 🧠 How to Talk to the GREAT API (Without Summoning a MagiKoopa)

Welcome, brave logic adventurer!  
The **GREAT API** is here to help you generate and convert logic exercises like a pro.                             
This guide is your spellbook packed with the incantations (a.k.a. parameters) you will need.

Stand ready:

---

## 📁 `exporting/example_requests`

Here lie all the mystical example request scripts, together with `.json` decoding, key selection, and redirection to files.        
Let’s walk through them:

---

### 🧪 `default_request.sh`

🎯 Interacts with `generate.php` and obtains the default exercise response we’ll use for all upcoming API calls.

```bash
curl -X POST http://localhost:8080/generate.php -H "Content-Type: application/json" -d '{
    "num_students": 3,
    "num_exercises": 11,
    "num_premises": 3,
    "conectives": ["and", "or"],
    "atoms": ["P", "Q"],
    "compl_min": 2,
    "compl_max": 5,
    "num_valid": 11,
    "num_invalid": 0
}' | jq . > output.json
```

---

### 🧙‍♂️ `add_tex_parameters.sh`

✨ Adds two magic parameters: `convert_to` and `parameters` (we know, a weird name), preparing the response for the next phase.  
🔮 Similar to `add_utf8_parameters.sh` or any other shell script with this format.

```bash
echo '{
    "convert_to": "tex",
    "parameters": {
        "list_students": ["Mario", "Luigy", "Wario"],
        "professor": "Bowser",
        "course": "Mario Kart Introduction",
        "semester": "2025.1",
        "code": "IMD1324",
        "graduate": "Tecnologia da Informação",
        "titulo": "Lista de exercícios 1"
    }
}' > temp.json

jq -s '.[0] * .[1]' temp.json output.json > temp2.json
mv temp2.json output.json
rm -f temp.json
```

### 📦 `convert_json_to_tex.sh`

🧾 Sends the prepared request to `exporting/export_formula.php` and decodes the resulting base64 PDF, saving it with a hashed filename.     
🔮 Similar to `convert_json_to_utf8.sh` or any other shellscript with this format.

```bash
curl -X POST http://127.0.0.1:8080/exporting/export_formula.php \
     -H "Content-Type: application/json" \
     --data-binary @output.json | jq . > latex_response.json

if jq -e 'has("compiled_files")' latex_response.json > /dev/null; then
    jq -r '.compiled_files[]' latex_response.json | while read pdf_data; do
        PDF_NAME=$(echo "$pdf_data" | sha256sum | cut -d ' ' -f 1).pdf
        echo "$pdf_data" | base64 --decode > "$PDF_NAME"
        echo "Decoded PDF saved as: $PDF_NAME"
    done
    rm -f output.json
else
    echo "Error: 'compiled_files' is missing in the response."
fi
rm -f latex_response.json
```

---

Enjoy your journey through the logic realm! And remember: if you see a MagiKoopa summoning a goomba, it’s time to reread your .json.

