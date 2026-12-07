# Revisione di electromechanical_devices.tex (7 dicembre 2026)

## Sintesi

Ho corretto e completato electromechanical_devices.tex: il file compila senza errori, senza riferimenti indefiniti e senza overfull box, e passa da 101 a 121 pagine. Le parti incomplete (campo nel traferro del circuito con magnete, attuatore a solenoide della valvola) ora hanno modello, linearizzazione, controllo e un esempio MATLAB.

| Indicatore | Originale | Corretto |
| --- | --- | --- |
| Righe del .tex | 3.434 | 4.405 |
| Pagine del PDF | 101 | 121 |
| Figure | 28 | 43 (15 nuove in TikZ) |
| Rimandi vuoti, quasi tutti a figure inesistenti | 20 | 0 |
| Label vuote | 73 | 0 |
| Riferimenti indefiniti o sbagliati | 31 | 0 |
| Overfull box | 3 | 0 |
| Citazioni nel testo | 0 | 6 |

Ho compilato con TeX Live 2023 su Linux usando le figure vere della cartella `figures/`; manca solo una prova con MiKTeX. Nelle sezioni che seguono i numeri di riga si riferiscono al file originale (commit 4de418b). Le scelte di uniformità sono le stesse dell'altro documento: inglese americano, MATLAB, `\eqref` per ogni equazione.

## Errori tecnici gravi

Ho trovato e corretto 28 errori che cambiano il risultato di un'equazione o il verso di una forza. Li ho verificati a mano, e i segni dei modelli degli attuatori anche sulle figure.

