# Risultati di Inga 0.52.1

Eseguito con `inga 0.52.1`, seed 42, temperatura 0. Voti in percentuale; il confronto è con la versione precedente presente in `results/` (0.52.0).

Come leggere i numeri: ↑ più alto è meglio (un voto arriva al massimo a 100), ↓ più basso è meglio, ≈ solo descrittivo. Le voci "A su B" sono un rapporto (100 = pari) e "A meno B" una differenza (0 = pari). In **neretto**: nei rapporti e nelle differenze, i valori dal lato buono della parità (sopra con ↑, sotto con ↓); nelle voci che misurano due motori o due modi, il migliore fra loro; altrimenti il migliore fra questa versione e la precedente.

| Caso (↑ più alto è meglio) | Voto | Voto precedente | Differenza | Tempo (m:s) | Modello | Stato |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| canale-http | 100.0 | 100.0 | 0.0 | 27:53 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-moe | **203.2** | 177.4 | +25.7 | 13:55 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| colibri-qualita | 80.0 | 80.0 | 0.0 | 14:43 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-velocita | - | - | - | 2:27 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | errore |
| contratti | 73.3 | 73.3 | 0.0 | 13:38 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| densa | 99.4 | **100.2** | -0.8 | 19:52 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| documenti | 100.0 | 100.0 | 0.0 | 10:40 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| email | 82.5 | 82.5 | 0.0 | 1:31 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| gsm8k | 80.0 | - | - | 22:24 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| ifeval | 78.9 | **82.8** | -3.9 | 37:44 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-cli | 160.8 | **273.5** | -112.8 | 7:23 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-confronto | **388.4** | 199.5 | +188.9 | 8:19 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-moe | 249.2 | **255.5** | -6.3 | 45:08 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| liyab-qualita | 80.0 | 80.0 | 0.0 | 15:23 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-velocita | 281.0 | **287.1** | -6.0 | 3:29 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| memoria | 20.0 | 20.0 | 0.0 | 23:34 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| pdf | 92.5 | 92.5 | 0.0 | 9:41 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| prova | 100.0 | 100.0 | 0.0 | 0:02 | Qwen3-0.6B-Q8_0.gguf | ok |
| q6k | **100.6** | 100.1 | +0.5 | 5:11 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| rag-recupero | 68.4 | 68.4 | 0.0 | 2:43 | Qwen3-0.6B-Q8_0.gguf | ok |
| rag-rgb | 77.5 | 77.5 | 0.0 | 37:20 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| thread | 145.6 | - | - | 6:51 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| tokensave | 45.0 | 45.0 | 0.0 | 24:16 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| velocita | 113.0 | **128.7** | -15.7 | 10:30 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |

## Voci di ogni caso

