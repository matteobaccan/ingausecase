# Risultati di Inga 0.52.0

Eseguito con `inga 0.52.0`, seed 42, temperatura 0. Voti in percentuale; il confronto è con la versione precedente presente in `results/` (0.47.0).

Come leggere i numeri: ↑ più alto è meglio (un voto arriva al massimo a 100), ↓ più basso è meglio, ≈ solo descrittivo. Le voci "A su B" sono un rapporto (100 = pari) e "A meno B" una differenza (0 = pari). In **neretto**: nei rapporti e nelle differenze, i valori dal lato buono della parità (sopra con ↑, sotto con ↓); nelle voci che misurano due motori o due modi, il migliore fra loro; altrimenti il migliore fra questa versione e la precedente.

| Caso (↑ più alto è meglio) | Voto | Voto precedente | Differenza | Tempo (m:s) | Modello | Stato |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| arc | 91.7 | 91.7 | 0.0 | 6:31 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| canale-http | **100.0** | 86.5 | +13.5 | 38:35 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-moe | **177.4** | 149.0 | +28.4 | 16:27 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| colibri-qualita | 80.0 | **82.5** | -2.5 | 14:30 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| colibri-velocita | - | - | - | 2:13 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | errore |
| contratti | 73.3 | **76.7** | -3.3 | 8:03 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| densa | **100.2** | 100.0 | +0.1 | 19:38 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| documenti | 100.0 | 100.0 | 0.0 | 10:38 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| email | 82.5 | 82.5 | 0.0 | 2:12 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| ifeval | **82.8** | 80.6 | +2.2 | 35:27 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-cli | 273.5 | **285.7** | -12.1 | 6:51 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-confronto | 199.5 | **292.6** | -93.1 | 10:36 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-moe | 255.5 | - | - | 42:41 | Qwen3-30B-A3B-Q4_K_M.gguf | ok |
| liyab-qualita | 80.0 | **82.5** | -2.5 | 19:15 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| liyab-velocita | **287.1** | 127.3 | +159.8 | 3:23 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| memoria | 20.0 | 20.0 | 0.0 | 24:08 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| pdf | 92.5 | **93.1** | -0.6 | 6:51 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| prova | 100.0 | 100.0 | 0.0 | 0:02 | Qwen3-0.6B-Q8_0.gguf | ok |
| q6k | **100.1** | 99.4 | +0.7 | 5:08 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| rag-recupero | 68.4 | 68.4 | 0.0 | 3:56 | Qwen3-0.6B-Q8_0.gguf | ok |
| rag-rgb | 77.5 | **85.0** | -7.5 | 26:58 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| tokensave | 45.0 | **60.0** | -15.0 | 35:43 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |
| velocita | 128.7 | **159.3** | -30.6 | 26:37 | Qwen3-4B-Instruct-2507-Q4_K_M.gguf | ok |

## Voci di ogni caso

### arc — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 91.7 | 91.7 | 0.0 |
| llama.cpp | ↑ | 91.7 | **93.3** | -1.7 |
| Inga meno llama.cpp | ↑ | 0.0 | -1.7 | +1.7 |
| risposte con lo stesso testo | ≈ | 95.0 | 95.0 | 0.0 |
| tempo di llama.cpp su quello di Inga | ↑ | **144.8** | **148.3** | -3.4 |

