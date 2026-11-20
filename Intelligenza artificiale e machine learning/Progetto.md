
|                                         | Few-shot w/o memory                                                                                                                                                                                                                                                                                                                                                                                                                | Zero shot without memory                                                                                                                                                                                                                                                                                                                              |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inclusione dei dettagli                 | Diagnostica il paziente con questo quadro clinico, partendo da questo esempio:                                                                                                                                                                                                                                                                                                                                                     | Dimmi cos'ha questo paziente avente queste informazioni                                                                                                                                                                                                                                                                                               |
| Interpratazione dei ruoli               | Fai finta di essere un dottore specializzato in endocrinologia, con un paziente presentante questo quadro clinico: partendo da questo esempio:                                                                                                                                                                                                                                                                                     | Fai finta di essere un dottore specializzato in endocrinologia, diagnostica la patologia che affligge questo paziente                                                                                                                                                                                                                                 |
| Uso dei delimitatori                    | Fai finta di essere un dottore specializzato in endocrinologia, con un paziente presentante questo quadro clinico (delimitato da questo tag <quadro><\quadro>) e da questo esempio (delimitato da questo tag <esempio><\esempio>)<br><quadro><\quadro><br><tag><\tag>                                                                                                                                                              | Fai finta di essere un dottore specializzato in endocrinologia, diagnostica la patologia che affligge questo paziente. I dati sono compresi nei seguenti tag XML <esami><\esami>                                                                                                                                                                      |
| Specificare forma e lunghezza di output | Fai finta di essere un dottore specializzato in endocrinologia, con un paziente presentante questo quadro clinico (delimitato da questo tag <quadro><\quadro>) e da questo esempio (delimitato da questo tag <esempio><\esempio>)<br><quadro><\quadro><br><tag><\tag>. <br> Assicurati di spiegare la tua diagnosi in modo chiaro e comprensibile, utilizzando un linguaggio semplice adatto a un lettore senza formazione medica. | Immagina di essere un medico specializzato in endocrinologia. Analizza i dati clinici forniti all'interno dei tag XML <esami>...</esami> e formula una diagnosi per la patologia del paziente. Assicurati di spiegare la tua diagnosi in modo chiaro e comprensibile, utilizzando un linguaggio semplice adatto a un lettore senza formazione medica. |
| Niente tattica                          | Diagnostica il paziente con questo caso clinico, partendo da questo esempio                                                                                                                                                                                                                                                                                                                                                        | Dimmi cos'ha questo paziente.                                                                                                                                                                                                                                                                                                                         |
| Prompt finale                           | Fai finta di essere un dottore specializzato in endocrinologia, con un paziente presentante questo quadro clinico (delimitato da questo tag <quadro><\quadro>) e da questo esempio (delimitato da questo tag <esempio><\esempio>)<br><quadro><\quadro><br><tag><\tag>. <br> Assicurati di spiegare la tua diagnosi in modo chiaro e comprensibile, utilizzando un linguaggio semplice adatto a un lettore senza formazione medica. | Immagina di essere un medico specializzato in endocrinologia. Analizza i dati clinici forniti all'interno dei tag XML <esami>...</esami> e formula una diagnosi per la patologia del paziente. Assicurati di spiegare la tua diagnosi in modo chiaro e comprensibile, utilizzando un linguaggio semplice adatto a un lettore senza formazione medica. |
# Inferenza logica
## Fatti e regole
1. . **Livelli ormonali:**
	- `tsh(Paziente, gravità)` - Indica la gravità del livello di TSH (es. basso, normale, alto).
	- `ft4(Paziente, gravità)` - Indica la gravità del livello di FT4 (es. basso, normale, alto)
	- `ft3(Paziente, gravità)` - Indica la gravità del livello di FT3 (es. basso, normale, alto).
