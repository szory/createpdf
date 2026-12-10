---
name: check-llm-json
description: Run create_json/llmjsonpdf.py and verify that the JSON the LLM generates from the query in `create_json/query_json.txt` is correct and matches the DataProtocol model. Use when asked to "check the generated json", "check query output" or after changing the prompt template.
---

# Check JSON generated from `query_json.txt` (llmjsonpdf.py)

Goal: verify the JSON produced by `json_details_of_offer(query)` in `create_json/llmjsonpdf.py` against (a) the content of `create_json/query_json.txt` (loaded by `__main__` as `query`) and (b) the structure expected by `DataProtocol` in `models/dataProtocol.py`. Focus on the generated data, not on the logic of the other `*.py` files.

## Steps

1. Read `create_json/llmjsonpdf.py` (prompt template + loading of `query_json.txt` in `__main__`), `create_json/query_json.txt` (the query text) and `models/dataProtocol.py` (expected fields).
2. Do NOT run `llmjsonpdf.py` and do not call any LLM/Ollama. Instead, generate the JSON yourself from the content of `create_json/query_json.txt`, following exactly the schema and rules from `user_template` (field names, types, defaults, string `nr` running 1..N, `_mm2` key spelling, `"0"` for unused cable types, `rezystancjaIzolacji: []`). Write it with the Write tool as plain JSON (no code fence) to `<scratchpad>/out.txt`.
   (Only run the script if the user explicitly asks for a real LLM run; it needs Ollama at `http://localhost:11434` and can take a long time.)
3. Make sure `<scratchpad>/out.txt` is UTF-8 without BOM and Polish characters are intact (read it back with the Read tool, not via console `print`: Windows consoles show `ń`, `ż` as `�` even when the data is fine).
4. Compare the JSON with the content of `query_json.txt`, field by field:
   - header: `data`, `adres`, `miejsce_badan`
   - `petla_zwarcia`: entry count per location, `pomiar` values, `nr` running 1..N, defaults (`B`, 16, 230), `opis_usterki` (default `""`)
   - `rcd`: count, `producent`, `typ`, `amper_rcd` (digits before `/` in `typ`), `amper_wywolania` (default 30), `amper_wywolania_pomiar`, `czas_pomiar`, `usterki` ("brak")
   - `rezystancjaIzolacjiMieszkania`: counts of each cable type, `ileFaz`, string `nr`
   - `rezystancjaIzolacji` is `[]`; `uklad_zasilania`; `napiecie_sieci_zasilajacej`
5. Check structure: valid JSON, top-level `ileFaz`, cables grouped under `przewody` with `_mm2` key spelling (`YKY_5x10_mm2`, `YDYp_3x2_5_mm2`, `YDYp_3x1_5_mm2`, `YDYp_5x2_5_mm2`), `nr` as strings.
6. Validate by loading with `python -I` and `sys.path` containing the project root: parse the JSON, build `PetlaZwarcia(**p)` and `Rcd(**r)` objects from `petla_zwarcia` / `rcd`, then `DataProtocol(**d)`.
7. Report: what matches, what is wrong (with field names), and whether a prompt-template change is needed. State clearly that the JSON was written by Claude (not by the LLM), so it only confirms the expected data fits `DataProtocol`, not that the model reads the query correctly. Mention ambiguous interpretations (e.g. top-level `przewody` copied from the apartment section). Do not edit code unless asked.
8. Copy `out.txt` into the `create_json` folder after the pipeline (UTF-8, no BOM).

## Known pitfalls
- The prompt must ask for `usterki` in every `rcd` entry, otherwise `Rcd(**...)` raises `TypeError`.
- Output may be wrapped in a code fence; `json_details_of_offer` strips it.
- To check a different query, edit `create_json/query_json.txt` (not the Python file).
- `out.txt` written over an existing BOM file keeps the BOM, so `json.load` fails with "Unexpected UTF-8 BOM"; strip it before validating and copying.
- Typos in the query (missing commas) are harmless to the LLM but note them if they affect the data.
