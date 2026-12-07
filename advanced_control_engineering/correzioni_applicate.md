# Correzioni applicate ad advanced_control_engineering.tex (7 dicembre 2026)

File corretto: `C:\github\pwr-control\advanced-control-engineering\advanced_control_engineering\advanced_control_engineering.tex`

Copia dell'originale: `review/advanced_control_engineering.originale-2026-12-07.tex` (identico al file nel repository prima delle modifiche, sha256 c563b0fc…). Puoi anche tornare indietro con `git checkout -- advanced_control_engineering/advanced_control_engineering.tex`.

Diff completo: `review/advanced_control_engineering.diff` (oppure `git diff` nel repository). I numeri di riga qui sotto si riferiscono al file **originale**.

## Verifica

- Compilazione completa (pdflatex, 3 passate) senza errori: 0 label duplicate (prima 37 label duplicate e 124 avvisi "multiply defined"), 0 riferimenti indefiniti, 0 citazioni indefinite (prima 3).
- La prova l'ho fatta con TeX Live 2023 su Linux e con le figure sostituite da segnaposto: ti consiglio una compilazione con MiKTeX per controllare le figure. Nessun percorso di figura è cambiato, tranne la maiuscola in `ocv_soc_1.eps` e `ocv.eps` (ora coincidono con i nomi dei file, utile su Linux/Overleaf).
- Toccate circa 1.560 righe su 18.017; il file passa da 18.017 a 17.901 righe (63 righe contenevano solo una `\label{}` vuota, il resto viene dalla riscrittura della derivazione del controllo ottimo).

## Cosa ho cambiato

### Errori tecnici gravi (tutti i 23 del report)
- Polinomio caratteristico desiderato con integratore: produttoria su n+1 poli, non sommatoria (3782, 17072, 17086).
- Lyapunov: le condizioni sono sufficienti e la stabilità semplice richiede solo V̇ ≤ 0 (5302-5303); esempio del gradiente variabile, definizione di definita negativa, teorema di instabilità.
- Controllo ottimo: condizioni necessarie ricavate dalla variazione prima di J' (∇H = 0, λ̇ = −H_x, condizione finale), sia a stato finale fisso sia libero (5751-5969); caso discreto con derivate parziali (6298-6300); soluzioni DARE per t_s = 10 ms (6742-6758).
- RLS: segni, lemma di inversione e ordine di calcolo di γ(k).
- MPC: indici della predizione e Δu (8514, 8529, 8537); label eq1…eq15 e ks1…ks5 duplicate che facevano puntare i rimandi alle equazioni sbagliate.
- MRAC (8789-8833): u = −k y + r, k* = a_p + a_m e segno della legge adattativa; sospensione attiva: dimensioni della legge adattativa.
- Motore asincrono: T1 non ortogonale, segno dei termini di velocità, espressione della coppia.
- Batteria: efficienza di carica, isteresi rispetto al SOC; BMS: Q in A·s (o fattore 3600), uscita misurata y = v, fattore N in C (14710, 14824, 14929-14956).
- LRCL: coefficiente a1; modello termico: R_th^in = 1/(ṁc).
- Bobina mobile: legge di Faraday per la spira in moto, Cayley-Hamilton applicato alla matrice ad anello chiuso.
- Pendolo su carrello: termine di gravità, matrice A, vettore esteso, `place()` al posto di `acker()`.
- Segway: Lagrangiana, forza generalizzata e segno della gravità, propagato fino alla linearizzazione (14501-14656).
- PMSM con EKF: dimensioni di B, equazione meccanica (fattore p²), `\L` che non compilava, predizione con il modello non lineare (15198-15344).
- Tabella space vector: v6 adiacente a v5 (15711).
- Cuscinetto magnetico: u20 = 0, a31 = 0, h41 e h42 rispetto a u, rigidezza negativa f = k_i i + k_s y (16960-17091, 17834-17836).

### Altre correzioni tecniche (selezione)
- PMSM: L^{αβ} = L_μ + 3/2 L_a, segno nel riferimento dq, bilancio energetico; generatore di riferimenti di corrente con il fattore 3/2·p e ϑ̂ coerente (15756-15779); equazione meccanica 16004-16006.
- BMS: la jacobiana non è proporzionale a |i| (14916-14943, ora A(k|k−1) = e^{t_s Ã}); γ = 1 dichiarato; C1 descritta come ramo di diffusione.
- Motore asincrono con Kalman: atan2 con argomenti nell'ordine giusto (16341), osservatore ad anello aperto discreto (1 − α t_s), flusso rotorico (non "permanent magnet"), Ψ in Wb.
- Armonica: cos(ω k t_s); matrici di rotazione (non "hermitian").
- Cuscinetto: Δu a 2 componenti (17024), unità della polarizzazione M coerente con l'appendice.
- Appendice A: fattore di Lorentz γ = 1/√(1−β²), ∂B'/∂t' nel riferimento mobile, "= 0" mancanti, confronto dei campi nello stesso punto fisico (17510-17512).
- Appendice B: forza f = +∂W_a/∂s, B_a al posto di B_l, ∮ nella legge di Ampère, frase guasta a 17826, u = L_d di/dt valida a traferro fisso.
- Altri: osservatore (−μ1μ2μ3), massa-molla-massa (seconda equazione di Lagrange, segno di M̃, inversa destra di T), legge di feedback linearization con ḣ_d, carico f_l = b_l v, LQR (K con A, doppio integratore, J_ss), LQI r(k+1), Kalman e(k|k−1), unità siunitx.

