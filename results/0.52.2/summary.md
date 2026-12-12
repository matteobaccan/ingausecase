# Risultati di Inga 0.52.2

Eseguito con `inga 0.52.2`, seed 42, temperatura 0. Voti in percentuale; il confronto è con la versione precedente presente in `results/` (0.52.1).

Come leggere i numeri: ↑ più alto è meglio (un voto arriva al massimo a 100), ↓ più basso è meglio, ≈ solo descrittivo. Le voci "A su B" sono un rapporto (100 = pari) e "A meno B" una differenza (0 = pari). In **neretto**: nei rapporti e nelle differenze, i valori dal lato buono della parità (sopra con ↑, sotto con ↓); nelle voci che misurano due motori o due modi, il migliore fra loro; altrimenti il migliore fra questa versione e la precedente.

| Caso (↑ più alto è meglio) | Voto | Voto precedente | Differenza | Tempo (m:s) | Modello | Stato |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| canale-http | 100.0 | 100.0 | 0.0 | 27:57 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-moe | 201.3 | **203.2** | -1.9 | 13:55 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| colibri-qualita | 80.0 | 80.0 | 0.0 | 13:56 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-velocita | - | - | - | 2:18 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | errore |
| contratti | **76.7** | 73.3 | +3.3 | 9:59 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| densa | **99.8** | 99.4 | +0.4 | 19:21 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| documenti | 96.7 | **100.0** | -3.3 | 7:30 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| email | 82.5 | 82.5 | 0.0 | 2:04 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-cli | **160.8** | 160.8 | 0.0 | 7:17 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-confronto | 186.8 | **388.4** | -201.5 | 11:03 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-moe | **260.2** | 249.2 | +11.0 | 35:20 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| liyab-qualita | 80.0 | 80.0 | 0.0 | 12:51 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-velocita | **295.2** | 281.0 | +14.1 | 3:37 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| memoria | 20.0 | 20.0 | 0.0 | 43:27 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| pdf | 92.5 | 92.5 | 0.0 | 6:48 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| prova | 100.0 | 100.0 | 0.0 | 0:02 | Qwen3-0.6B-Q8_0.gguf | ok |
| q6k | 99.6 | **100.6** | -1.0 | 4:34 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| rag-recupero | 68.4 | 68.4 | 0.0 | 2:10 | Qwen3-0.6B-Q8_0.gguf | ok |
| rag-rgb | **85.0** | 77.5 | +7.5 | 9:11 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| thread | 92.9 | **145.6** | -52.7 | 5:54 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| tokensave | **50.0** | 45.0 | +5.0 | 36:30 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |

## Voci di ogni caso