### canale-http — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | 99.3 | **176.6** | -77.3 |
| qwen3-0.6b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | **102.6** | **292.4** | -189.8 |
| qwen3-0.6b: generazione a d=2048, split-KV su spento | ↑ | 83.4 | **101.1** | -17.7 |
| qwen3-0.6b: generazione a d=4096, split-KV su spento | ↑ | 74.5 | **100.7** | -26.3 |
| qwen3-0.6b: generazione bench, tok/s | ↑ | 3889.0 | **4475.7** | -586.7 |
| qwen3-0.6b: prompt bench, tok/s | ↑ | **17276.5** | 14841.2 | +2435.3 |
| qwen3-0.6b: generazione bench_d, tok/s | ↑ | 3449.5 | **3588.5** | -139.0 |
| qwen3-0.6b: generazione bench_d su bench | ↑ | 88.7 | 80.2 | +8.5 |
| qwen3-0.6b: prompt bench_d, tok/s | ↑ | **14929.1** | 13032.9 | +1896.2 |
| qwen3-0.6b: generazione bench_t, tok/s | ↑ | 4130.5 | **4762.8** | -632.3 |
| qwen3-0.6b: generazione bench_t su bench | ↑ | **106.2** | **106.4** | -0.2 |
| qwen3-0.6b: prompt bench_t, tok/s | ↑ | **16454.8** | 14416.9 | +2038.0 |
| qwen3-0.6b: generazione run, tok/s | ↑ | **3796.7** | 3406.7 | +390.0 |
| qwen3-0.6b: generazione run su bench | ↑ | 97.6 | 76.1 | +21.5 |
| qwen3-0.6b: prompt run, tok/s | ↑ | **16956.7** | 14883.3 | +2073.3 |
| qwen3-0.6b: generazione run_corto, tok/s | ↑ | 4530.0 | **4543.3** | -13.3 |
| qwen3-0.6b: generazione run_corto su bench | ↑ | **116.5** | **101.5** | +15.0 |
| qwen3-0.6b: prompt run_corto, tok/s | ↑ | 15703.3 | **15713.3** | -10.0 |
| qwen3-0.6b: generazione api, tok/s | ↑ | **4728.8** | 3685.2 | +1043.6 |
| qwen3-0.6b: generazione api su bench | ↑ | **121.6** | 82.3 | +39.3 |
| qwen3-0.6b: generazione api, il motore, tok/s | ↑ | **4769.7** | 3715.4 | +1054.3 |
| qwen3-0.6b: generazione api, il motore su bench | ↑ | **122.6** | 83.0 | +39.6 |
| qwen3-0.6b: prompt api, tok/s | ↑ | **17088.0** | 14829.7 | +2258.4 |
| qwen3-0.6b: generazione stream, tok/s | ↑ | **4733.8** | 3629.5 | +1104.3 |
| qwen3-0.6b: generazione stream su bench | ↑ | **121.7** | 81.1 | +40.6 |
| qwen3-0.6b: generazione stream, il motore, tok/s | ↑ | **4771.3** | 3657.7 | +1113.5 |
| qwen3-0.6b: generazione stream, il motore su bench | ↑ | **122.7** | 81.7 | +41.0 |
| qwen3-0.6b: prompt stream, tok/s | ↑ | **17148.0** | 14854.9 | +2293.1 |
| qwen3-0.6b: generazione stream_meno, tok/s | ↑ | **4783.2** | 3714.2 | +1069.0 |
| qwen3-0.6b: generazione stream_meno su bench | ↑ | **123.0** | 83.0 | +40.0 |
| qwen3-0.6b: generazione stream_meno, il motore, tok/s | ↑ | **4820.1** | 3742.9 | +1077.1 |
| qwen3-0.6b: generazione stream_meno, il motore su bench | ↑ | **123.9** | 83.6 | +40.3 |
| qwen3-0.6b: prompt stream_meno, tok/s | ↑ | **17118.1** | 14867.2 | +2250.9 |
| qwen3-4b: generazione a d=512, attenzione f16 su quella per posizione | ↑ | **101.7** | **122.0** | -20.3 |
| qwen3-4b: generazione a d=2048, attenzione f16 su quella per posizione | ↑ | **100.6** | **172.4** | -71.8 |
| qwen3-4b: generazione a d=2048, split-KV su spento | ↑ | 95.6 | 100.0 | -4.3 |
| qwen3-4b: generazione bench, tok/s | ↑ | 951.3 | **992.5** | -41.2 |
| qwen3-4b: prompt bench, tok/s | ↑ | **4229.5** | 3253.6 | +975.9 |
| qwen3-4b: generazione bench_d, tok/s | ↑ | 879.9 | **924.4** | -44.5 |
| qwen3-4b: generazione bench_d su bench | ↑ | 92.5 | 93.1 | -0.6 |
| qwen3-4b: prompt bench_d, tok/s | ↑ | **3835.6** | 3032.5 | +803.1 |
| qwen3-4b: generazione bench_t, tok/s | ↑ | 996.8 | **1056.3** | -59.4 |
| qwen3-4b: generazione bench_t su bench | ↑ | **104.8** | **106.4** | -1.6 |
| qwen3-4b: prompt bench_t, tok/s | ↑ | **4036.7** | 3167.6 | +869.2 |
| qwen3-4b: generazione run, tok/s | ↑ | **916.7** | 913.3 | +3.3 |
| qwen3-4b: generazione run su bench | ↑ | 96.4 | 92.0 | +4.3 |
| qwen3-4b: prompt run, tok/s | ↑ | **4160.0** | 3213.3 | +946.7 |
| qwen3-4b: generazione run_corto, tok/s | ↑ | **980.0** | 973.3 | +6.7 |
| qwen3-4b: generazione run_corto su bench | ↑ | **103.0** | 98.1 | +4.9 |
| qwen3-4b: prompt run_corto, tok/s | ↑ | **3753.3** | 3056.7 | +696.7 |
| qwen3-4b: generazione api, tok/s | ↑ | 895.4 | **913.4** | -18.0 |
| qwen3-4b: generazione api su bench | ↑ | 94.1 | 92.0 | +2.1 |
| qwen3-4b: generazione api, il motore, tok/s | ↑ | 902.6 | **920.6** | -18.0 |
| qwen3-4b: generazione api, il motore su bench | ↑ | 94.9 | 92.8 | +2.1 |
| qwen3-4b: prompt api, tok/s | ↑ | **4161.3** | 3239.7 | +921.6 |
| qwen3-4b: generazione stream, tok/s | ↑ | 885.8 | **912.4** | -26.5 |
| qwen3-4b: generazione stream su bench | ↑ | 93.1 | 91.9 | +1.2 |
| qwen3-4b: generazione stream, il motore, tok/s | ↑ | 892.8 | **919.5** | -26.6 |
| qwen3-4b: generazione stream, il motore su bench | ↑ | 93.9 | 92.6 | +1.2 |
| qwen3-4b: prompt stream, tok/s | ↑ | **4152.5** | 3241.4 | +911.1 |
| qwen3-4b: generazione stream_meno, tok/s | ↑ | 942.9 | **949.2** | -6.2 |
| qwen3-4b: generazione stream_meno su bench | ↑ | 99.1 | 95.6 | +3.5 |
| qwen3-4b: generazione stream_meno, il motore, tok/s | ↑ | 950.4 | **956.6** | -6.2 |
| qwen3-4b: generazione stream_meno, il motore su bench | ↑ | 99.9 | 96.4 | +3.5 |
| qwen3-4b: prompt stream_meno, tok/s | ↑ | **4163.5** | 3234.2 | +929.3 |