### canale-http — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | **100.5** | 99.3 | +1.2 |
| qwen3-0.6b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | 99.3 | **102.6** | -3.3 |
| qwen3-0.6b: generazione a d=2048, split-KV su spento | ↑ | 83.8 | 83.4 | +0.4 |
| qwen3-0.6b: generazione a d=4096, split-KV su spento | ↑ | 70.6 | 74.5 | -3.9 |
| qwen3-0.6b: generazione bench, tok/s | ↑ | **4369.3** | 3889.0 | +480.3 |
| qwen3-0.6b: prompt bench, tok/s | ↑ | **55175.6** | 17276.5 | +37899.1 |
| qwen3-0.6b: generazione bench_d, tok/s | ↑ | **3828.4** | 3449.5 | +378.9 |
| qwen3-0.6b: generazione bench_d su bench | ↑ | 87.6 | 88.7 | -1.1 |
| qwen3-0.6b: prompt bench_d, tok/s | ↑ | **43181.9** | 14929.1 | +28252.8 |
| qwen3-0.6b: generazione bench_t, tok/s | ↑ | **4461.6** | 4130.5 | +331.0 |
| qwen3-0.6b: generazione bench_t su bench | ↑ | **102.1** | **106.2** | -4.1 |
| qwen3-0.6b: prompt bench_t, tok/s | ↑ | **52756.4** | 16454.8 | +36301.6 |
| qwen3-0.6b: generazione run, tok/s | ↑ | **4606.7** | 3796.7 | +810.0 |
| qwen3-0.6b: generazione run su bench | ↑ | **105.4** | 97.6 | +7.8 |
| qwen3-0.6b: prompt run, tok/s | ↑ | **53460.0** | 16956.7 | +36503.3 |
| qwen3-0.6b: generazione run_corto, tok/s | ↑ | **5573.3** | 4530.0 | +1043.3 |
| qwen3-0.6b: generazione run_corto su bench | ↑ | **127.6** | **116.5** | +11.1 |
| qwen3-0.6b: prompt run_corto, tok/s | ↑ | **42433.3** | 15703.3 | +26730.0 |
| qwen3-0.6b: generazione api, tok/s | ↑ | **6360.6** | 4728.8 | +1631.9 |
| qwen3-0.6b: generazione api su bench | ↑ | **145.6** | **121.6** | +24.0 |
| qwen3-0.6b: generazione api, il motore, tok/s | ↑ | **6413.1** | 4769.7 | +1643.4 |
| qwen3-0.6b: generazione api, il motore su bench | ↑ | **146.8** | **122.6** | +24.1 |
| qwen3-0.6b: prompt api, tok/s | ↑ | **52849.4** | 17088.0 | +35761.3 |
| qwen3-0.6b: generazione stream, tok/s | ↑ | **6293.7** | 4733.8 | +1559.9 |
| qwen3-0.6b: generazione stream su bench | ↑ | **144.0** | **121.7** | +22.3 |
| qwen3-0.6b: generazione stream, il motore, tok/s | ↑ | **6344.3** | 4771.3 | +1573.0 |
| qwen3-0.6b: generazione stream, il motore su bench | ↑ | **145.2** | **122.7** | +22.5 |
| qwen3-0.6b: prompt stream, tok/s | ↑ | **52806.9** | 17148.0 | +35659.0 |
| qwen3-0.6b: generazione stream_meno, tok/s | ↑ | **6392.3** | 4783.2 | +1609.1 |
| qwen3-0.6b: generazione stream_meno su bench | ↑ | **146.3** | **123.0** | +23.3 |
| qwen3-0.6b: generazione stream_meno, il motore, tok/s | ↑ | **6440.6** | 4820.1 | +1620.5 |
| qwen3-0.6b: generazione stream_meno, il motore su bench | ↑ | **147.4** | **123.9** | +23.5 |
| qwen3-0.6b: prompt stream_meno, tok/s | ↑ | **52886.6** | 17118.1 | +35768.5 |
| qwen3-4b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | **100.4** | **101.7** | -1.3 |
| qwen3-4b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | **100.2** | **100.6** | -0.4 |
| qwen3-4b: generazione a d=2048, split-KV su spento | ↑ | 91.4 | 95.6 | -4.3 |
| qwen3-4b: generazione bench, tok/s | ↑ | **1028.5** | 951.3 | +77.2 |
| qwen3-4b: prompt bench, tok/s | ↑ | **9686.7** | 4229.5 | +5457.2 |
| qwen3-4b: generazione bench_d, tok/s | ↑ | **988.4** | 879.9 | +108.5 |
| qwen3-4b: generazione bench_d su bench | ↑ | 96.1 | 92.5 | +3.6 |
| qwen3-4b: prompt bench_d, tok/s | ↑ | **8670.7** | 3835.6 | +4835.1 |
| qwen3-4b: generazione bench_t, tok/s | ↑ | **1110.8** | 996.8 | +114.0 |
| qwen3-4b: generazione bench_t su bench | ↑ | **108.0** | **104.8** | +3.2 |
| qwen3-4b: prompt bench_t, tok/s | ↑ | **9059.2** | 4036.7 | +5022.4 |
| qwen3-4b: generazione run, tok/s | ↑ | **983.3** | 916.7 | +66.7 |
| qwen3-4b: generazione run su bench | ↑ | 95.6 | 96.4 | -0.8 |
| qwen3-4b: prompt run, tok/s | ↑ | **9400.0** | 4160.0 | +5240.0 |
| qwen3-4b: generazione run_corto, tok/s | ↑ | **1020.0** | 980.0 | +40.0 |
| qwen3-4b: generazione run_corto su bench | ↑ | 99.2 | **103.0** | -3.8 |
| qwen3-4b: prompt run_corto, tok/s | ↑ | **7496.7** | 3753.3 | +3743.3 |
| qwen3-4b: generazione api, tok/s | ↑ | **977.4** | 895.4 | +82.0 |
| qwen3-4b: generazione api su bench | ↑ | 95.0 | 94.1 | +0.9 |
| qwen3-4b: generazione api, il motore, tok/s | ↑ | **985.2** | 902.6 | +82.6 |
| qwen3-4b: generazione api, il motore su bench | ↑ | 95.8 | 94.9 | +0.9 |
| qwen3-4b: prompt api, tok/s | ↑ | **9314.0** | 4161.3 | +5152.7 |
| qwen3-4b: generazione stream, tok/s | ↑ | **975.6** | 885.8 | +89.8 |
| qwen3-4b: generazione stream su bench | ↑ | 94.9 | 93.1 | +1.7 |
| qwen3-4b: generazione stream, il motore, tok/s | ↑ | **983.3** | 892.8 | +90.5 |
| qwen3-4b: generazione stream, il motore su bench | ↑ | 95.6 | 93.9 | +1.7 |
| qwen3-4b: prompt stream, tok/s | ↑ | **9306.2** | 4152.5 | +5153.7 |
| qwen3-4b: generazione stream_meno, tok/s | ↑ | **1059.0** | 942.9 | +116.1 |
| qwen3-4b: generazione stream_meno su bench | ↑ | **103.0** | 99.1 | +3.8 |
| qwen3-4b: generazione stream_meno, il motore, tok/s | ↑ | **1067.4** | 950.4 | +117.0 |
| qwen3-4b: generazione stream_meno, il motore su bench | ↑ | **103.8** | 99.9 | +3.9 |
| qwen3-4b: prompt stream_meno, tok/s | ↑ | **9409.2** | 4163.5 | +5245.7 |