### canale-http — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | 99.7 | **100.5** | -0.8 |
| qwen3-0.6b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | 99.7 | 99.3 | +0.4 |
| qwen3-0.6b: generazione a d=2048, split-KV su spento | ↑ | 80.4 | 83.8 | -3.4 |
| qwen3-0.6b: generazione a d=4096, split-KV su spento | ↑ | 66.3 | 70.6 | -4.3 |
| qwen3-0.6b: generazione bench, tok/s | ↑ | **4916.0** | 4369.3 | +546.6 |
| qwen3-0.6b: prompt bench, tok/s | ↑ | 46789.4 | **55175.6** | -8386.2 |
| qwen3-0.6b: generazione bench_d, tok/s | ↑ | **4424.6** | 3828.4 | +596.2 |
| qwen3-0.6b: generazione bench_d su bench | ↑ | 90.0 | 87.6 | +2.4 |
| qwen3-0.6b: prompt bench_d, tok/s | ↑ | 36567.3 | **43181.9** | -6614.6 |
| qwen3-0.6b: generazione bench_t, tok/s | ↑ | **4869.8** | 4461.6 | +408.2 |
| qwen3-0.6b: generazione bench_t su bench | ↑ | 99.1 | **102.1** | -3.1 |
| qwen3-0.6b: prompt bench_t, tok/s | ↑ | 43341.5 | **52756.4** | -9414.9 |
| qwen3-0.6b: generazione run, tok/s | ↑ | **5050.0** | 4606.7 | +443.3 |
| qwen3-0.6b: generazione run su bench | ↑ | **102.7** | **105.4** | -2.7 |
| qwen3-0.6b: prompt run, tok/s | ↑ | 45470.0 | **53460.0** | -7990.0 |
| qwen3-0.6b: generazione run_corto, tok/s | ↑ | **5990.0** | 5573.3 | +416.7 |
| qwen3-0.6b: generazione run_corto su bench | ↑ | **121.8** | **127.6** | -5.7 |
| qwen3-0.6b: prompt run_corto, tok/s | ↑ | 37010.0 | **42433.3** | -5423.3 |
| qwen3-0.6b: generazione api, tok/s | ↑ | **6448.5** | 6360.6 | +87.8 |
| qwen3-0.6b: generazione api su bench | ↑ | **131.2** | **145.6** | -14.4 |
| qwen3-0.6b: generazione api, il motore, tok/s | ↑ | **6501.0** | 6413.1 | +87.9 |
| qwen3-0.6b: generazione api, il motore su bench | ↑ | **132.2** | **146.8** | -14.5 |
| qwen3-0.6b: prompt api, tok/s | ↑ | 45024.1 | **52849.4** | -7825.3 |
| qwen3-0.6b: generazione stream, tok/s | ↑ | **6409.7** | 6293.7 | +116.0 |
| qwen3-0.6b: generazione stream su bench | ↑ | **130.4** | **144.0** | -13.7 |
| qwen3-0.6b: generazione stream, il motore, tok/s | ↑ | **6459.1** | 6344.3 | +114.9 |
| qwen3-0.6b: generazione stream, il motore su bench | ↑ | **131.4** | **145.2** | -13.8 |
| qwen3-0.6b: prompt stream, tok/s | ↑ | 44819.7 | **52806.9** | -7987.2 |
| qwen3-0.6b: generazione stream_meno, tok/s | ↑ | **6416.7** | 6392.3 | +24.4 |
| qwen3-0.6b: generazione stream_meno su bench | ↑ | **130.5** | **146.3** | -15.8 |
| qwen3-0.6b: generazione stream_meno, il motore, tok/s | ↑ | **6464.2** | 6440.6 | +23.6 |
| qwen3-0.6b: generazione stream_meno, il motore su bench | ↑ | **131.5** | **147.4** | -15.9 |
| qwen3-0.6b: prompt stream_meno, tok/s | ↑ | 44983.4 | **52886.6** | -7903.2 |
| qwen3-4b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | **100.0** | **100.4** | -0.3 |
| qwen3-4b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | 99.9 | **100.2** | -0.3 |
| qwen3-4b: generazione a d=2048, split-KV su spento | ↑ | 90.0 | 91.4 | -1.4 |
| qwen3-4b: generazione bench, tok/s | ↑ | **1150.6** | 1028.5 | +122.1 |
| qwen3-4b: prompt bench, tok/s | ↑ | 7313.4 | **9686.7** | -2373.3 |
| qwen3-4b: generazione bench_d, tok/s | ↑ | **1101.4** | 988.4 | +113.0 |
| qwen3-4b: generazione bench_d su bench | ↑ | 95.7 | 96.1 | -0.4 |
| qwen3-4b: prompt bench_d, tok/s | ↑ | 6722.6 | **8670.7** | -1948.1 |
| qwen3-4b: generazione bench_t, tok/s | ↑ | **1175.8** | 1110.8 | +65.0 |
| qwen3-4b: generazione bench_t su bench | ↑ | **102.2** | **108.0** | -5.8 |
| qwen3-4b: prompt bench_t, tok/s | ↑ | 7093.1 | **9059.2** | -1966.0 |
| qwen3-4b: generazione run, tok/s | ↑ | **1100.0** | 983.3 | +116.7 |
| qwen3-4b: generazione run su bench | ↑ | 95.6 | 95.6 | 0.0 |
| qwen3-4b: prompt run, tok/s | ↑ | 7263.3 | **9400.0** | -2136.7 |
| qwen3-4b: generazione run_corto, tok/s | ↑ | **1146.7** | 1020.0 | +126.7 |
| qwen3-4b: generazione run_corto su bench | ↑ | 99.7 | 99.2 | +0.5 |
| qwen3-4b: prompt run_corto, tok/s | ↑ | 6123.3 | **7496.7** | -1373.3 |
| qwen3-4b: generazione api, tok/s | ↑ | **1087.5** | 977.4 | +110.1 |
| qwen3-4b: generazione api su bench | ↑ | 94.5 | 95.0 | -0.5 |
| qwen3-4b: generazione api, il motore, tok/s | ↑ | **1096.2** | 985.2 | +111.0 |
| qwen3-4b: generazione api, il motore su bench | ↑ | 95.3 | 95.8 | -0.5 |
| qwen3-4b: prompt api, tok/s | ↑ | 7231.5 | **9314.0** | -2082.4 |
| qwen3-4b: generazione stream, tok/s | ↑ | **1089.3** | 975.6 | +113.7 |
| qwen3-4b: generazione stream su bench | ↑ | 94.7 | 94.9 | -0.2 |
| qwen3-4b: generazione stream, il motore, tok/s | ↑ | **1098.0** | 983.3 | +114.7 |
| qwen3-4b: generazione stream, il motore su bench | ↑ | 95.4 | 95.6 | -0.2 |
| qwen3-4b: prompt stream, tok/s | ↑ | 7262.2 | **9306.2** | -2043.9 |
| qwen3-4b: generazione stream_meno, tok/s | ↑ | **1094.7** | 1059.0 | +35.7 |
| qwen3-4b: generazione stream_meno su bench | ↑ | 95.1 | **103.0** | -7.8 |
| qwen3-4b: generazione stream_meno, il motore, tok/s | ↑ | **1103.3** | 1067.4 | +36.0 |
| qwen3-4b: generazione stream_meno, il motore su bench | ↑ | 95.9 | **103.8** | -7.9 |
| qwen3-4b: prompt stream_meno, tok/s | ↑ | 7281.7 | **9409.2** | -2127.5 |