### colibri-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Colibri | ↑ | **155.5** | **153.9** | +1.5 |
| generazione (128 token), Inga su Colibri | ↑ | **199.4** | **144.1** | +55.3 |
| risposte giuste, Inga | ↑ | 100.0 | 100.0 | 0.0 |
| risposte giuste, Colibri | ↑ | 100.0 | 100.0 | 0.0 |
| risposte con lo stesso testo | ≈ | 50.0 | 60.0 | -10.0 |

### colibri-qualita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 80.0 | **82.5** | -2.5 |
| Colibri | ↑ | 80.0 | 80.0 | 0.0 |
| Inga meno Colibri | ↑ | 0.0 | **2.5** | -2.5 |
| risposte con lo stesso testo | ≈ | 47.5 | 42.5 | +5.0 |
| tempo di Colibri su quello di Inga | ↑ | **124.8** | **124.2** | +0.6 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Colibri | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | **75.0** | -5.0 |
| GSM8K, Colibri | ↑ | 70.0 | 70.0 | 0.0 |

### contratti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 93.3 | 93.3 | 0.0 |
| articolo giusto | ↑ | 53.3 | **60.0** | -6.7 |
| citazione fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | 29.3 | **27.7** | +1.7 |

### densa — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| da 2 a 4 thread (default) | ↑ | **115.2** | 115.2 | 0.0 |
| debug.cpu_task_kb=64 con 2 thread, sul default | ↑ | 91.5 | **92.0** | -0.5 |
| debug.cpu_tasks_per_thread=1 con 2 thread, sul default | ↑ | **99.9** | 99.8 | +0.1 |
| debug.cpu_task_kb=64 con 4 thread, sul default | ↑ | **94.5** | 94.3 | +0.2 |
| debug.cpu_tasks_per_thread=1 con 4 thread, sul default | ↑ | 99.5 | **99.9** | -0.4 |
| debug.weights_thp con 2 thread, sul default | ↑ | **100.6** | 100.2 | +0.4 |
| debug.weights_thp con 4 thread, sul default | ↑ | **100.2** | 100.0 | +0.1 |

### documenti — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta | ↑ | 100.0 | 100.0 | 0.0 |
| pagina giusta fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| estratti dal distrattore | ↓ | **1.5** | 1.7 | -0.2 |

### email — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| urgenza | ↑ | 75.0 | 75.0 | 0.0 |
| reparto | ↑ | 90.0 | 90.0 | 0.0 |
| entrambi giusti | ↑ | 67.5 | 67.5 | 0.0 |

