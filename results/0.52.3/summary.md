# Risultati di Inga 0.52.3

Eseguito con `inga 0.52.3`, seed 42, temperatura 0. Voti in percentuale; il confronto è con la versione precedente presente in `results/` (0.52.2).

Come leggere i numeri: ↑ più alto è meglio (un voto arriva al massimo a 100), ↓ più basso è meglio, ≈ solo descrittivo. Le voci "A su B" sono un rapporto (100 = pari) e "A meno B" una differenza (0 = pari). In **neretto**: nei rapporti e nelle differenze, i valori dal lato buono della parità (sopra con ↑, sotto con ↓); nelle voci che misurano due motori o due modi, il migliore fra loro; altrimenti il migliore fra questa versione e la precedente.

| Caso (↑ più alto è meglio) | Voto | Voto precedente | Differenza | Tempo (m:s) | Modello | Stato |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| arc | 91.7 | - | - | 6:50 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| canale-http | 100.0 | 100.0 | 0.0 | 27:09 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-moe | 196.0 | **201.3** | -5.2 | 20:28 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| colibri-qualita | **82.5** | 80.0 | +2.5 | 19:10 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-velocita | - | - | - | 2:20 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | errore |
| contratti | **80.0** | 76.7 | +3.3 | 6:51 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| densa | 99.4 | **99.8** | -0.4 | 19:16 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| documenti | 96.7 | 96.7 | 0.0 | 3:53 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| email | 82.5 | 82.5 | 0.0 | 2:04 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-cli | **192.2** | 160.8 | +31.4 | 5:54 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-confronto | **342.5** | 186.8 | +155.6 | 8:05 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-moe | **264.1** | 260.2 | +3.9 | 35:12 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| liyab-qualita | 80.0 | 80.0 | 0.0 | 18:42 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-velocita | 188.6 | **295.2** | -106.6 | 3:09 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| memoria | 20.0 | 20.0 | 0.0 | 23:49 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| pdf | 92.5 | 92.5 | 0.0 | 9:58 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| prova | 100.0 | 100.0 | 0.0 | 0:02 | Qwen3-0.6B-Q8_0.gguf | ok |
| q6k | **106.6** | 99.6 | +7.0 | 4:59 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| rag-recupero | 68.4 | 68.4 | 0.0 | 3:53 | Qwen3-0.6B-Q8_0.gguf | ok |
| rag-rgb | 85.0 | 85.0 | 0.0 | 8:33 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| tokensave | 45.0 | **50.0** | -5.0 | 23:30 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| velocita | 127.8 | - | - | 26:40 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |

## Voci di ogni caso

### arc — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 91.7 | - | - |
| llama.cpp | ↑ | 91.7 | - | - |
| Inga meno llama.cpp | ↑ | 0.0 | - | - |
| risposte con lo stesso testo | ≈ | 95.0 | - | - |
| tempo di llama.cpp su quello di Inga | ↑ | **142.4** | - | - |