| Righe | Argomento | Errore | Correzione |
| --- | --- | --- | --- |
| 296–306 | Condizioni al contorno | Componenti tangenziali al posto delle normali: B₁ₜ = B₂ₜ e D₁ₜ − D₂ₜ = ρₛ | B₁ₙ = B₂ₙ e D₂ₙ − D₁ₙ = ρₛ, anche nel riepilogo |
| 381 | Potenziali | "∇²φ −+ …" | ∇²φ + ∂(∇·A)/∂t = −ρ/ε |
| 389, 392 | Equazioni d'onda dei potenziali | "∇²A = −με ∂²A/∂t² = −μJ", con un uguale al posto del meno | ∇²A − με ∂²A/∂t² = −μJ, e lo stesso per φ |
| 432 | Teoria quasi-statica | Segno: ∇²φ − ∂(∇·A)/∂t | ∇²φ + ∂(∇·A)/∂t = −ρ/ε |
| 601, 609 | Legge di Ampère in forma integrale | Integrale chiuso ∮ su una superficie aperta | ∫ₛ J·da |
| 641 | Solenoide | H(l/L)I | N(l/L)I |
| 695, 699 | Magnetizzazione | M = B/μ − H | M = B/μ₀ − H |
| 800 | Polarizzazione | P = εχE | P = ε₀χₑE |
| 840, 846 | Carica di polarizzazione | ρ₊ = ρ₋; manca "σ =" | ρ₋ = −ρ₊; aggiunto σ = |
| 986–1000 | Foglio di corrente (esempio) | H₀ al posto di K₀, segno della primitiva, 2·atan al posto di 2x·atan | Corretti e ricontrollati derivando |
| 1027–1039 | Spira circolare | Esponente 2/3 al posto di 3/2; manca π in μ₀m/(2π…) | Corretti |
| 1060 | Potenziale vettore di un campo uniforme | A_y = −½Bx | A_y = +½Bx (così ∇×A = B) |
| 1387 | Modello a correnti | ∇² senza A | ∇²A − ∇(∇·A) = −μ₀(J + ∇×M) |
| 1472–1505 | Magnete cilindrico, modello a correnti | Manca "=", x′ sbagliato, R al posto di R², fattore μ₀/(4π) nel risultato | B_z = (μ₀Mₛ/2)[…] |
| 1536–1589 | Modello a cariche | Manca "+" in B = μ₀(H + M), manca "= 0" in ∇×H, a′ al posto di x′ | Corretti |
| 1697–1709 | Forza nel modello a cariche | Identità vettoriale sbagliata; segno F = −∫ρₘB dv | (∇·U)V; F = +∫ρₘB dv |
| 1762, 1784 | Coppia | Manca π; segno della coppia | Corretti; identità della coppia verificate |
| 1838–1847 | Cilindro bipolare | Componenti di x̂ in coordinate cilindriche, Rφ dφ al posto di R dφ, sin² al posto di sinθ sin², manca "=" | Corretti |
| 2042, 2141 | Circuiti magnetici | Manca "+" fra le riluttanze al denominatore | Corretti |
| 2229 | Circuito con magnete | Segno: −lₘHₘ = +Bᵣlₘ/(…) | Corretto, il punto di lavoro ha Hₘ < 0 |
| 2232 | Circuito con magnete | "Gap field:" senza seguito | Completato (vedi Parti completate) |
| 2357–2390, 2783 | Tensione ai morsetti | Convenzione di segno incoerente | u = φ₊ − φ₋ = −∫₍₋₎^₍₊₎ E·dl ovunque, con spiegazione nella barra mobile (u = −vBh) |
| 2499 | Trasformazione di Lorentz | Fattore γ sbagliato | γ = 1/√(1 − β²), β = v/c |
| 2999 | Bilancio energetico | dW = dψ − dW_mech (manca i) | dW_fld = i dψ − dW_mech |
| 3217–3225 | Attuatore a U, equazione elettrica | Manca "= 0"; segno di R·i | u = (R + R_coil)i + L(x) di/dt + (∂ψ/∂x)v |
| 3243–3258 | Attuatore a U, forza ed equazioni del moto | Fattori scambiati (forza con 2x², f.e.m. con 4x²), segno del termine mozionale, molla senza posizione di riposo | f = −μ₀A_g n²i²/(4x²); di/dt = (2x/(μ₀A_g n²))(u − Ri) + iv/x; molla k(x − x₀) |
| 3386–3393 | Solenoide, equazione meccanica | Segno della forza rispetto alla coordinata del traferro, "− −", riposo della molla | Forza negativa (verso x decrescente) e termine −(k_v/m_v)(x − x₀) |
| equazione solenoid_mech_eq_5 | Solenoide, equazione elettrica | Segno del termine mozionale | −i v_v/(g(1 + (x₀ − x_v)/g)) |

## Riferimenti, label e citazioni

Tutti i rimandi ora puntano all'oggetto giusto: 20 rimandi vuoti, una label con un refuso e 10 rimandi all'equazione sbagliata sono corretti.

- **Rimandi vuoti** (`\ref{}`), 20 in tutto: righe 1289, 1291, 1295, 1467, 1490, 1612, 1720, 1749, 1820, 1876, 1906, 1928, 1954, 2005 (due), 2011, 2019, 2118, 2168, 2214. Diciannove portavano a figure che non esistevano: le ho disegnate in TikZ e collegate. Quello della riga 1749 portava a un esempio, ora `ex_solenoid`.
- **Label con refuso**: `\eqref{labmagnetic_circuit_13}` (1954).
- **Rimandi all'equazione sbagliata**:
    - 247: `maxwell_3` al posto di `maxwell_int_3`.
    - 341: `\eqref{lorentz}` portava alla trasformazione di Lorentz del capitolo 3; ora la forza di Lorentz ha la sua label `lorentz_force`.
    - 427: "potential_8/9 reduce to" diventa `potential_4` e `potential_6`.
    - 505: "presented there" senza rimando; ora rimanda alla sezione quasi-statica.
    - 525: `static_1` al posto di `potential_4`.
    - 742: `constitutive_eq_11` rimandava a se stessa; ora `constitutive_eq_10`.
    - 1236 e 1254: `ft_5` al posto di `ft_2`; 1260: `ft_6` al posto di `ft_3`.
    - 1700: `charge_model_16` al posto di `charge_model_17`.