### ifeval — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | **82.8** | 80.6 | +2.2 |
| llama.cpp | ↑ | 80.0 | **83.9** | -3.9 |
| Inga meno llama.cpp | ↑ | **2.8** | -3.3 | +6.1 |
| risposte con lo stesso testo | ≈ | 6.7 | 10.0 | -3.3 |
| tempo di llama.cpp su quello di Inga | ↑ | **104.1** | **131.0** | -27.0 |
| richieste con tutte le istruzioni, Inga | ↑ | **73.3** | 73.3 | 0.0 |
| richieste con tutte le istruzioni, llama.cpp | ↑ | 70.0 | **76.7** | -6.7 |

### liyab-cli — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **406.9** | **433.6** | -26.7 |
| generazione (128 token), Inga su Liyab senza bozze | ↑ | **140.1** | **137.7** | +2.4 |
| generazione (128 token), Inga su Liyab con le sue bozze | ↑ | **142.7** | **141.9** | +0.8 |
| generazione, Inga (tok/s) | ↑ | **1075.7** | 1060.3 | +15.4 |
| generazione, Liyab senza bozze (tok/s) | ↑ | 767.7 | **770.0** | -2.2 |
| generazione, Liyab con le sue bozze (tok/s) | ↑ | **753.6** | 747.2 | +6.4 |
| picco di memoria residente, Inga (MiB) | ↓ | **279020.0** | 289890.0 | -10870.0 |
| picco di memoria residente, Liyab (MiB) | ↓ | **250640.0** | 250650.0 | -10.0 |
| picco di memoria, Inga su Liyab | ↓ | 111.3 | 115.7 | -4.3 |

### liyab-confronto — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| qwen3-0.6b: prompt, Inga API su Liyab | ↑ | **177.8** | **373.2** | -195.4 |
| qwen3-0.6b: generazione, Inga API su Liyab | ↑ | **305.9** | **429.7** | -123.8 |
| qwen3-0.6b: prompt, Inga bench su Liyab | ↑ | **179.1** | **373.3** | -194.2 |
| qwen3-0.6b: generazione, Inga bench su Liyab | ↑ | **356.4** | **427.0** | -70.6 |
| qwen3-0.6b: generazione, Inga API su Inga bench | ↑ | 85.8 | **100.6** | -14.8 |
| qwen3-0.6b: picco di RAM, Inga API (MiB) | ↑ | 103000.0 | **106176.7** | -3176.7 |
| qwen3-0.6b: picco di RAM, Inga bench (MiB) | ↑ | 105836.7 | **129106.7** | -23270.0 |
| qwen3-0.6b: picco di RAM, Liyab (MiB) | ↑ | 69920.0 | **69930.0** | -10.0 |
| qwen3-4b: prompt, Inga API su Liyab | ↑ | **201.5** | **255.1** | -53.6 |
| qwen3-4b: generazione, Inga API su Liyab | ↑ | **112.7** | **112.4** | +0.3 |
| qwen3-4b: prompt, Inga bench su Liyab | ↑ | **203.6** | **259.7** | -56.1 |
| qwen3-4b: generazione, Inga bench su Liyab | ↑ | **119.8** | **128.7** | -8.9 |
| qwen3-4b: generazione, Inga API su Inga bench | ↑ | 94.1 | 87.3 | +6.8 |
| qwen3-4b: picco di RAM, Inga API (MiB) | ↑ | **297866.7** | 281650.0 | +16216.7 |
| qwen3-4b: picco di RAM, Inga bench (MiB) | ↑ | 288323.3 | **289906.7** | -1583.3 |
| qwen3-4b: picco di RAM, Liyab (MiB) | ↑ | 250636.7 | **250640.0** | -3.3 |

### liyab-moe — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **194.7** | - | - |
| generazione (128 token), Inga su Liyab | ↑ | **316.2** | - | - |
| lettura del prompt, Inga (tok/s) | ↑ | 2903.0 | - | - |
| lettura del prompt, Liyab (tok/s) | ↑ | 1490.7 | - | - |
| generazione, Inga (tok/s) | ↑ | 898.8 | - | - |
| generazione, Liyab (tok/s) | ↑ | 284.3 | - | - |
| picco di RAM, Inga (MiB) | ↑ | 818250.0 | - | - |
| picco di RAM, Liyab (MiB) | ↑ | 774330.0 | - | - |
| risposte giuste, Inga | ↑ | 100.0 | - | - |
| risposte giuste, Liyab | ↑ | 10.0 | - | - |
| risposte con lo stesso testo | ≈ | 0.0 | - | - |