2. . **Sintomi clinici:**
	- `sudorazione_eccessiva(Paziente)` - Indica una sudorazione eccessiva.
	- `intolleranza_al_caldo(Paziente)` - Indica intolleranza al caldo.
	- `frequenza_cardiaca(Paziente, gravità)` - Indica la frequenza cardiaca (es. normale, aumentata).
	- `peso(Paziente, gravità)` - Indica la variazione di peso (es. stabile, perdita, guadagno).
	- `tremore(Paziente, presenza)` - Indica la presenza di tremori.
	- `insonnia(Paziente)` - Indica la presenza di insonnia.
	- `esoftalmo(Paziente)` - Indica la presenza di esoftalmo.
	- `pressione_arteriosa(Paziente, gravità)` - Indica la pressione arteriosa (es. normale, elevata).
	- `aumento_dell_appetito(Paziente)` - Indica un aumento dell'appetito.
	- `diarrea(Paziente)` - Indica la presenza di diarrea.
	- `tachipnea(Paziente)` - Indica una respirazione accelerata.
	- `palpitazioni(Paziente)` - Indica la presenza di palpitazioni.
	- `dolore_ossuto(Paziente)` - Indica dolore osseo.
	- `perdita_dei_capelli(Paziente)` - Indica perdita dei capelli.
	- `irregolarità_mestruale(Paziente)` - Indica irregolarità mestruale.
	- `irritabilità(Paziente)` - Indica irritabilità.
	- `debolezza_muscolare(Paziente)` - Indica debolezza muscolare.
3. **Esami di laboratorio e strumentali:**
	- `trAb(Paziente)` - Indica la presenza di anticorpi contro il recettore della tiroide (TRAb).
	- `captazione_scintigrafica(Paziente, gravità)` - Indica la captazione scintigrafica (es. normale, aumentata).
	- `ecografia_tiroide(Paziente, gravità)` - Indica i risultati dell'ecografia tiroidea (es. normale, anomalo).


---

# Ipopitituarismo
Certamente. Sulla base delle fonti fornite e seguendo il formato dei predicati che hai definito in precedenza, ecco una descrizione dei sintomi, esami strumentali e esami di laboratorio rilevanti per la diagnosi di ipopituitarismo, escludendo quelli già presenti o specifici per la tiroide.

**Sintomi Clinici per la Diagnosi di Ipopituitarismo**

I sintomi dell'ipopituitarismo sono spesso aspecifici e a insorgenza insidiosa. Di seguito sono elencati i sintomi specifici menzionati nelle fonti che non erano presenti nella lista dei predicati per i disturbi tiroidei:

- `infertilità_secondaria(Paziente)`
- `amenorrea_secondaria(Paziente)`
- `perdita_peso_graduale(Paziente)`
- `astenia(Paziente)`
- `fatigue(Paziente)`
- `disturbi_visivi(Paziente)`
- `disturbi_comportamentali(Paziente)`
- `disturbi_memoria(Paziente)`
- `disturbi_sonno(Paziente)`
- `comportamento_aggressivo(Paziente)`
- `agalattia(Paziente)`
- `segni_insufficienza_surrenalica_acuta(Paziente)`
- `perdita_coscienza(Paziente)`
- `ritardo_puberta(Paziente)`
- `bassa_statura(Paziente)`
- `disturbi_regolazione_temperatura(Paziente)`
- `disturbi_regolazione_sete(Paziente)`
- `disturbi_regolazione_appetito(Paziente)`
- `cefalea(Paziente)`

**Esami Strumentali per la Diagnosi di Ipopituitarismo**

L'imaging della regione sellare e parasellare è fondamentale per identificare le cause dell'ipopituitarismo. La **Risonanza Magnetica (RM)** è l'esame di scelta.

- `rmn_ipofisi(Paziente, tipo_risultato)`: Questo predicato descrive i risultati specifici della RM dell'ipofisi. `tipo_risultato` può assumere valori come:
    - `ipoplasia_anteriore`
    - `sella_vuota_parziale`
    - `sella_vuota_completa`
    - `spot_luminoso_posteriore_ectopico`
    - `massa_sellare_parasellare`
    - `ingrossamento_acuto`
    - `emorragia`
    - `apoplessia`