### colibri-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Colibri | ↑ | **185.5** | **181.8** | +3.7 |
| generazione (128 token), Inga su Colibri | ↑ | **217.0** | **224.5** | -7.4 |
| risposte giuste, Inga | ↑ | 100.0 | 100.0 | 0.0 |
| risposte giuste, Colibri | ↑ | 100.0 | 100.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 50.0 | 50.0 | 0.0 |

### colibri-qualita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 80.0 | 80.0 | 0.0 |
| Colibri | ↑ | 80.0 | 80.0 | 0.0 |
| Inga meno Colibri | ↑ | 0.0 | 0.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 47.5 | 47.5 | 0.0 |
| tempo di Colibri su quello di Inga | ↑ | **127.7** | **123.9** | +3.8 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Colibri | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | 70.0 | 0.0 |
| GSM8K, Colibri | ↑ | 70.0 | 70.0 | 0.0 |

### contratti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 93.3 | 93.3 | 0.0 |
| articolo giusto | ↑ | **60.0** | 53.3 | +6.7 |
| citazione fra gli estratti | ↑ | 93.3 | **100.0** | -6.7 |
| estratti dal distrattore | ↓ | **5.0** | 29.3 | -24.3 |

### densa — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| da 2 a 4 thread (default) | ↑ | **115.5** | 103.5 | +11.9 |
| debug.cpu_task_kb=64 con 2 thread, sul default | ↑ | 91.3 | **95.9** | -4.6 |
| debug.cpu_tasks_per_thread=1 con 2 thread, sul default | ↑ | 99.7 | **100.1** | -0.4 |
| debug.cpu_task_kb=64 con 4 thread, sul default | ↑ | 94.7 | **96.1** | -1.4 |
| debug.cpu_tasks_per_thread=1 con 4 thread, sul default | ↑ | **99.8** | 99.4 | +0.4 |
| debug.weights_thp con 2 thread, sul default | ↑ | 99.8 | **100.1** | -0.3 |
| debug.weights_thp con 4 thread, sul default | ↑ | **99.0** | 97.7 | +1.4 |

### documenti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 93.3 | **100.0** | -6.7 |
| pagina giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | **0.0** | 1.5 | -1.5 |

### email — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| urgenza | ↑ | 75.0 | 75.0 | 0.0 |
| reparto | ↑ | 90.0 | 90.0 | 0.0 |
| entrambi giusti | ↑ | 67.5 | 67.5 | 0.0 |

### liyab-cli — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **203.8** | **203.3** | +0.5 |
| generazione (128 token), Inga su Liyab senza bozze | ↑ | **117.8** | **118.2** | -0.5 |
| generazione (128 token), Inga su Liyab con le sue bozze | ↑ | **121.4** | **121.3** | +0.1 |
| generazione, Inga (tok/s) | ↑ | **1039.6** | 1028.7 | +10.9 |
| generazione, Liyab senza bozze (tok/s) | ↑ | **882.8** | 870.2 | +12.7 |
| generazione, Liyab con le sue bozze (tok/s) | ↑ | **856.1** | 847.9 | +8.1 |
| picco di memoria residente, Inga (MiB) | ↓ | 289050.0 | **288110.0** | +940.0 |
| picco di memoria residente, Liyab (MiB) | ↓ | 250650.0 | **250640.0** | +10.0 |
| picco di memoria, Inga su Liyab | ↓ | 115.3 | 114.9 | +0.4 |