### colibri-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Colibri | ↑ | **181.8** | **155.5** | +26.4 |
| generazione (128 token), Inga su Colibri | ↑ | **224.5** | **199.4** | +25.1 |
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
| tempo di Colibri su quello di Inga | ↑ | **123.9** | **124.8** | -0.9 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Colibri | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | 70.0 | 0.0 |
| GSM8K, Colibri | ↑ | 70.0 | 70.0 | 0.0 |

### contratti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 93.3 | 93.3 | 0.0 |
| articolo giusto | ↑ | 53.3 | 53.3 | 0.0 |
| citazione fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | 29.3 | 29.3 | 0.0 |

### densa — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| da 2 a 4 thread (default) | ↑ | 103.5 | **115.2** | -11.7 |
| debug.cpu_task_kb=64 con 2 thread, sul default | ↑ | **95.9** | 91.5 | +4.4 |
| debug.cpu_tasks_per_thread=1 con 2 thread, sul default | ↑ | **100.1** | 99.9 | +0.2 |
| debug.cpu_task_kb=64 con 4 thread, sul default | ↑ | **96.1** | 94.5 | +1.6 |
| debug.cpu_tasks_per_thread=1 con 4 thread, sul default | ↑ | 99.4 | **99.5** | -0.1 |
| debug.weights_thp con 2 thread, sul default | ↑ | 100.1 | **100.6** | -0.5 |
| debug.weights_thp con 4 thread, sul default | ↑ | 97.7 | **100.2** | -2.5 |

### documenti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | 1.5 | 1.5 | 0.0 |

### email — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| urgenza | ↑ | 75.0 | 75.0 | 0.0 |
| reparto | ↑ | 90.0 | 90.0 | 0.0 |
| entrambi giusti | ↑ | 67.5 | 67.5 | 0.0 |

### gsm8k — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 80.0 | - | - |
| llama.cpp | ↑ | **83.3** | - | - |
| Inga meno llama.cpp | ↑ | -3.3 | - | - |
| risposte con lo stesso testo | ≈ | 30.0 | - | - |
| tempo di llama.cpp su quello di Inga | ↑ | **138.9** | - | - |

### ifeval — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 78.9 | **82.8** | -3.9 |
| llama.cpp | ↑ | **83.9** | 80.0 | +3.9 |
| Inga meno llama.cpp | ↑ | -5.0 | **2.8** | -7.8 |
| risposte con lo stesso testo | ≈ | 10.0 | 6.7 | +3.3 |
| tempo di llama.cpp su quello di Inga | ↑ | **136.1** | **104.1** | +32.0 |
| richieste con tutte le istruzioni, Inga | ↑ | 73.3 | 73.3 | 0.0 |
| richieste con tutte le istruzioni, llama.cpp | ↑ | **76.7** | 70.0 | +6.7 |

