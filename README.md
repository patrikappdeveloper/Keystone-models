# Keystone — NPC LLM models

Modelli linguistici che danno personalità agli abitanti e ai consiglieri del city-builder **Keystone**.
Il motore di gioco resta a regole deterministiche; il modello aggiunge solo la *voce* (consigliere, lettere
al sindaco, notizie, vicini che propongono e valutano accordi).

Formato: **GGUF** (quantizzazione Q5_K_M), eseguiti sul telefono con [llama.cpp](https://github.com/ggerganov/llama.cpp).
Si scaricano dalle impostazioni del gioco. Ogni modello scrive in **una sola lingua**.

## Modelli — release [`models-v1`](../../releases/tag/models-v1)

| lingua | modello | file | dimensione | md5 |
|--------|---------|------|-----------|-----|
| italiano | 0.8B | [`pmv2-npc-it-0p8b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-it-0p8b-q5.gguf) | 581 MB | `d5e0166aec442accd883448c9c702cfe` |
| inglese | 0.8B | [`pmv2-npc-en-0p8b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-en-0p8b-q5.gguf) | 581 MB | `c2e3840bcf8947f417a9b5b8faf89445` |
| spagnolo | 0.8B | [`pmv2-npc-es-0p8b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-es-0p8b-q5.gguf) | 581 MB | `d6e1dd190f33da87e90aef7c902e367c` |
| francese | 0.8B | [`pmv2-npc-fr-0p8b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-fr-0p8b-q5.gguf) | 581 MB | `b6217c4daeb30268844c475570dd7a5b` |
| tedesco | 0.8B | [`pmv2-npc-de-0p8b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-de-0p8b-q5.gguf) | 581 MB | `ecfe97abc2228b10b0e55e4b881f81ee` |
| inglese | 0.6B (precedente) | [`pmv2-npc-en-0p6b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-en-0p6b-q5.gguf) | 444 MB | `82bd030fae38be17bca8104d9db73a37` |
| inglese | 1.7B (precedente) | [`pmv2-npc-en-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-en-q5.gguf) | 1,26 GB | `b0a8c182fbbd8ee2e9f0a9b14e4a55f6` |
| spagnolo | 0.6B (precedente) | [`pmv2-npc-es-0p6b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-es-0p6b-q5.gguf) | 444 MB | `bd130660d4215e89624cf1b357abaf96` |
| spagnolo | 1.7B (precedente) | [`pmv2-npc-es-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-es-q5.gguf) | 1,26 GB | `76843de8cb81fd1f8bd669f217e6694c` |
| francese | 0.6B (precedente) | [`pmv2-npc-fr-0p6b-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-fr-0p6b-q5.gguf) | 444 MB | `6e225b3d5f51e63a2a5a4bcc698b83d8` |
| francese | 1.7B (precedente) | [`pmv2-npc-fr-q5.gguf`](https://github.com/patrikappdeveloper/Keystone-models/releases/download/models-v1/pmv2-npc-fr-q5.gguf) | 1,26 GB | `cb60fce015c3966a301e07bfec5431ea` |

L'app verifica l'**md5** dopo ogni download.

## Base & licenza

Fine-tuning da **Qwen3.5-0.8B** (modelli 0.8B) e da **Qwen3-0.6B** / **Qwen3-1.7B** (modelli precedenti), tutti **Apache-2.0**.
I pesi qui pubblicati sono derivati per il gioco Keystone e rilasciati anch'essi sotto **Apache-2.0** — vedi [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE).