### liyab-confronto — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: prompt, Inga API su Liyab | ↑ | **180.2** | **440.3** | -260.1 |
| qwen3-0.6b: generazione, Inga API su Liyab | ↑ | **267.3** | **554.0** | -286.8 |
| qwen3-0.6b: prompt, Inga bench su Liyab | ↑ | **183.6** | **467.2** | -283.6 |
| qwen3-0.6b: generazione, Inga bench su Liyab | ↑ | **305.9** | **384.2** | -78.3 |
| qwen3-0.6b: generazione, Inga API su Inga bench | ↑ | 87.4 | **144.2** | -56.8 |
| qwen3-0.6b: picco di RAM, Inga API (MiB) | ↑ | 103000.0 | **104266.7** | -1266.7 |
| qwen3-0.6b: picco di RAM, Inga bench (MiB) | ↑ | **105883.3** | 105760.0 | +123.3 |
| qwen3-0.6b: picco di RAM, Liyab (MiB) | ↑ | 69923.3 | 69923.3 | 0.0 |
| qwen3-4b: prompt, Inga API su Liyab | ↑ | **200.5** | **426.2** | -225.7 |
| qwen3-4b: generazione, Inga API su Liyab | ↑ | 99.3 | **132.8** | -33.5 |
| qwen3-4b: prompt, Inga bench su Liyab | ↑ | **205.5** | **445.6** | -240.1 |
| qwen3-4b: generazione, Inga bench su Liyab | ↑ | **111.1** | **140.1** | -29.1 |
| qwen3-4b: generazione, Inga API su Inga bench | ↑ | 89.4 | 94.8 | -5.4 |
| qwen3-4b: picco di RAM, Inga API (MiB) | ↑ | **297866.7** | 283873.3 | +13993.3 |
| qwen3-4b: picco di RAM, Inga bench (MiB) | ↑ | **288476.7** | 279200.0 | +9276.7 |
| qwen3-4b: picco di RAM, Liyab (MiB) | ↑ | 250636.7 | **250640.0** | -3.3 |

### liyab-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **233.7** | **190.8** | +42.9 |
| generazione (128 token), Inga su Liyab | ↑ | **286.7** | **307.6** | -20.9 |
| lettura del prompt, Inga (tok/s) | ↑ | **3986.5** | 2845.7 | +1140.7 |
| lettura del prompt, Liyab (tok/s) | ↑ | **1705.8** | 1491.6 | +214.3 |
| generazione, Inga (tok/s) | ↑ | **941.1** | 871.1 | +70.0 |
| generazione, Liyab (tok/s) | ↑ | **328.3** | 283.2 | +45.0 |
| picco di RAM, Inga (MiB) | ↑ | 817300.0 | **818250.0** | -950.0 |
| picco di RAM, Liyab (MiB) | ↑ | 774250.0 | **774470.0** | -220.0 |
| risposte giuste, Inga | ↑ | 100.0 | 100.0 | 0.0 |
| risposte giuste, Liyab | ↑ | 10.0 | 10.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 0.0 | 0.0 | 0.0 |

### liyab-qualita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 80.0 | 80.0 | 0.0 |
| Liyab | ↑ | 80.0 | 80.0 | 0.0 |
| Inga meno Liyab | ↑ | 0.0 | 0.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 62.5 | 62.5 | 0.0 |
| tempo di Liyab su quello di Inga | ↑ | **155.6** | **140.8** | +14.8 |
| picco di memoria residente, Inga (MiB) | ↑ | **322230.0** | 321980.0 | +250.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 248590.0 | 248590.0 | 0.0 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Liyab | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | 70.0 | 0.0 |
| GSM8K, Liyab | ↑ | 70.0 | 70.0 | 0.0 |

### liyab-velocita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **446.8** | **428.1** | +18.7 |
| generazione (128 token), Inga su Liyab | ↑ | **143.5** | **134.0** | +9.5 |
| lettura del prompt, Inga (tok/s) | ↑ | 9558.8 | **9654.9** | -96.2 |
| lettura del prompt, Liyab (tok/s) | ↑ | 2139.2 | **2255.3** | -116.1 |
| generazione, Inga (tok/s) | ↑ | **1009.8** | 1008.7 | +1.1 |
| generazione, Liyab (tok/s) | ↑ | 703.5 | **752.8** | -49.3 |
| picco di memoria residente, Inga (MiB) | ↑ | **287850.0** | 287690.0 | +160.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 250820.0 | **250830.0** | -10.0 |