### liyab-qualita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| Inga | ↑ | 80.0 | **82.5** | -2.5 |
| Liyab | ↑ | 80.0 | 80.0 | 0.0 |
| Inga meno Liyab | ↑ | 0.0 | **2.5** | -2.5 |
| risposte con lo stesso testo | ≈ | 62.5 | 55.0 | +7.5 |
| tempo di Liyab su quello di Inga | ↑ | **169.9** | **161.6** | +8.3 |
| picco di memoria residente, Inga (MiB) | ↑ | 321050.0 | **369230.0** | -48180.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | 248590.0 | 248590.0 | 0.0 |
| ARC, Inga | ↑ | 90.0 | 90.0 | 0.0 |
| ARC, Liyab | ↑ | 90.0 | 90.0 | 0.0 |
| GSM8K, Inga | ↑ | 70.0 | **75.0** | -5.0 |
| GSM8K, Liyab | ↑ | 70.0 | 70.0 | 0.0 |

### liyab-velocita — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (~512 token), Inga su Liyab | ↑ | **431.9** | **157.5** | +274.4 |
| generazione (128 token), Inga su Liyab | ↑ | **142.2** | 97.1 | +45.1 |
| lettura del prompt, Inga (tok/s) | ↑ | **9997.4** | 3212.1 | +6785.3 |
| lettura del prompt, Liyab (tok/s) | ↑ | **2314.7** | 2039.9 | +274.8 |
| generazione, Inga (tok/s) | ↑ | **1077.2** | 804.6 | +272.5 |
| generazione, Liyab (tok/s) | ↑ | 757.5 | **828.5** | -71.0 |
| picco di memoria residente, Inga (MiB) | ↑ | 287690.0 | **331220.0** | -43530.0 |
| picco di memoria residente, Liyab (MiB) | ↑ | **250830.0** | 250820.0 | +10.0 |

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
| multi-session, diario | ↑ | 50.0 | **100.0** | -50.0 |
| single-session-user, diario | ↑ | **50.0** | 0.0 | +50.0 |
| temporal-reasoning, diario | ↑ | 0.0 | 0.0 | 0.0 |
| abstention, oggi | ↑ | 100.0 | 100.0 | 0.0 |
| knowledge-update, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| multi-session, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| single-session-user, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| temporal-reasoning, oggi | ↑ | 0.0 | 0.0 | 0.0 |
| sessioni scritte nel diario | ↑ | **100.0** | 87.5 | +12.5 |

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
| campo righe | ↑ | 70.0 | **75.0** | -5.0 |
| righe singole | ↑ | 88.0 | **90.0** | -2.0 |

### prova — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| risposta non vuota | ↑ | 100.0 | 100.0 | 0.0 |

### q6k — ↑ più alto è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| generazione con 2 thread, kernel Q6_K v2 su v1 | ↑ | 99.7 | **100.3** | -0.6 |
| generazione con 4 thread, kernel Q6_K v2 su v1 | ↑ | **100.1** | 99.4 | +0.7 |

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
| risposta giusta con rumore | ↑ | 95.0 | **100.0** | -5.0 |
| rifiuto senza la risposta | ↑ | 60.0 | **70.0** | -10.0 |
| passaggio giusto fra gli estratti | ↑ | 100.0 | 100.0 | 0.0 |
| risposte date con rumore | ↑ | 100.0 | 100.0 | 0.0 |

### tokensave — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| giuste con tokensave | ↑ | 45.0 | **60.0** | -15.0 |
| giuste senza strumenti | ↑ | 15.0 | 15.0 | 0.0 |
| giuste con il codice nel prompt | ↑ | **90.0** | 90.0 | 0.0 |
| domande con almeno una chiamata a tokensave | ≈ | 100.0 | 95.0 | +5.0 |
| token del prompt per domanda, con tokensave su codice nel prompt | ↓ | **71.9** | **70.6** | +1.3 |
| token generati per domanda, con tokensave su senza strumenti | ↓ | 133.3 | 116.5 | +16.8 |

### velocita — ↑ più alto è meglio; le voci ↓, più basso è meglio

| Voce | Meglio | Valore | Valore precedente | Differenza |
| --- | :---: | ---: | ---: | ---: |
| lettura del prompt (pp512), Inga su llama.cpp | ↑ | **166.8** | **188.6** | -21.8 |
| generazione (tg128), Inga su llama.cpp | ↑ | 90.6 | **130.0** | -39.4 |
| perplexity, Inga su llama.cpp | ↓ | **99.9** | **99.9** | +0.1 |

## Casi saltati o in errore

- colibri-velocita: RuntimeError: risposta senza usage o senza token: {'prompt_tokens': 512, 'completion_tokens': 0, 'total_tokens': 512} ''

Macchina: x86_64, 4 CPU, Linux-7.0.0-1020-azure-x86_64-with-glibc2.39.
