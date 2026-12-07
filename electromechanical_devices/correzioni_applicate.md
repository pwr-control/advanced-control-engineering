# Correzioni applicate a electromechanical_devices.tex (7 dicembre 2026)

File corretto: `electromechanical_devices/electromechanical_devices.tex`

L'originale è nella storia del repository, al commit 4de418b: `git show 4de418b:electromechanical_devices/electromechanical_devices.tex`.

Diff completo: `electromechanical_devices.diff` in questa cartella (oppure `git diff 4de418b -- electromechanical_devices/electromechanical_devices.tex`). Report con l'elenco completo degli errori: `revisione.md` in questa cartella. I numeri di riga qui sotto si riferiscono al file **originale**.

## Verifica

- Compilazione completa (pdflatex, 3 passate) con TeX Live 2023 su Linux e con le figure vere della cartella `figures/`: 0 errori, 0 riferimenti indefiniti, 0 label duplicate, 0 overfull box (prima 3). Il PDF passa da 101 a 121 pagine.
- Prima c'erano 20 `\ref{}` vuoti, 73 `\label{}` vuote, una label con un refuso e 10 rimandi che portavano all'equazione sbagliata.
- Il file passa da 3.434 a 4.405 righe; 678 righe originali sono state corrette o riscritte. Nessun percorso di figura è cambiato.
- Script MATLAB della valvola provato in Octave 8.4 (il listato è nella sezione "Numerical example and MATLAB implementation").
- Ortografia controllata con aspell (inglese americano) e stile con LanguageTool.

## Cosa ho cambiato

### Errori tecnici gravi (28, elenco completo nel report)
- Condizioni al contorno: componenti normali, non tangenziali, B1n = B2n e D2n − D1n = ρs (296-306).
- Potenziali: equazioni d'onda con "=" al posto di "−" (389, 392), segni in 381 e 432; gauge di Lorenz.
- Ampère in forma integrale: ∫ su superficie aperta, non ∮ (601, 609); solenoide N(l/L)I (641).
- Materiali: M = B/μ0 − H (695, 699), P = ε0 χe E (800), cariche di polarizzazione ρ− = −ρ+ (840, 846).
- Potenziale vettore: foglio di corrente (986-1000), spira con esponente 3/2 e π (1027-1039), A_y = +½Bx (1060).
- Modello a correnti e a cariche: ∇²A (1387), magnete cilindrico B_z = (μ0 Ms/2)[…] (1472-1505), "+" e "= 0" mancanti (1536-1589), forza F = +∫ρm B dv e identità vettoriale (1697-1709), coppia (1762, 1784), cilindro bipolare (1838-1847).
- Circuiti magnetici: "+" mancanti fra le riluttanze (2042, 2141), segno nel circuito con magnete (2229).
- Capitolo 3: convenzione u = φ+ − φ− = −∫E·dl ovunque (2357-2390, 2783), γ = 1/√(1−β²) (2499), dW_fld = i dψ − dW_mech (2999).
- Attuatore a U: equazione elettrica (3217-3225), fattori 4x² e 2x² scambiati fra forza e f.e.m., segno del termine mozionale, molla k(x − x0) (3243-3258).
- Solenoide: segno della forza e della molla nell'equazione meccanica (3386-3393), segno del termine mozionale nell'equazione elettrica.

### Riferimenti, label e citazioni
- 20 `\ref{}` vuoti: 19 portavano a figure che non esistevano, ora disegnate in TikZ (15 figure nuove in tutto, elenco nel report); quello a 1749 porta all'esempio del solenoide.
- `\eqref{labmagnetic_circuit_13}` (1954); rimandi sbagliati a 247, 341 (portava alla trasformazione di Lorentz invece che alla forza: nuova label `lorentz_force`), 427, 505, 525, 742, 1236, 1254, 1260, 1700.
- 73 `\label{}` vuote rimosse; `\eqref` per tutti i rimandi a equazioni; chiavi `width` ripetute in `\includegraphics` (28); metadati PDF.
- Il testo non citava mai la bibliografia: 6 citazioni aggiunte (Furlani p1, Woodson e Melcher p2 e p3); voci bibliografiche completate.