- **Label vuote**: 73 `\label{}` rimosse.
- **Stile dei rimandi**: `\eqref` per ogni equazione (prima 137 `\ref` e 252 `\eqref`, ora 73 `\ref` solo per figure, tabelle e sezioni e 375 `\eqref`); "Eq.~\eqref" e "Eqs.~\eqref{…} and~\eqref{…}" uniformi.
- **Citazioni**: la bibliografia c'era ma il testo non la citava mai. Ho aggiunto 6 citazioni: Furlani (p1) per le equazioni di Maxwell, l'analisi di campo e il capitolo 3; Woodson e Melcher parte I (p2) per i materiali e le trasformazioni fra riferimenti; parte II (p3) per il tensore degli sforzi di Maxwell.
- **Bibliografia**: titoli completi (Furlani: "Materials, Analysis, and Applications"; Woodson e Melcher: "Fields, Forces, and Motion"), editore, etichette distinte 1968a e 1968b.
- **Altro**: chiavi `width` ripetute in `\includegraphics` (28); metadati del PDF (titolo, autore, soggetto) con `\hypersetup`.

## Errori tecnici minori

Sono imprecisioni che non cambiano i risultati ma confondono chi studia: simboli sbagliati, "=" mancanti, termini impropri, frasi tecnicamente inesatte. Le ho corrette tutte.