### memoria — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| giuste, diario | ↑ | 30.0 | **40.0** | -10.0 |
| giuste, tutta la chat | ↑ | 70.0 | 70.0 | 0.0 |
| testo atteso contenuto, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| testo atteso contenuto, diario | ↑ | 40.0 | 40.0 | 0.0 |
| testo atteso contenuto, tutta la chat | ↑ | 60.0 | 60.0 | 0.0 |
| abstention, diario | ↑ | 100.0 | 100.0 | 0.0 |
| knowledge-update, diario | ↑ | 0.0 | 0.0 | 0.0 |
| multi-session, diario | ↑ | 50.0 | 50.0 | 0.0 |
| single-session-user, diario | ↑ | 0.0 | **50.0** | -50.0 |
| temporal-reasoning, diario | ↑ | 0.0 | 0.0 | 0.0 |
| abstention, oggi | ↑ | 100.0 | 100.0 | 0.0 |
| knowledge-update, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| multi-session, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| single-session-user, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| temporal-reasoning, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| sessioni scritte nel diario | ↑ | 100.0 | 100.0 | 0.0 |

### pdf — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| campo numero | ↑ | 100.0 | 100.0 | 0.0 |
| campo data | ↑ | 100.0 | 100.0 | 0.0 |
| campo fornitore | ↑ | 85.0 | 85.0 | 0.0 |
| campo partita_iva | ↑ | 85.0 | 85.0 | 0.0 |
| campo imponibile | ↑ | 100.0 | 100.0 | 0.0 |
| campo iva | ↑ | 100.0 | 100.0 | 0.0 |
| campo totale | ↑ | 100.0 | 100.0 | 0.0 |
| campo righe | ↑ | 70.0 | 70.0 | 0.0 |
| righe singole | ↑ | 88.0 | 88.0 | 0.0 |

### prova — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta non vuota | ↑ | 100.0 | 100.0 | 0.0 |

### q6k — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| generazione con 2 thread, kernel Q6_K v2 su v1 | ↑ | 99.9 | **100.2** | -0.3 |
| generazione con 4 thread, kernel Q6_K v2 su v1 | ↑ | 99.6 | **100.6** | -1.0 |

### rag-recupero — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| nDCG@10 | ↑ | 68.4 | 68.4 | 0.0 |
| recall@10 | ↑ | 90.0 | 90.0 | 0.0 |
| recall@5 | ↑ | 75.8 | 75.8 | 0.0 |
| MRR@10 | ↑ | 61.4 | 61.4 | 0.0 |

### rag-rgb — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta con rumore | ↑ | 90.0 | **95.0** | -5.0 |
| rifiuto senza la risposta | ↑ | **80.0** | 60.0 | +20.0 |
| passaggio giusto fra gli estratti | ↑ | 90.0 | **100.0** | -10.0 |
| risposte date con rumore | ↑ | 90.0 | **100.0** | -10.0 |

### thread — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| generazione con 2 thread, Inga su llama.cpp | ↑ | **106.0** | **135.6** | -29.6 |
| generazione con 2 thread, Inga su Liyab | ↑ | **123.3** | **226.7** | -103.4 |
| generazione con 4 thread, Inga su llama.cpp | ↑ | 92.9 | **145.6** | -52.7 |
| generazione con 4 thread, Inga su Liyab | ↑ | **111.4** | **148.7** | -37.2 |
| Inga con 4 thread su Inga con 2 | ↑ | **106.3** | **115.2** | -8.9 |
| llama.cpp con 4 thread su llama.cpp con 2 | ↑ | **121.3** | **107.3** | +14.0 |
| Inga senza -t su llama.cpp con 4 thread | ↑ | 87.2 | **126.1** | -38.9 |

### tokensave — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste con tokensave | ↑ | 50.0 | 45.0 | +5.0 |
| giuste senza strumenti | ↑ | 15.0 | 15.0 | 0.0 |
| giuste con il codice nel prompt | ↑ | **90.0** | 90.0 | 0.0 |
| domande con almeno una chiamata a tokensave | ≈ | 95.0 | 100.0 | -5.0 |
| token del prompt per domanda, con tokensave su codice nel prompt | ↓ | **70.8** | **71.9** | -1.1 |
| token generati per domanda, con tokensave su senza strumenti | ↓ | 129.5 | 131.2 | -1.8 |

## Casi saltati o in errore

- colibri-velocita: RuntimeError: risposta senza usage o senza token: {'prompt_tokens': 512, 'completion_tokens': 0, 'total_tokens': 512} ''

Macchina: x86_64, 4 CPU, Linux-7.0.0-1020-azure-x86_64-with-glibc2.39.