### Altre correzioni tecniche (selezione)
- Corrente di spostamento (155), unità di σ e definizioni dei materiali (189-190), potenziali ritardati e H tangenziale (403-409), "magnetically linear" (715), electrets (798), ∇·(∇×A) = 0 al posto di Stokes (852).
- A_g/A_c ≈ 1 e μ → ∞ (c'era `\circ`, 2046, 2168), L ≈ μ0 n² A_g/l_g (2094), B_r è la rimanenza (2174), operating point (2188).
- Riferimenti in moto: ∂/∂t′, v ≪ c, identità ∇×(v×A) completa, campi confrontati nello stesso punto fisico (2478-2612), "TR3-TR3" (2655).
- Energia e coenergia: "=" mancanti, W_fld, f·dl (3038-3149); frase duplicata (3201); didascalie sbagliate "Hydraulic linear actuator…" (3306, 3321); L(x) e ψ(i_c, x) (3334, 3342).

### Parti completate
- "Gap field" del circuito con magnete (2232, era vuoto): B_g, energia nel traferro W_g = −½ B_m H_m V_m, progetto a (BH)max, esempio con NdFeB e figura della retta di carico.
- Esempio del circuito a C: tabella con H, B, Φ e L con e senza traferro (1,38 mH contro 15,2 mH).
- Attuatore a solenoide, ora sezione "Solenoid actuator of a proportional valve" con 8 sottosezioni: modello magnetico, equazione elettrica, forza, valvola a doppio solenoide, modello linearizzato (k_i, k_m, stabilità k_v > k_m, pull-in a a/3, pilotaggio differenziale), controllo di corrente (PI per cancellazione polo-zero, PWM, ritardo, anti-windup), controllo di posizione (inversione della forza con F_b, PID per piazzamento dei poli), esempio numerico con listato MATLAB e risposta simulata.

### Inglese
- Grammatica e refusi in tutto il testo, didascalie comprese; Ampère, Stokes' theorem, Lorenz gauge; ortografia americana; `$$…$$` → `\[…\]`; "Constituent relations" → "Constitutive relations"; titoli senza punto finale.

## Cosa non ho cambiato (serve una tua decisione)
1. Figure non usate in `figures/`: le quattro `hydraulic_actuator*.eps` andrebbero bene come figura d'apertura della sezione sulla valvola, ma lì x_v è positivo verso sinistra e nella figura nuova il solenoide forward è a destra. Se vuoi ne inserisco una e allineo la convenzione. Le altre non usate sono versioni vecchie, figure dell'altro documento, i ritratti di Woodson e Melcher e il logo MCI_4C.
2. Barra mobile (2702-2741): con il (+) sulla rotaia superiore u = −vBh, ora spiegato nel testo; in alternativa si sposta il (+) in `moving_coil_1.eps`.
3. "Solenoid actuator" è passata da sottosezione di "Energy analysis" a sezione.
4. I parametri della valvola sono plausibili ma scelti da me, non da un catalogo.
5. Script MATLAB provato solo in Octave.
6. Manca una compilazione con MiKTeX.
7. Equazioni quasi-statiche nei due riferimenti (2460-2480): ∇·D = ρ sostituita da ∇·J = 0 (forma magnetoquasistatica, invariante con J′ = J).
8. Posizione delle citazioni a Furlani e a Woodson e Melcher: confermala.
9. Abstract riscritto: l'originale prometteva macchine DC, asincrone e sincrone, modelli dq, perdite nel ferro e modelli termici, che nel testo non ci sono.
10. Solenoide con modello magnetico lineare: niente saturazione, flussi dispersi o cono di controllo.
11. `\DocDate` è ancora "October 2022".
12. Avvisi di `settings.tex` (comune ai due documenti): `\headheight`, theoremstyle `it`, chemformula insieme a mhchem, nome `boondox-cal`.