- `rmn_encefalo(Paziente, tipo_risultato)`: Questo predicato descrive i risultati di una RM dell'encefalo che possono indicare cause di ipopituitarismo. `tipo_risultato` può assumere valori come:
    - `tubercolomi_sella_soprasella`
    - `ascesso_sella_soprasella`
    - `masse_cistiche_sella`
    - `siderosi_ipofisaria`
    - `riduzione_altezza_volume_ipofisi`
    - `idrocefalo`
    - `lesione_ipotalamo_peduncolo`
- `angiografia(Paziente, tipo_risultato)`: Utilizzata in casi specifici come emorragia subaracnoidea. `tipo_risultato` può essere:
    - `aneurismi`
- `esame_istopatologico(Paziente, tipo_risultato)`: Predicato per l'esame istopatologico. `tipo_risultato` può essere:
    - `infiltrazione_infiammatoria_ipotalamo`
    - `infiltrazione_infiammatoria_ipofisi`
    - `ascesso`
    - `cisti_parassitaria`

**Esami di Laboratorio per la Diagnosi di Ipopituitarismo**

La valutazione dei **livelli ormonali** è centrale per la diagnosi di ipopituitarismo. Molti di questi ormoni (ACTH, LH, FSH, GH) e i loro ormoni bersaglio sono specifici dell'asse ipotalamo-ipofisi-ghiandola bersaglio non tiroidea o dell'ipofisi stessa. Anche i test dinamici e la valutazione dell'asse AVP sono importanti.

- `livello_acth(Paziente, stato)`: Livello di ACTH. `stato` può essere `basso`, `normale`, `alto`.
- `livello_cortisolo(Paziente, stato)`: Livello di cortisolo. `stato` può essere `basso`, `normale`, `alto`.
- `test_stimolazione_cortisolo(Paziente, risultato)`: Risultato dei test di stimolazione per il cortisolo. `risultato` può essere `deficiente`, `normale`.
- `livello_lh(Paziente, stato)`: Livello di LH. `stato` può essere `basso`, `normale`, `alto`.
- `livello_fsh(Paziente, stato)`: Livello di FSH. `stato` può essere `basso`, `normale`, `alto`.
- `livello_estradiolo(Paziente, stato)`: Livello di estradiolo. `stato` può essere `basso`, `normale`, `alto`.
- `livello_gh(Paziente, stato)`: Livello di GH. `stato` può essere `basso`, `normale`, `alto`.
- `test_stimolazione_gh(Paziente, risultato)`: Risultato dei test di stimolazione per il GH. `risultato` può essere `deficiente`, `normale`.
- `livello_igf1(Paziente, stato)`: Livello di IGF-1. `stato` può essere `basso`, `normale`, `alto`.
- `livello_prolattina(Paziente, stato)`: Livello di prolattina. `stato` può essere `basso`, `normale`, `alto`.
- `deficienza_avp_di(Paziente)`: Indica la presenza di carenza di Arginina Vasopressina (Diabete Insipido centrale).
- `livello_sodio_sierico(Paziente, stato)`: Livello di sodio nel siero. `stato` può essere `basso`, `normale`, `alto`.
- `livello_osmolalita_plasmatico(Paziente, stato)`: Livello di osmolalità plasmatica. `stato` può essere `basso`, `normale`, `alto`.
- `livello_osmolalita_urinaria(Paziente, stato)`: Livello di osmolalità urinaria. `stato` può essere `basso`, `normale`, `alto`.
- `anticorpi(Paziente, tipo_anticorpo, risultato)`: Presenza di specifici autoanticorpi. `tipo_anticorpo` può essere `anti_adh`, `anti_rabphilin3a`, `anti_ipofisi`. `risultato` può essere `positivo`, `negativo`.
- `livello_ferritina_sierica(Paziente, stato)`: Livello di ferritina sierica, importante in casi di sovraccarico di ferro. `stato` può essere `basso`, `normale`, `alto`.

Questi predicati coprono gli aspetti principali della diagnosi di ipopituitarismo descritti nelle fonti, distinguendoli dalle caratteristiche specifiche dei disturbi tiroidei che hai menzionato precedentemente.