### canale-http — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | 98.9 | 99.7 | -0.8 |
| qwen3-0.6b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | **100.6** | 99.7 | +0.9 |
| qwen3-0.6b: generazione a d=2048, split-KV su spento | ↑ | 83.3 | 80.4 | +2.9 |
| qwen3-0.6b: generazione a d=4096, split-KV su spento | ↑ | 71.5 | 66.3 | +5.2 |
| qwen3-0.6b: generazione bench, tok/s | ↑ | 4421.4 | **4916.0** | -494.6 |
| qwen3-0.6b: prompt bench, tok/s | ↑ | **55935.9** | 46789.4 | +9146.6 |
| qwen3-0.6b: generazione bench_d, tok/s | ↑ | 3910.0 | **4424.6** | -514.5 |
| qwen3-0.6b: generazione bench_d su bench | ↑ | 88.4 | 90.0 | -1.6 |
| qwen3-0.6b: prompt bench_d, tok/s | ↑ | **44129.5** | 36567.3 | +7562.3 |
| qwen3-0.6b: generazione bench_t, tok/s | ↑ | 4503.5 | **4869.8** | -366.2 |
| qwen3-0.6b: generazione bench_t su bench | ↑ | **101.9** | 99.1 | +2.8 |
| qwen3-0.6b: prompt bench_t, tok/s | ↑ | **53154.6** | 43341.5 | +9813.2 |
| qwen3-0.6b: generazione run, tok/s | ↑ | 4620.0 | **5050.0** | -430.0 |
| qwen3-0.6b: generazione run su bench | ↑ | **104.5** | **102.7** | +1.8 |
| qwen3-0.6b: prompt run, tok/s | ↑ | **53726.7** | 45470.0 | +8256.7 |
| qwen3-0.6b: generazione run_corto, tok/s | ↑ | 5593.3 | **5990.0** | -396.7 |
| qwen3-0.6b: generazione run_corto su bench | ↑ | **126.5** | **121.8** | +4.7 |
| qwen3-0.6b: prompt run_corto, tok/s | ↑ | **42683.3** | 37010.0 | +5673.3 |
| qwen3-0.6b: generazione api, tok/s | ↑ | **6539.5** | 6448.5 | +91.1 |
| qwen3-0.6b: generazione api su bench | ↑ | **147.9** | **131.2** | +16.7 |
| qwen3-0.6b: generazione api, il motore, tok/s | ↑ | **6592.9** | 6501.0 | +92.0 |
| qwen3-0.6b: generazione api, il motore su bench | ↑ | **149.1** | **132.2** | +16.9 |
| qwen3-0.6b: prompt api, tok/s | ↑ | **53719.6** | 45024.1 | +8695.5 |
| qwen3-0.6b: generazione stream, tok/s | ↑ | **6420.2** | 6409.7 | +10.5 |
| qwen3-0.6b: generazione stream su bench | ↑ | **145.2** | **130.4** | +14.8 |
| qwen3-0.6b: generazione stream, il motore, tok/s | ↑ | **6470.5** | 6459.1 | +11.3 |
| qwen3-0.6b: generazione stream, il motore su bench | ↑ | **146.3** | **131.4** | +15.0 |
| qwen3-0.6b: prompt stream, tok/s | ↑ | **53632.6** | 44819.7 | +8813.0 |
| qwen3-0.6b: generazione stream_meno, tok/s | ↑ | **6564.3** | 6416.7 | +147.6 |
| qwen3-0.6b: generazione stream_meno su bench | ↑ | **148.5** | **130.5** | +17.9 |
| qwen3-0.6b: generazione stream_meno, il motore, tok/s | ↑ | **6614.1** | 6464.2 | +149.9 |
| qwen3-0.6b: generazione stream_meno, il motore su bench | ↑ | **149.6** | **131.5** | +18.1 |
| qwen3-0.6b: prompt stream_meno, tok/s | ↑ | **53852.4** | 44983.4 | +8869.0 |
| qwen3-4b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | 99.6 | **100.0** | -0.4 |
| qwen3-4b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | 99.7 | 99.9 | -0.2 |
| qwen3-4b: generazione a d=2048, split-KV su spento | ↑ | 91.4 | 90.0 | +1.4 |
| qwen3-4b: generazione bench, tok/s | ↑ | 1071.9 | **1150.6** | -78.7 |
| qwen3-4b: prompt bench, tok/s | ↑ | **9938.6** | 7313.4 | +2625.2 |
| qwen3-4b: generazione bench_d, tok/s | ↑ | 1027.4 | **1101.4** | -74.0 |
| qwen3-4b: generazione bench_d su bench | ↑ | 95.8 | 95.7 | +0.1 |
| qwen3-4b: prompt bench_d, tok/s | ↑ | **9066.3** | 6722.6 | +2343.7 |
| qwen3-4b: generazione bench_t, tok/s | ↑ | 1160.7 | **1175.8** | -15.1 |
| qwen3-4b: generazione bench_t su bench | ↑ | **108.3** | **102.2** | +6.1 |
| qwen3-4b: prompt bench_t, tok/s | ↑ | **9396.1** | 7093.1 | +2303.0 |
| qwen3-4b: generazione run, tok/s | ↑ | 1033.3 | **1100.0** | -66.7 |
| qwen3-4b: generazione run su bench | ↑ | 96.4 | 95.6 | +0.8 |
| qwen3-4b: prompt run, tok/s | ↑ | **9683.3** | 7263.3 | +2420.0 |
| qwen3-4b: generazione run_corto, tok/s | ↑ | 1070.0 | **1146.7** | -76.7 |
| qwen3-4b: generazione run_corto su bench | ↑ | 99.8 | 99.7 | +0.2 |
| qwen3-4b: prompt run_corto, tok/s | ↑ | **7843.3** | 6123.3 | +1720.0 |
| qwen3-4b: generazione api, tok/s | ↑ | 1023.8 | **1087.5** | -63.7 |
| qwen3-4b: generazione api su bench | ↑ | 95.5 | 94.5 | +1.0 |
| qwen3-4b: generazione api, il motore, tok/s | ↑ | 1032.0 | **1096.2** | -64.3 |
| qwen3-4b: generazione api, il motore su bench | ↑ | 96.3 | 95.3 | +1.0 |
| qwen3-4b: prompt api, tok/s | ↑ | **9713.4** | 7231.5 | +2481.8 |
| qwen3-4b: generazione stream, tok/s | ↑ | 1025.5 | **1089.3** | -63.9 |
| qwen3-4b: generazione stream su bench | ↑ | 95.7 | 94.7 | +1.0 |
| qwen3-4b: generazione stream, il motore, tok/s | ↑ | 1033.6 | **1098.0** | -64.4 |
| qwen3-4b: generazione stream, il motore su bench | ↑ | 96.4 | 95.4 | +1.0 |
| qwen3-4b: prompt stream, tok/s | ↑ | **9778.9** | 7262.2 | +2516.7 |
| qwen3-4b: generazione stream_meno, tok/s | ↑ | **1110.3** | 1094.7 | +15.6 |
| qwen3-4b: generazione stream_meno su bench | ↑ | **103.6** | 95.1 | +8.4 |
| qwen3-4b: generazione stream_meno, il motore, tok/s | ↑ | **1119.0** | 1103.3 | +15.7 |
| qwen3-4b: generazione stream_meno, il motore su bench | ↑ | **104.4** | 95.9 | +8.5 |
| qwen3-4b: prompt stream_meno, tok/s | ↑ | **9750.6** | 7281.7 | +2468.9 |