### liyab-cli — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **203.3** | **406.9** | -203.6 |
| generazione (128 token), Inga su Liyab senza bozze | ↑ | **118.2** | **140.1** | -21.9 |
| generazione (128 token), Inga su Liyab con le sue bozze | ↑ | **121.3** | **142.7** | -21.4 |
| generazione, Inga (tok/s) | ↑ | 1028.7 | **1075.7** | -47.1 |
| generazione, Liyab senza bozze (tok/s) | ↑ | **870.2** | 767.7 | +102.4 |
| generazione, Liyab con le sue bozze (tok/s) | ↑ | **847.9** | 753.6 | +94.3 |
| picco di memoria residente, Inga (MiB) | ↓ | 288110.0 | **279020.0** | +9090.0 |
| picco di memoria residente, Liyab (MiB) | ↓ | 250640.0 | 250640.0 | 0.0 |
| picco di memoria, Inga su Liyab | ↓ | 114.9 | 111.3 | +3.6 |

### liyab-confronto — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: prompt, Inga API su Liyab | ↑ | **440.3** | **177.8** | +262.5 |
| qwen3-0.6b: generazione, Inga API su Liyab | ↑ | **554.0** | **305.9** | +248.1 |
| qwen3-0.6b: prompt, Inga bench su Liyab | ↑ | **467.2** | **179.1** | +288.0 |
| qwen3-0.6b: generazione, Inga bench su Liyab | ↑ | **384.2** | **356.4** | +27.8 |
| qwen3-0.6b: generazione, Inga API su Inga bench | ↑ | **144.2** | 85.8 | +58.4 |
| qwen3-0.6b: picco di RAM, Inga API (MiB) | ↑ | **104266.7** | 103000.0 | +1266.7 |
| qwen3-0.6b: picco di RAM, Inga bench (MiB) | ↑ | 105760.0 | **105836.7** | -76.7 |
| qwen3-0.6b: picco di RAM, Liyab (MiB) | ↑ | **69923.3** | 69920.0 | +3.3 |
| qwen3-4b: prompt, Inga API su Liyab | ↑ | **426.2** | **201.5** | +224.7 |
| qwen3-4b: generazione, Inga API su Liyab | ↑ | **132.8** | **112.7** | +20.1 |
| qwen3-4b: prompt, Inga bench su Liyab | ↑ | **445.6** | **203.6** | +242.0 |
| qwen3-4b: generazione, Inga bench su Liyab | ↑ | **140.1** | **119.8** | +20.4 |
| qwen3-4b: generazione, Inga API su Inga bench | ↑ | 94.8 | 94.1 | +0.7 |
| qwen3-4b: picco di RAM, Inga API (MiB) | ↑ | 283873.3 | **297866.7** | -13993.3 |
| qwen3-4b: picco di RAM, Inga bench (MiB) | ↑ | 279200.0 | **288323.3** | -9123.3 |
| qwen3-4b: picco di RAM, Liyab (MiB) | ↑ | **250640.0** | 250636.7 | +3.3 |

### liyab-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **190.8** | **194.7** | -4.0 |
| generazione (128 token), Inga su Liyab | ↑ | **307.6** | **316.2** | -8.6 |
| lettura del prompt, Inga (tok/s) | ↑ | 2845.7 | **2903.0** | -57.3 |
| lettura del prompt, Liyab (tok/s) | ↑ | **1491.6** | 1490.7 | +0.9 |
| generazione, Inga (tok/s) | ↑ | 871.1 | **898.8** | -27.7 |
| generazione, Liyab (tok/s) | ↑ | 283.2 | **284.3** | -1.0 |
| picco di RAM, Inga (MiB) | ↑ | 818250.0 | 818250.0 | 0.0 |
| picco di RAM, Liyab (MiB) | ↑ | **774470.0** | 774330.0 | +140.0 |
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
| tempo di Liyab su quello di Inga | ↑ | **140.8** | **169.9** | -29.1 |
| picco di memoria residente, Inga (MiB) | ↑ | **321980.0** | 321050.0 | +930.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 248590.0 | 248590.0 | 0.0 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Liyab | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | 70.0 | 0.0 |
| GSM8K, Liyab | ↑ | 70.0 | 70.0 | 0.0 |

