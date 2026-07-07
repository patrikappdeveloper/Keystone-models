# Keystone — NPC LLM models

Modelli linguistici **distillati** che danno personalità agli abitanti e ai consiglieri del
city-builder **[Keystone]**. Il motore di gioco resta a regole deterministiche; l'LLM aggiunge
solo la *voce* (consigliere, lettere del Mayor Inbox, notizie ticker, vicini che propongono/valutano).
Il gioco è 100% giocabile anche con l'LLM disattivato.

Formato: **GGUF** (quantizzazione Q5_K_M), eseguiti con [llama.cpp](https://github.com/ggerganov/llama.cpp).
Vengono scaricati in-app dal menu impostazioni, scegliendo la taglia in base alla RAM del telefono.

## Modelli — release [`models-v1`](../../releases/tag/models-v1)

| id | modello | file | dimensione | md5 |
|----|---------|------|-----------|-----|
| `small` | 0.6B — veloce | `pmv2-npc-0p6b-q5.gguf` | ~444 MB | `783c4ffb4654f1033bc7aa3680afea89` |
| `large` | 1.7B — qualità | `pmv2-npc-q5.gguf` | ~1.26 GB | `02588247176ee0b395614753e2f05605` |

- **small** — leggero e rapido, consigliato per telefoni con **< 4 GB** di RAM.
- **large** — qualità migliore, consigliato per telefoni **≥ 4 GB** di RAM.

Lingua attuale: **italiano**. Altre lingue (inglese, poi es/fr/de) arriveranno come release separate.

## Download diretto

- https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-0p6b-q5.gguf
- https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-q5.gguf

Verifica sempre l'**md5** dopo il download (l'app lo fa automaticamente).

## Base & licenza

Fine-tuning da **Qwen3-0.6B** e **Qwen3-1.7B** (base con licenza **Apache-2.0**). I pesi qui pubblicati
sono derivati per l'uso nel gioco Keystone. ⚠️ *Da definire il file `LICENSE` definitivo prima della
distribuzione pubblica ampia.*