### colibri-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Colibri | ↑ | **194.2** | **185.5** | +8.7 |
| generazione (128 token), Inga su Colibri | ↑ | **197.8** | **217.0** | -19.2 |
| risposte giuste, Inga | ↑ | 100.0 | 100.0 | 0.0 |
| risposte giuste, Colibri | ↑ | 100.0 | 100.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 50.0 | 50.0 | 0.0 |

### colibri-qualita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | **82.5** | 80.0 | +2.5 |
| Colibri | ↑ | 80.0 | 80.0 | 0.0 |
| Inga meno Colibri | ↑ | **2.5** | 0.0 | +2.5 |
| risposte con lo stesso testo | ≈ | 47.5 | 47.5 | 0.0 |
| tempo di Colibri su quello di Inga | ↑ | **133.0** | **127.7** | +5.3 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Colibri | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | **75.0** | 70.0 | +5.0 |
| GSM8K, Colibri | ↑ | 70.0 | 70.0 | 0.0 |

### contratti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | **100.0** | 93.3 | +6.7 |
| articolo giusto | ↑ | 60.0 | 60.0 | 0.0 |
| citazione fra gli estratti | ↑ | **100.0** | 93.3 | +6.7 |
| estratti dal distrattore | ↓ | 5.6 | **5.0** | +0.6 |

### densa — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| da 2 a 4 thread (default) | ↑ | 115.4 | **115.5** | -0.1 |
| debug.cpu_task_kb=64 con 2 thread, sul default | ↑ | 91.1 | **91.3** | -0.2 |
| debug.cpu_tasks_per_thread=1 con 2 thread, sul default | ↑ | **100.1** | 99.7 | +0.4 |
| debug.cpu_task_kb=64 con 4 thread, sul default | ↑ | 93.2 | **94.7** | -1.5 |
| debug.cpu_tasks_per_thread=1 con 4 thread, sul default | ↑ | 99.4 | **99.8** | -0.4 |
| debug.weights_thp con 2 thread, sul default | ↑ | 99.5 | **99.8** | -0.3 |
| debug.weights_thp con 4 thread, sul default | ↑ | 98.9 | **99.0** | -0.1 |