### Riferimenti, label e citazioni
- 37 label duplicate rinominate e rimandi riallineati; 83 `\label{}` vuote rimosse (una è diventata una label vera); `\ref{}` vuoti (che stampavano "(10.9)") corretti.
- Citazioni indefinite: `\cite{p27}`, `\cite{p28}` → `\cite{Khalil1}`, `\cite{Slotine}` (4382); `\cite{p14}` → `\cite{jackson}` (9410).
- Citazioni aggiunte: `\cite{furlani,woodson1}` in "Moving Reference Frames", `\cite{schweitzer}` in "Propaedeutic Fundamentals for Magnetic Bearings" (il testo li segue da vicino).
- `\ref` → `\eqref` per tutti i rimandi a equazioni (84), "Eq.~\eqref" uniforme; "Figure~\eqref" → "Figure~\ref".
- Chiavi `width` ripetute in `\includegraphics`; metadati PDF (titolo, autore).

### Inglese
- Grammatica e refusi in tutto il testo, capitolo per capitolo, comprese le didascalie con ".." finale.
- Uniformità: Ljapunov → Lyapunov (44, anche il titolo del capitolo), MATLAB/Simulink, "with respect to", ortografia americana (behavior, neighborhood, analyze, linearized…), titoli senza punto finale, "Non-Homogeneous", modelization → modeling, "Control of a Harmonic".
- Bibliografia: Feynman, Furlani, Gibbs, Münchhof, coautori di Lewis, titoli di Plett, Hanselman, Strang, Merkin (Springer 1997), Verhaegen, Costa, Manring, Lévine e punti finali mancanti; chiave `pyrhönen` → `pyrhonen` (mai citata).

## Cosa non ho cambiato (serve una tua decisione)
1. Cuscinetto magnetico, coerenza energetica (16798-16848): con L1 = λ/(s−y) la forza coerente è λ i²/(2(s−y)²), non λ i²/(s−y)². L'appendice (17772, 17822) è coerente con L = 2λ/s. Correggere vuol dire scegliere fra L1 = 2λ/(s−y) e dimezzare la forza, e rifare la linearizzazione.
2. Segway: la coppia motore e l'attrito b2 devono riferirsi alla stessa coordinata relativa (α−ϑ o α+ϑ) (14517, 14528-14530).
3. BMS: M = 125 V di isteresi su un pacco da circa 685 V (14773) mi sembra troppo; controlla valore o unità.
4. Sezioni incomplete: "Simulation results tbd." (12416-12417), "Adaptive State Observer Implementation with EKF" vuota (15019-15020), EKF per la capacità annunciato ma mai presentato (14698), Segway che si ferma al modello (14688-14689), LRCL che finisce a metà (11710-11713), risultati senza commento (armonica 16728-16777, cuscinetto 17144-17186).
5. Abstract (riga 25): promette input-output linearization e sliding mode, che nel testo non ci sono, e colloca LQR/MPC nella "parte finale". Anche frontespizio: "Technical Research Report", "Lecture notes" e "This book" insieme.
6. Citazioni scelte da me al posto di p27, p28, p14: confermale.
7. LQR: le figure a 7033-7102 sono identiche; esempio 60/70 °C a 6070-6081 (in Lewis l'esempio è in Fahrenheit); concetto del costo LQI a 7149-7177.
8. Somme da k = −∞ a 850 e 858 (altrove da k = 0).
9. PMSM-MPC: il ritardo di calcolo non è compensato (15816, 15825); nel codice MATLAB la scelta del ramo confronta numeri reali in uguaglianza (15875-15975); la figura pmsm_ctrl_ab_2.eps compare due volte (15120 e 16036).
10. Refuso "posisiton" dentro le figure observer_2.eps e observer_3.eps (va corretto nella figura, non nel .tex).
11. Notazione del filtro di Kalman x(k|k) "a priori" non standard: l'ho lasciata perché è coerente in tutto il documento.
12. Il README.md del repository dice ancora "Ljapunov Stability".