| Righe | Dove | Correzione |
| --- | --- | --- |
| 155 | Corrente di spostamento | Solo ∂P/∂t è il moto della carica legata; ε₀∂E/∂t esiste anche nel vuoto |
| 189–190 | Relazioni costitutive | Unità di σ in S/m; definizioni di materiale non lineare, non omogeneo e anisotropo; tensori μ(H), ε(E), σ(E) |
| 215 | Legge di Ampère generalizzata | Include la corrente di spostamento |
| 373 | Potenziali | Parentesi graffa: −μ ∂D/∂t |
| 403–409 | Potenziali ritardati | u → v per la velocità; `\vec{B}`; "time-related" → retarded; H tangenziale (non normale); esempio del cubo: 3 m è la diagonale |
| 627 | Filo rettilineo | Definita I = JπR² e scritto B |
| 693, 715 | Materiali | Moti microscopici (non macroscopici); "magnetically linear" (non electrically) |
| 784–798 | Polarizzazione | Vettore generico rinominato per non confonderlo con A; notazione ρ/J; electrets al posto di ferroelectrics |
| 852 | Potenziale vettore | ∇·B = 0 segue da ∇·(∇×A) = 0, non dal teorema di Stokes |
| 1024 | Spira | ψ′ al posto di φ′ |
| 1307, 1346, 1349 | Energia | "=" mancante in B = ∇×A; dv nella densità di energia; self-energy introdotta prima di "Recall" |
| 1490, 1578, 1604 | Modello a correnti | Modulo di x − x′ riscritto; frase ripetuta; B = μ₀H solo fuori dal magnete; formula 1D scalare |
| 1630–1645 | Magnete a barra | Normali e intervalli x ∈ [−b, b], y ∈ [−a, a]; y → y′; z = −L |
| 1882, 1885 | Circuiti magnetici | Ψᵢ → Φᵢ, Sᵢ → Aᵢ |
| 2046, 2168 | Circuiti magnetici | A_g/A_c ≈ 1 e μ → ∞ (c'era `\circ`) |
| 2094 | Induttanza del circuito con traferro | L ≈ μ₀n²A_g/l_g (A_g, non A_c) |
| 2174–2190 | Magneti | Bᵣ è la rimanenza; "operating point"; il termine trascurato è nel membro sinistro dell'equazione, non nel destro |
| 2255 | Device basics | Frase sull'altoparlante riscritta (era spezzata) |
| 2374–2390 | Circuito RLC | "+" al posto di "="; u → u_C |
| 2467–2479 | Riferimenti in moto | ∂B′/∂t′; quarta equazione magnetoquasistatica ∇·J = 0 nei due riferimenti (punto aperto 7) |
| 2499–2533 | Trasformazioni | v ≪ c (non u ≪ c); ∂f′/∂t′ |
| 2578–2612 | Trasformazioni dei campi | Identità completa per v costante: ∇×(v×A) = v(∇·A) − (v·∇)A; u → v; confronto dei campi nello stesso punto fisico |
| 2655 | F.e.m. mozionale | "TR3–TR3" → TR3 e TR4; u → v |
| 2702, 2713 | Barra mobile | Va scomposto il membro sinistro dell'equazione, non il destro; "upper rail" al posto di "moving bar" |
| 2772, 2817, 2959 | Circuiti in moto | "= 0" mancante; `$\phi$`; l⃗ → dl⃗ |
| 3038–3045, 3149 | Energia e coenergia | "=" mancante; W_fld; dW → W; f·dl |
| 3184, 3201, 3231 | Attuatore | x mancante; frase duplicata; "= ∂ψ/∂i" di troppo |
| 3266, 3281 | Solenoide | "without losses" → nucleo ideale; logica della frase |
| 3306, 3321 | Solenoide | Didascalie sbagliate ("Hydraulic linear actuator during position changing") riscritte |
| 3311–3372 | Solenoide | μ₀; N mancante; L(d) → L(x); ψ(i_c, x); v_v al posto di v; integrale della coenergia riscritto |

## Inglese

Ho riletto tutto il testo, didascalie comprese: 678 delle 3.434 righe originali sono state corrette o riscritte. Alla fine il controllo ortografico (aspell, inglese americano) non segnala nulla e LanguageTool solo scelte di stile.

- **Grammatica e refusi**, per esempio "Maxewell", "source of charge" → sources, "Bound charge arise", "needs to be defined" → need, "inhomogeneou", "specific by" → specified by, "isolated source or sinks", articoli mancanti e accordi soggetto-verbo.
- **Punteggiatura**: virgola dopo le espressioni introduttive (Thus, Therefore, Hence, From symmetry), "e.g.," e "i.e.,", nessun punto finale nei titoli (anche "collection of main results" nel frontespizio).
- **Nomi propri**: Ampère (9 occorrenze), Stokes' theorem, Faraday's law senza articolo, gauge di Lorenz (Ludvig Lorenz, non Lorentz).
- **Uniformità con l'altro documento**: ortografia americana (behavior), "Eq.~\eqref{…}", "Eqs.~\eqref{a} and~\eqref{b}", "Equation" a inizio frase, trattino lungo negli intervalli `\eqref{a}--\eqref{b}`.
- **LaTeX**: le 16 formule con `$$ … $$` ora usano `\[ … \]`; "Constituent relations" → "Constitutive relations" nel titolo della sezione; tabelle nuove con `[H]` come tutte le figure.

## Parti completate

Il documento aggiunge circa 1.000 righe: il campo nel traferro del circuito con magnete, i valori dell'esempio del circuito a C, la valvola a doppio solenoide con il suo controllo e 15 figure.

### Circuiti magnetici

- **Esempio del circuito a C con traferro** (2097): riluttanze e una tabella con H, B, Φ e L con e senza traferro (1,38 mH contro 15,2 mH, rapporto 11 = (R_c + R_g)/R_c), più un commento sulla minore sensibilità alla permeabilità del nucleo.
- **"Gap field"** (2232, prima vuoto): B_g dalla retta di carico, energia nel traferro W_g = −½ BₘHₘVₘ, volume minimo del magnete a (BH)max con lₘ = μ_rm (Aₘ/A_g) l_g. Esempio con NdFeB (Bᵣ = 1,2 T, μₘ = 1,05 μ₀, lₘ = 5 mm, l_g = 1 mm): Hₘ ≈ −158 kA/m, B_g ≈ 0,99 T, W_g ≈ 39 mJ.

### Attuatore a solenoide della valvola proporzionale

Prima era una sottosezione di "Energy analysis" che si fermava al modello del singolo solenoide. Ora è una sezione con otto sottosezioni.

1. **Modello magnetico, equazione elettrica, forza**: la parte esistente, riordinata e con i segni corretti. L(x) = K/(g + x) con K = 2wdμ₀N².
2. **Valvola a doppio solenoide**: traferri x_f = x₀ − x_v e x_r = x₀ + x_v, forza f = (K/2)[i_f²/(a − x_v)² − i_r²/(a + x_v)²] con a = g + x₀, modello non lineare completo.
3. **Modello linearizzato**: costante di forza k_i = KI_c/(a − X_v)², uguale alla costante di f.e.m.; rigidezza magnetica negativa k_m = KI_c²/(a − X_v)³; stabilità se e solo se k_v > k_m (Routh), cioè X_v < a/3 (pull-in). Pilotaggio differenziale con corrente di polarizzazione I₀: k_i = 2KI₀/a², k_m = 2KI₀²/a³.
4. **Controllo di corrente**: modello medio del PWM u = dV_dc con semiponte asimmetrico; PI per cancellazione polo-zero, K_P = ω_c L e K_I = ω_c R_c; ritardo 1,5/f_sw (circa 27° di fase a ω_c = 2πf_sw/20); anti-windup.
5. **Controllo di posizione**: inversione della mappa di forza con forza di polarizzazione F_b (feedback linearization statica), poi PID con derivata sulla misura e tre poli in −ω_p: K_P = 3mω_p² − k_v, K_I = mω_p³, K_D = 3mω_p − b_v. Schema a blocchi del controllo in cascata.
6. **Esempio numerico e MATLAB**: tabella dei parametri e uno script che calcola linearizzazione e guadagni e simula il modello non lineare con il controllo digitale (anelli di corrente a 20 kHz con un campione di ritardo, saturazione a ±24 V).

Con i parametri dell'esempio (K = 4,52·10⁻⁵ H·m, a = 1,5 mm, L = 30,2 mH al centro) il limite di pull-in è 0,5 mm. Un gradino di posizione da 0 a 0,8 mm, oltre quel limite, si assesta al 2% in circa 14 ms con circa il 10% di sovraelongazione; per i primi 2 ms la corrente è limitata dalla tensione di alimentazione e a regime vale 0,83 A (forza 32 N). Lo script è stato provato in Octave 8.4, non in MATLAB.

### Figure nuove (TikZ e pgfplots)

| Figura | Contenuto | Rimandi dell'originale |
| --- | --- | --- |
| fig_ucore_actuator | Attuatore a U con superficie di integrazione per il tensore di Maxwell | 1289, 1291, 1295, 2118 |
| fig_cylinder_magnet | Magnete cilindrico e corrente superficiale equivalente | 1467, 1490 |
| fig_bar_magnet | Magnete a barra e cariche superficiali equivalenti | 1612 |
| fig_magnet_solenoid | Magnete inserito in un solenoide | 1720 |
| fig_bipolar_cylinder | Cilindro magnetizzato diametralmente in campo uniforme | 1820 |
| fig_mc_segments | Circuito magnetico a quattro tratti | 1876 |
| fig_permeance | Permeanza di tre geometrie elementari | 1906, 2005 (due), 2011 |
| fig_bh_soft | Curva B(H) e permeabilità relativa di un materiale dolce | 1928 |
| fig_flux_node | Nodo di flusso | 1954 |
| fig_ccore_gap | Circuito a C con traferro | 2019 |
| fig_magnet_circuit | Circuito con magnete permanente | 2168 |
| fig_load_line | Curva di smagnetizzazione dell'NdFeB e retta di carico dell'esempio | 2214 |
| fig_two_solenoids | Valvola a doppio solenoide | nuova |
| fig_valve_control | Schema a blocchi del controllo | nuova |
| fig_valve_step | Risposta simulata al gradino (dati dallo script) | nuova |

## Punti aperti

Dodici punti restano da decidere: li ho lasciati come descritto qui sotto, e ognuno si cambia in pochi minuti.

1. **Figure della cartella non usate.** Le quattro varianti di `hydraulic_actuator*.eps` (servoattuatore idraulico con valvola a cassetto e due solenoidi) sarebbero la figura d'apertura naturale della sezione sulla valvola. Non le ho inserite perché lì x_v è positivo verso sinistra, mentre nella figura nuova il solenoide forward è a destra. Le altre non usate sono versioni precedenti (`boundary_condition_3–5`, `surface_S*`, `volume_V*`), parti di figure già presenti (`loud_speaker`), figure dell'altro documento (`moving_coil_2`, `servo_*`, `state_space_ctrl_*`, `ct2dt_map`, `test_signals`), `electromagnetic_actuator.eps`, i ritratti di Woodson e Melcher e il logo `MCI_4C`.
2. **Segno della tensione nella barra mobile** (2702–2741). Con il morsetto (+) sulla rotaia superiore viene u = −vBh, e il testo ora lo spiega. In alternativa si sposta il (+) in `moving_coil_1.eps` e si ottiene u = +vBh.
3. **Struttura del capitolo 3.** "Solenoid actuator" era una sottosezione di "Energy analysis"; ora è la sezione "Solenoid actuator of a proportional valve". Per tornare alla struttura di prima basta abbassare i livelli di titolo.
4. **Parametri della valvola** (`tab_valve_parameters`). Sono valori plausibili, non presi da un catalogo.
5. **Script MATLAB.** Provato solo in Octave 8.4; va lanciato una volta in MATLAB.
6. **Compilazione con MiKTeX.** Ho compilato con TeX Live 2023 e le figure vere; manca una prova con MiKTeX.
7. **Equazioni quasi-statiche nei due riferimenti** (2460–2480). Ho sostituito ∇·D = ρ con ∇·J = 0, la forma magnetoquasistatica di Woodson e Melcher, che resta invariante perché J′ = J. Per tenere la legge di Gauss servirebbe anche la trasformazione della densità di carica.
8. **Posizione delle citazioni.** Le citazioni a Furlani (p1) e a Woodson e Melcher (p2, p3) sono state scelte in revisione: va controllato che corrispondano alle fonti seguite.
9. **Abstract.** Prometteva macchine in corrente continua, asincrone e sincrone, modelli dq, perdite nel ferro e modelli termici, che nel testo non ci sono. L'ho riscritto sul contenuto attuale; il vecchio abstract è nella storia del repository (commit 4de418b).
10. **Modello magnetico lineare del solenoide.** Niente saturazione, niente flussi dispersi e niente cono di controllo, che nei solenoidi proporzionali commerciali rende la forza quasi indipendente dalla corsa. Il testo lo dice; un modello con saturazione sarebbe un'aggiunta.
11. **Data del documento.** `\DocDate` è ancora "October 2022".
12. **Avvisi del template** `settings.tex`, comune ai due documenti: `\headheight` troppo piccolo (fancyhdr chiede 25,7 pt), theoremstyle `it` sconosciuto, chemformula e mhchem caricati insieme, nome del pacchetto `boondox-cal` (su Linux il file è `BOONDOX-cal.sty`). Non li ho toccati.

## File nel repository

| File | Contenuto |
| --- | --- |
| `electromechanical_devices.tex` | Sorgente corretto e completato |
| `correzioni_applicate.md` | Elenco delle correzioni e dei punti aperti |
| `revisione.md` | Questo report |
| `electromechanical_devices.diff` | Diff rispetto all'originale (commit 4de418b) |

Il PDF in questa cartella non è ancora stato rigenerato dal sorgente corretto.