### documenti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 93.3 | 93.3 | 0.0 |
| pagina giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | 0.0 | 0.0 | 0.0 |

### email — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| urgenza | ↑ | 75.0 | 75.0 | 0.0 |
| reparto | ↑ | 90.0 | 90.0 | 0.0 |
| entrambi giusti | ↑ | 67.5 | 67.5 | 0.0 |

### liyab-cli — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **255.6** | **203.8** | +51.8 |
| generazione (128 token), Inga su Liyab senza bozze | ↑ | **128.8** | **117.8** | +11.0 |
| generazione (128 token), Inga su Liyab con le sue bozze | ↑ | **130.8** | **121.4** | +9.4 |
| generazione, Inga (tok/s) | ↑ | **1321.4** | 1039.6 | +281.8 |
| generazione, Liyab senza bozze (tok/s) | ↑ | **1026.3** | 882.8 | +143.5 |
| generazione, Liyab con le sue bozze (tok/s) | ↑ | **1010.1** | 856.1 | +154.0 |
| picco di memoria residente, Inga (MiB) | ↓ | **279170.0** | 289050.0 | -9880.0 |
| picco di memoria residente, Liyab (MiB) | ↓ | 250660.0 | **250650.0** | +10.0 |
| picco di memoria, Inga su Liyab | ↓ | 111.4 | 115.3 | -3.9 |

### liyab-confronto — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: prompt, Inga API su Liyab | ↑ | **347.7** | **180.2** | +167.5 |
| qwen3-0.6b: generazione, Inga API su Liyab | ↑ | **649.1** | **267.3** | +381.8 |
| qwen3-0.6b: prompt, Inga bench su Liyab | ↑ | **360.9** | **183.6** | +177.3 |
| qwen3-0.6b: generazione, Inga bench su Liyab | ↑ | **431.6** | **305.9** | +125.7 |
| qwen3-0.6b: generazione, Inga API su Inga bench | ↑ | **150.4** | 87.4 | +63.0 |
| qwen3-0.6b: picco di RAM, Inga API (MiB) | ↑ | **108086.7** | 103000.0 | +5086.7 |
| qwen3-0.6b: picco di RAM, Inga bench (MiB) | ↑ | **106020.0** | 105883.3 | +136.7 |
| qwen3-0.6b: picco di RAM, Liyab (MiB) | ↑ | **69930.0** | 69923.3 | +6.7 |
| qwen3-4b: prompt, Inga API su Liyab | ↑ | **251.6** | **200.5** | +51.1 |
| qwen3-4b: generazione, Inga API su Liyab | ↑ | **121.5** | 99.3 | +22.2 |
| qwen3-4b: prompt, Inga bench su Liyab | ↑ | **258.0** | **205.5** | +52.6 |
| qwen3-4b: generazione, Inga bench su Liyab | ↑ | **129.4** | **111.1** | +18.3 |
| qwen3-4b: generazione, Inga API su Inga bench | ↑ | 93.9 | 89.4 | +4.5 |
| qwen3-4b: picco di RAM, Inga API (MiB) | ↑ | 283556.7 | **297866.7** | -14310.0 |
| qwen3-4b: picco di RAM, Inga bench (MiB) | ↑ | 279213.3 | **288476.7** | -9263.3 |
| qwen3-4b: picco di RAM, Liyab (MiB) | ↑ | 250633.3 | **250636.7** | -3.3 |