### liyab-velocita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **428.1** | **431.9** | -3.8 |
| generazione (128 token), Inga su Liyab | ↑ | **134.0** | **142.2** | -8.2 |
| lettura del prompt, Inga (tok/s) | ↑ | 9654.9 | **9997.4** | -342.5 |
| lettura del prompt, Liyab (tok/s) | ↑ | 2255.3 | **2314.7** | -59.4 |
| generazione, Inga (tok/s) | ↑ | 1008.7 | **1077.2** | -68.4 |
| generazione, Liyab (tok/s) | ↑ | 752.8 | **757.5** | -4.7 |
| picco di memoria residente, Inga (MiB) | ↑ | 287690.0 | 287690.0 | 0.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 250830.0 | 250830.0 | 0.0 |

### memoria — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| giuste, diario | ↑ | 40.0 | 40.0 | 0.0 |
| giuste, tutta la chat | ↑ | 70.0 | 70.0 | 0.0 |
| testo atteso contenuto, oggi | ↑ | 20.0 | 20.0 | 0.0 |
| testo atteso contenuto, diario | ↑ | 40.0 | 40.0 | 0.0 |
| testo atteso contenuto, tutta la chat | ↑ | 60.0 | 60.0 | 0.0 |
| abstention, diario | ↑ | 100.0 | 100.0 | 0.0 |
| knowledge-update, diario | ↑ | 0.0 | 0.0 | 0.0 |
| multi-session, diario | ↑ | 50.0 | 50.0 | 0.0 |
| single-session-user, diario | ↑ | 50.0 | 50.0 | 0.0 |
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
| generazione con 2 thread, kernel Q6_K v2 su v1 | ↑ | **100.2** | 99.7 | +0.5 |
| generazione con 4 thread, kernel Q6_K v2 su v1 | ↑ | **100.6** | **100.1** | +0.5 |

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
| risposta giusta con rumore | ↑ | 95.0 | 95.0 | 0.0 |
| rifiuto senza la risposta | ↑ | 60.0 | 60.0 | 0.0 |
| passaggio giusto fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| risposte date con rumore | ↑ | 100.0 | 100.0 | 0.0 |

### thread — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| generazione con 2 thread, Inga su llama.cpp | ↑ | **135.6** | - | - |
| generazione con 2 thread, Inga su Liyab | ↑ | **226.7** | - | - |
| generazione con 4 thread, Inga su llama.cpp | ↑ | **145.6** | - | - |
| generazione con 4 thread, Inga su Liyab | ↑ | **148.7** | - | - |
| Inga con 4 thread su Inga con 2 | ↑ | **115.2** | - | - |
| llama.cpp con 4 thread su llama.cpp con 2 | ↑ | **107.3** | - | - |
| Inga senza -t su llama.cpp con 4 thread | ↑ | **126.1** | - | - |

### tokensave — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste con tokensave | ↑ | 45.0 | 45.0 | 0.0 |
| giuste senza strumenti | ↑ | 15.0 | 15.0 | 0.0 |
| giuste con il codice nel prompt | ↑ | **90.0** | 90.0 | 0.0 |
| domande con almeno una chiamata a tokensave | ≈ | 100.0 | 100.0 | 0.0 |
| token del prompt per domanda, con tokensave su codice nel prompt | ↓ | **71.9** | **71.9** | 0.0 |
| token generati per domanda, con tokensave su senza strumenti | ↓ | 131.2 | 133.3 | -2.1 |

### velocita — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (pp512), Inga su llama.cpp | ↑ | **100.3** | **166.8** | -66.5 |
| generazione (tg128), Inga su llama.cpp | ↑ | **125.7** | 90.6 | +35.1 |
| perplexity, Inga su llama.cpp | ↓ | **100.0** | **99.9** | 0.0 |

## Casi saltati o in errore

- colibri-velocita: RuntimeError: risposta senza usage o senza token: {'prompt_tokens': 512, 'completion_tokens': 0, 'total_tokens': 512} ''

Macchina: x86_64, 4 CPU, Linux-7.0.0-1020-azure-x86_64-with-glibc2.39.