### liyab-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **238.0** | **233.7** | +4.3 |
| generazione (128 token), Inga su Liyab | ↑ | **290.2** | **286.7** | +3.5 |
| lettura del prompt, Inga (tok/s) | ↑ | **4057.0** | 3986.5 | +70.5 |
| lettura del prompt, Liyab (tok/s) | ↑ | 1704.9 | **1705.8** | -1.0 |
| generazione, Inga (tok/s) | ↑ | **952.1** | 941.1 | +11.0 |
| generazione, Liyab (tok/s) | ↑ | 328.1 | **328.3** | -0.1 |
| picco di RAM, Inga (MiB) | ↑ | **821110.0** | 817300.0 | +3810.0 |
| picco di RAM, Liyab (MiB) | ↑ | 774180.0 | **774250.0** | -70.0 |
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
| tempo di Liyab su quello di Inga | ↑ | **165.6** | **155.6** | +10.0 |
| picco di memoria residente, Inga (MiB) | ↑ | **326140.0** | 322230.0 | +3910.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 248590.0 | 248590.0 | 0.0 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Liyab | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | 70.0 | 0.0 |
| GSM8K, Liyab | ↑ | 70.0 | 70.0 | 0.0 |

### liyab-velocita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **251.8** | **446.8** | -195.1 |
| generazione (128 token), Inga su Liyab | ↑ | **125.3** | **143.5** | -18.2 |
| lettura del prompt, Inga (tok/s) | ↑ | 6372.7 | **9558.8** | -3186.0 |
| lettura del prompt, Liyab (tok/s) | ↑ | **2531.0** | 2139.2 | +391.8 |
| generazione, Inga (tok/s) | ↑ | **1284.9** | 1009.8 | +275.1 |
| generazione, Liyab (tok/s) | ↑ | **1025.2** | 703.5 | +321.7 |
| picco di memoria residente, Inga (MiB) | ↑ | **292720.0** | 287850.0 | +4870.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | **250830.0** | 250820.0 | +10.0 |

### memoria — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| giuste, diario | ↑ | **40.0** | 30.0 | +10.0 |
| giuste, tutta la chat | ↑ | 70.0 | 70.0 | 0.0 |
| testo atteso contenuto, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| testo atteso contenuto, diario | ↑ | 40.0 | 40.0 | 0.0 |
| testo atteso contenuto, tutta la chat | ↑ | 60.0 | 60.0 | 0.0 |
| abstention, diario | ↑ | 100.0 | 100.0 | 0.0 |
| knowledge-update, diario | ↑ | 0.0 | 0.0 | 0.0 |
| multi-session, diario | ↑ | 50.0 | 50.0 | 0.0 |
| single-session-user, diario | ↑ | **50.0** | 0.0 | +50.0 |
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
| generazione con 2 thread, kernel Q6_K v2 su v1 | ↑ | 99.8 | 99.9 | -0.1 |
| generazione con 4 thread, kernel Q6_K v2 su v1 | ↑ | **106.6** | 99.6 | +7.0 |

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
| risposta giusta con rumore | ↑ | 90.0 | 90.0 | 0.0 |
| rifiuto senza la risposta | ↑ | 80.0 | 80.0 | 0.0 |
| passaggio giusto fra gli estratti | ↑ | 90.0 | 90.0 | 0.0 |
| risposte date con rumore | ↑ | 90.0 | 90.0 | 0.0 |

### tokensave — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste con tokensave | ↑ | 45.0 | **50.0** | -5.0 |
| giuste senza strumenti | ↑ | 15.0 | 15.0 | 0.0 |
| giuste con il codice nel prompt | ↑ | **90.0** | 90.0 | 0.0 |
| domande con almeno una chiamata a tokensave | ≈ | 100.0 | 95.0 | +5.0 |
| token del prompt per domanda, con tokensave su codice nel prompt | ↓ | **71.9** | **70.8** | +1.1 |
| token generati per domanda, con tokensave su senza strumenti | ↓ | 131.2 | 129.5 | +1.8 |

### velocita — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (pp512), Inga su llama.cpp | ↑ | **164.9** | - | - |
| generazione (tg128), Inga su llama.cpp | ↑ | 90.7 | - | - |
| perplexity, Inga su llama.cpp | ↓ | **99.9** | - | - |

## Casi saltati o in errore

- colibri-velocita: RuntimeError: risposta senza usage o senza token: {'prompt_tokens': 512, 'completion_tokens': 0, 'total_tokens': 512} ''

Macchina: x86_64, 4 CPU, Linux-7.0.0-1020-azure-x86_64-with-glibc2.39.
