# DECISIONS.md — Simulador de circulació ferroviària amb telègraf (1912)

Fitxer que acompanya `simulador.html`. Recull:

0. Consideracions: el que no vam tenir en compte en escriure la proposta i com l'hem tractat.
1. Les interpretacions de la secció 4 (I1–I17) i on són al codi.
2. Els valors de `CONFIG` que s'han fet servir.
3. Totes les decisions que no eren al paper ni a la secció 4, marcades **[AFEGIT]**.
4. Per a cada regla de l'Annex B (P1–P6), les funcions que la implementen.
5. Els forats previstos i els forats observats, sense arreglar.
6. Les taules d'avaluació i com s'ha comprovat que cap actor accedeix al món.

Les etiquetes `[P..]` i `[I..]` també surten als comentaris del codi. El codi és dins de `simulador.html`, organitzat en blocs: `CONFIG`, `DADES`, `MON`, `ACTORS_NOSTRE`, `AVALUACIO` (tots dins de `<script id="nucli">`, sense DOM) i `UI` (dins de `<script id="ui">`).

El simulador només té el nostre protocol. El protocol d'exemple de la secció 6 de l'enunciat i l'interruptor «Veritat o pissarra» de la pàgina s'han tret: el mapa mostra sempre el que passa de debò, i la pissarra de la central es pot consultar a la pestanya «Central» de les llibretes.

---

## Consideracions

### Trens que comencen el recorregut en una estació

Quan vam escriure la nostra proposta no vam tenir en compte el que diu l'enunciat (M9): els trens que surten d'una estació i que no venen de cap altra hi apareixen 10 minuts abans de l'hora de sortida, a la via que estigui lliure. Nosaltres pensàvem que aquests trens ja ocupaven una via de l'estació.

Els trens continuen apareixent 10 minuts abans, com diu l'enunciat. El que hem fet és que, quan es dona l'ordre definitiva perquè un tren surti cap a una altra estació, la via on entrarà en aquella estació es considera ocupada des d'aquell moment. Per tant, el pròxim tren que hi aparegui es posa a la via lliure següent, i no a la del tren que ha d'arribar, de manera que no xoquen.

**Com s'ha implementat** (**[AFEGIT] A15**, només al protocol nostre):

- L'ordre definitiva de sortida és el telegrama «Tren X pot sortir.» de la central. La via que queda ocupada és la Z de l'últim «Tren X ha d'anar a estació T per via Z…».
- La via Z de T es considera ocupada des que la central envia el «pot sortir» fins que X entra a T. Compta des que s'envia, encara que el telegrama es perdi.
- Un tren que apareix a T es posa a la via de pas de número més baix que no tingui cap tren ni estigui en aquesta situació. Si no n'hi ha cap, espera que se n'alliberi una, com ja passava quan totes les vies eren plenes.
- És una regla del món, que és qui posa els trens que apareixen. Els actors no en saben res i no canvien, i la pissarra de la central tampoc.
- Al registre surt la via que s'ha saltat, per exemple: «T105 apareix a A, via 2 (la via 1 és per a T102, que ja pot sortir cap aquí)».
- Al codi: `Mon.apuntaViaDonada`, `Mon.aplica` (telegrames), `Mon.fase1` (aparicions) i `Mon.arriba`.

**Els tres xocs que ja no passen:**

| Escenaris | Abans | Ara |
|---|---|---|
| 1, 3, 5 | T102 té «pot sortir» de B cap a la via 1 d'A (09:16). A les 09:20 T105 apareix a A a la via 1 i a les 09:27 T102 hi entra: xoc. | T105 apareix a la via 2. T102 entra a la via 1 a les 09:27 sense xoc. |
| 2, 6 | T101 té «pot sortir» de D cap a la via 1 d'E (08:07). A les 08:20 T102 apareix a E a la via 1 i a les 08:25 T101 hi entra: xoc. | T102 apareix a la via 2. T101 arriba a les 08:25 sense xoc. |
| 3 | M201 té «pot sortir» de D cap a la via 2 d'E (09:17) i s'avaria pel camí. A les 10:00 M202 apareix a E a la via 2 i a les 10:43 M201 hi entra: xoc. | M202 apareix a la via 3. M201 arriba a les 10:43 sense xoc. |

**Resultats del protocol nostre** (CONFIG per defecte):

| Escenari | Abans | Ara (A15) |
|---|---|---|
| 1 Normal | xoc a A (09:27) · 4/8 viatgers · 49,3 min · 1/2 mercaderies | cap accident · 4/8 · 44,5 min · 1/2 |
| 2 Retard | xoc a E (08:25) i descarrilament a A (09:34) · 2/8 · 8,5 min · 0/2 | descarrilament a A (09:34) · 4/8 · 39 min · 1/2 |
| 3 Avaria | xoc a A (09:27) i xoc a E (10:43) · 4/8 · 64 min · 0/2 | cap accident · 5/8 · 51 min · 1/2 |
| 4 Telègraf caigut | cap accident · 1/8 · 49 min · 0/2 | igual |
| 5 Rellotge | xoc a A (09:27) · 4/8 · 49,3 min · 1/2 | cap accident · 4/8 · 44,5 min · 1/2 |
| 6 Tot alhora | xoc a E (08:25) · 0/8 · — · 0/2 | cap accident · 1/8 · 33 min · 0/2 |

L'únic accident que queda és el descarrilament de l'escenari 2, que no té res a veure amb les aparicions: és el forat F1 (agulla compartida). Com que ara els trens van més lluny, al final del dia es veu un altre forat, l'interbloqueig a C i D (F15). I la regla deixa una finestra oberta abans del «pot sortir» (F16), que només s'ha vist amb reenviaments.

---

## 1. Interpretacions de la secció 4

| | Interpretació | Com s'ha implementat | On |
|---|---|---|---|
| I1 | Per trams: cada autorització cobreix un sol tram S→T. Tots els trens paren a totes les estacions. | Cada sol·licitud i cada ruta és d'una estació a la veïna. A → C són dues autoritzacions (A→B i B→C). | `Central.revisaCua`, `CapEstacio.decideix` (pas 1) |
| I2 | El cap demana la sortida quan veu el tren aturat: a l'origen, quan apareix; a les intermèdies, quan arriba. No demana res per als trens que acaben a la seva estació. Coneix l'horari i el destí dels mercaderies. | El primer minut que el cap veu el tren, si l'estació no és la final, telegrafia la sol·licitud. Només una per tren i estació. | `CapEstacio.decideix` (pas 2), `filesHorariEstacio` |
| I3 | Un tren passa a ser «últim usuari» d'una via d'un tram quan la central l'hi assigna i la deixa de bloquejar quan la central rep «ha arribat». | `pissarra.trams[tram][via] = {ultim: X, arribat: false}` en assignar; `arribat = true` en rebre «ha arribat». | `Central.revisaCua`, `Central.rebArribada` |
| I4 | Cua per ordre d'arribada, sense prioritats. Només vies de pas, mai la morta. | Es revisa la cua cada minut, en ordre. Cada sol·licitud que no es pot concedir es queda a la cua i es mira la següent. La via Z és la via de pas lliure i no reservada de número més baix. | `Central.revisaCua` |
| I5 | H = hora de sortida de l'horari (viatgers) o hora de la central en decidir (mercaderies). El cap no deixa sortir abans que el seu rellotge marqui H. | `H` es calcula a la central. El cap mana la bandera quan té «pot sortir» i `rellotge ≥ H`. | `Central.revisaCua`, `CapEstacio.decideix` (pas 3) |
| I6 | Formats nous (sol·licitud, agulles a l'estació receptora, agulles a punt, pot sortir, hora). El text de cada telegrama és exactament el format. | Tots els textos surten de `FORMAT` i els actors els llegeixen amb `LLEGEIX` (expressions regulars sobre el text exacte). El que no diu el text no ho sap ningú. | `FORMAT`, `LLEGEIX` |
| I7 | La Z dels formats del paper és la via de l'estació d'arribada. | «ha d'anar … per via Z» i «ha arribat … per via Z» fan servir la via de T. | `Central.revisaCua`, `CapEstacio.decideix` |
| I8 | La central no s'assabenta de les retirades a cotxeres i continua creient que la via és ocupada. | Cap missatge ho diu: la pissarra no canvia quan el tren desapareix. | (absència de codi; el món retira el tren a `Mon.fase1`) |
| I9 | Per defecte ningú no reenvia res. Amb un número N, reenviament i descart de duplicats. | `CONFIG.REENVIAR_SI_NO_RESPOSTA_MIN = null`. Si és un número: vegeu [AFEGIT] A13. | `Central.reenvia`, `CapEstacio.decideix` (pas 5) |
| I10 | La central envia «Hora de la central: HH:MM» a les 06:30 i cada 60 min. El cap posa el rellotge a l'hora escrita, sense compensar els 2 minuts. | Sincronitzacions a les 06:30, 07:30 … 12:30. En rebre-la (2 minuts tard), el cap posa el rellotge a l'hora escrita: des d'aleshores, els rellotges de les estacions van 2 minuts endarrerits. | `Central.decideix`, `CapEstacio.decideix` (pas 1) |
| I11 | Arribada prevista = H + temps del tram segons el tipus de tren. Si 15 min després (rellotge de T) no ha arribat: telegrama «no ha arribat» i una persona a peu cap a S. Una sola vegada per tren i tram. El paper que porta el missatger no canvia cap decisió. | Temporitzador a `llibreta.esperats` i `llibreta.temporitzadors`. El missatger és del món (5 km/h) i apunta els trens aturats que troba. El cap de S apunta el paper a `papersRebuts` i prou. | `CapEstacio.decideix` (pas 4), `Mon.aplica('missatger')`, `Mon.fase5` |
| I12 | La redundància de telègrafs no es pot implementar. | **No implementable al món donat**: el món de l'enunciat només té una línia per estació. | — |
| I13 | El maquinista només surt amb «endavant» per al seu tren i com a mínim 1 minut aturat. Para a la següent. Si s'avaria, no fa res. | Tal com diu. Parar a l'estació següent ho fa el món. | `Maquinista.decideix` |
| I14 | La persona de banderes mostra «endavant tren X» quan el cap li mana i torna a «atura» quan veu que X ha marxat. | Tal com diu, amb la cua de l'[AFEGIT] A3. | `PersonaBanderes.decideix` |
| I15 | L'operari mou l'agulla quan el cap li mana i diu «fet» quan la veu posada. El cap telegrafia «Agulles a punt per tren X» quan l'operari li ho diu. | Tal com diu, amb l'[AFEGIT] A2. | `Operari.decideix`, `CapEstacio.decideix` (pas 1) |
| I16 | A S, l'agulla que s'ha de posar és la del costat de T, apuntant a la via on és X. | El cap mira a quina via veu X en rebre l'ordre. | `CapEstacio.decideix` (pas 1) |
| I17 | Els mercaderies es retiren a cotxeres als 5 minuts d'arribar a l'estació final. | Igual que els viatgers. | `Mon.fase1` |

## 2. Valors de CONFIG utilitzats

Protocol (els actors els reben copiats i congelats en crear-se):

| Constant | Valor | Origen |
|---|---|---|
| `TEMPS_CONVENI_MIN` | 15 | I11 |
| `SINCRONITZACIO_CADA_MIN` | 60 | I10 |
| `PRIMERA_SINCRONITZACIO` | 06:30 | I10 |
| `REENVIAR_SI_NO_RESPOSTA_MIN` | `null` (ningú no reenvia) | I9 |

Món:

| Constant | Valor | Origen |
|---|---|---|
| `INICI` / `FI` | 06:30 / 12:30 | M14 |
| `TEMPS_TELEGRAMA_MIN` / `TEMPS_VERBAL_MIN` | 2 / 1 | M2 |
| `VELOCITAT_MISSATGER_KMH` | 5 (12 min/km) | M2, I11 |
| `MINUTS_APARICIO_ABANS` | 10 | M9 (amb l'[AFEGIT] A15 al protocol nostre) |
| `MINUTS_A_COTXERES` | 5 | M10 |
| `ATURADA_MINIMA_MIN` | 1 | Annex A |
| `POSICIO_INICIAL_AGULLES` | `'1'` | [AFEGIT-MÓN] W3 |
| `T102_APAREIX_AMB_RETARD` | 08:20 | M11 |
| `AVARIA_DES_DE` / `AVARIA_TRAM` / `AVARIA_DURADA_MIN` | 09:00 / D-E / 60 | M12 |
| `TELEGRAF_CAIGUT_ESTACIO` / `_DES_DE` / `_FINS` | C / 08:00 (inclòs) / 09:30 (exclòs) | M3 |
| `RELLOTGE_AVANCAT_ESTACIO` / `_MIN` | E / +10 | M13 |

## 3. Decisions afegides

### 3.1 Protocol nostre — [AFEGIT]

Les tres primeres i l'A15 canvien molt els resultats. Us les vaig preguntar abans de donar la feina per acabada i les vau confirmar. Al costat hi ha què passaria amb l'alternativa.

- **A1 [AFEGIT] La sol·licitud s'apunta a la pissarra.** Quan la central rep «Tren X és a estació S, via V, i demana anar a estació T.», apunta «S via V: ocupada per X», encara que abans hi digués una altra cosa (també si era «reservada per Y»). Sense això, el pas 6 («la via de S on era X queda lliure») no faria res a l'estació d'origen. *Alternativa (no apuntar-ho): als escenaris 1, 3 i 5 hi ha un segon xoc a l'estació (C, 09:34, T103+T104) i arriba 1 de 8 viatgers.* `Central.rebSolicitud`.
- **A2 [AFEGIT] L'operari fa totes les ordres que rep.** Mou l'agulla de cada ordre i diu «fet» de cadascuna quan la veu posada. Si l'agulla ja hi era, diu «fet» de seguida, sense moure-la. Per això a la llibreta té una llista `ordresEnCurs`, no una sola ordre. *Alternativa (només recorda l'última): escenaris 1, 3 i 5 → 2 de 8; escenari 4 → 0 de 8.* Passa a D a les 08:19 i a C a les 08:44. `Operari.decideix`.
- **A3 [AFEGIT] La persona de banderes fa les ordres en ordre.** Si li arriba «Dona sortida al tren Y» mentre la bandera diu «endavant tren X» i X encara és a l'estació, l'ordre espera a `ordresPendents` fins que X marxa. *Alternativa (l'última tapa l'anterior): escenaris 1, 3 i 5 → 1 de 8.* Passa a D a les 08:26 (T101 i T102) i a C a les 08:51 (M201 i T102). `PersonaBanderes.decideix`.
- **A4 [AFEGIT] Text de les ordres verbals dins l'estació.** El paper no en dona cap: «Posa l'agulla {oest/est} a la via {V} per al tren {X}.», «Fet: l'agulla {oest/est} és a la via {V} per al tren {X}.», «Dona sortida al tren {X}.» `FORMAT.posaAgulla`, `FORMAT.fet`, `FORMAT.donaSortida`.
- **A5 [AFEGIT] Aparició o arribada.** El cap considera que un tren que veu per primera vegada «apareix» si la seva estació és l'origen del tren (segons l'horari, o M201 B / M202 E), i aleshores no telegrafia «ha arribat». Si no, és una arribada i la telegrafia. Per això el cap coneix l'origen dels mercaderies a més del destí. `CapEstacio.decideix` (pas 2).
- **A6 [AFEGIT] El cap no distingeix els trens accidentats.** El paper no parla d'accidents. El cap telegrafia «ha arribat» d'un tren que ha xocat en entrar (és el que veu) i, si en veiés un d'accidentat per primer cop, en demanaria la sortida. Als 6 escenaris totes les sol·licituds s'envien abans de l'accident, però la central sí que assigna trams a trens ja accidentats (vegeu O2 i O6).
- **A7 [AFEGIT] «La via de S on era X queda lliure».** La central allibera les vies de S marcades «ocupada per X». Si X entra a T per una via que no és la reservada, la reservada es queda «reservada per X» (el paper només diu «ho apunta»). `Central.rebArribada`.
- **A8 [AFEGIT] Motiu d'espera a la cua.** Cada sol·licitud de la cua porta el camp `espera` (per què no s'ha pogut concedir). És una nota a la pissarra i no canvia cap decisió.
- **A9 [AFEGIT] Ordre dels telegrames del mateix minut.** Quan el cap veu arribar un tren que continua, envia primer «ha arribat» i després la sol·licitud. Com que arriben junts, la central primer allibera el tram i després posa la sol·licitud a la cua.
- **A10 [AFEGIT] Hora del paper del missatger.** El missatger apunta l'hora segons el rellotge de l'estació d'on surt, com si portés un rellotge de butxaca posat en sortir. `Mon.fase5`.
- **A11 [AFEGIT] Percepció del maquinista.** A més del que diu la secció 2, el maquinista sap quants minuts fa que és aturat (per aplicar la regla d'1 minut sense rellotge) i si el tren és accidentat.
- **A12 [AFEGIT] Agulla de sortida.** El cap de S mana posar l'agulla a la via on veu X en el moment de rebre «ha d'anar» (I16).
- **A13 [AFEGIT] Reenviaments (només si `REENVIAR_SI_NO_RESPOSTA_MIN` és un número).** Resposta esperada de cada missatge:
  - sol·licitud (cap de S) → «ha d'anar»;
  - «ha d'anar» (central) → «Agulles a punt» de S;
  - «arribarà» (central) → «Agulles a punt» de T;
  - «Agulles a punt» de S → «pot sortir»;
  - «Agulles a punt» de T → veure arribar el tren;
  - «pot sortir» (central) → «ha arribat» del tren a T.

  «Ha arribat», «no ha arribat» i l'hora no es reenvien mai, perquè el paper no els dona cap resposta. Duplicats que s'ignoren: una sol·licitud del mateix tren i tram que ja és a la cua, en preparació o feta; una confirmació que ja s'havia comptat; un «ha d'anar» o «arribarà» d'un tren que el cap ja té; un «pot sortir» repetit.
- **A14 [AFEGIT] Moment de la sol·licitud.** El primer minut que el cap veu el tren: a l'origen fa 0 minuts que és aturat, a les intermèdies 1.
- **A15 [AFEGIT] La via d'arribada queda ocupada des del «pot sortir».** Els trens continuen apareixent 10 minuts abans de sortir (M9), però el món no posa cap tren que aparegui a la via Z de T d'un tren X que ja té «Tren X pot sortir.», fins que X entra a T. Compta des que la central l'envia. Un «pot sortir» repetit (reenviament) d'un tren que ja ha arribat no torna a ocupar la via. És una regla del món: els actors i la pissarra no canvien. Treu els xocs a l'estació T102+T105 (A, 09:27), T101+T102 (E, 08:25) i M201+M202 (E, 10:43). Vegeu l'apartat Consideracions. `Mon.apuntaViaDonada`, `Mon.aplica`, `Mon.fase1`, `Mon.arriba`.

### 3.2 Món — [AFEGIT-MÓN]

Decisions de modelització que la secció 5 no concreta:

- **W1 Quan avança el tren que surt.** Un tren que surt al minut t ja avança 1/N a la fase de moviment del mateix minut, i arriba a la fase de moviment del minut t+N−1. Com que la bandera mostrada a l'hora H es veu a H+1, un tren que surt així arriba exactament a l'hora de l'horari. Es va triar perquè és la convenció que reprodueix la taula esperada del protocol d'exemple de l'enunciat (secció 6).
- **W2 Via doble.** El sentit decideix la via del tram (cap a l'est la 1, cap a l'oest la 2). No es pot circular per la via contrària.
- **W3 Agulles inicials.** A les 06:30 totes les agulles apunten a la via 1.
- **W4 Avaria (M12).** El tren s'atura exactament a la meitat del tram (km 30 a D-E), no hi avança durant 60 minuts i reprèn la marxa al minut b+60. Compta per a qualsevol dels dos sentits.
- **W5 Xocs al tram.** Dins de cada minut els trens es mouen en línia recta i els xocs es tracten per ordre temporal. Els trens xocats queden al punt de trobada. Si un tren topa amb restes de xocs anteriors, és un «abast» si algun dels trens aturats va en el seu sentit, i un «xoc frontal» si no. Es llisten tots els trens del punt.
- **W6 On queden els accidentats.** Un tren que descarrila en sortir queda a la seva via de l'estació. Un tren que descarrila en entrar (agulla en moviment) queda a l'extrem del tram i el bloqueja. En un xoc a l'estació, els dos trens queden a la via.
- **W7 Ordre del minut.** Les retirades a cotxeres i les aparicions es fan a la fase 1, abans que els actors mirin. «Minuts aturat» = minut actual − minut en què es va aturar (0 el minut que apareix).
- **W8 Accions invàlides.** El món rebutja «sortir» si el tren fa menys d'1 minut que és aturat (Annex A), i qualsevol acció que el rol no pot fer. Es registren com a «acció rebutjada». No n'hi ha cap als 12 casos.
- **W9 Agulla que ja hi és.** Ordenar una agulla a la posició on ja és no la mou (no entra «en moviment»).
- **W10 Missatgers.** Caminen des del minut en què surten i arriben al cap de ⌈km × 12⌉ minuts. Veuen els trens aturats (avariats o accidentats) de qualsevol via del tram.
- **W11 Final del dia.** Es simula fins al minut 12:30 inclòs. Un tren que arriba dins d'aquest minut compta com a arribat.
- **W12 Coses de l'Annex A sense implementar.** El paper que el cap dona al maquinista i el missatger que envia el maquinista des de mig tram no hi són, perquè el protocol no els fa servir.

## 4. Regles de l'Annex B i on són implementades

| Regla | Què diu | Funcions |
|---|---|---|
| **P1** Rols | Central, cap d'estació, maquinista, canvia agulles i persona de banderes. | Classes `Central`, `CapEstacio`, `Operari`, `PersonaBanderes`, `Maquinista`; `crearActors`. El món comprova què pot fer cada rol: `PERMISOS`, `Mon.aplica`. |
| **P2** Informació i formats | Pissarra, llibreta d'horaris, històric de telegrames. El cap ho té tot. Tres formats. | `Central` (constructor: `pissarra`, `llibretaHoraris`, `llibretaTelegrames`); `CapEstacio` (constructor: `llibreta`); `FORMAT.haDAnar`, `FORMAT.haArribat`, `FORMAT.noHaArribat`; `LLEGEIX`. A la pàgina: `dibuixaLlibretes`. |
| **P3** Procediment | Ordre a S i a T → agulles → confirmacions → «pot sortir» → bandera → arribada notificada. | `Central.revisaCua` (pas 2); `CapEstacio.decideix` pas 1 (ordres a l'operari i «Agulles a punt»); `Operari.decideix` (pas 3); `Central.rebAgullesAPunt` (pas 4); `CapEstacio.decideix` pas 3, `PersonaBanderes.decideix`, `Maquinista.decideix` (pas 5); `CapEstacio.decideix` pas 2 i `Central.rebArribada` (pas 6). |
| **P4a** Retard o avaria | La central no envia mai un tren per una via on el seu últim usuari no ha arribat. | `Central.revisaCua` (condició P5a), `Central.rebArribada`. «La centraleta té tota la informació» és justament la hipòtesi que el simulador posa a prova (vegeu F2, F3 i F6). |
| **P4b** Temps de conveni | Distingir avaria i retard amb un temps de conveni. | `CapEstacio.decideix` pas 4 (`TEMPS_CONVENI_MIN`, telegrama «no ha arribat» i missatger). `Central.decideix` l'apunta a les notes. |
| **P4c** Redundància de telègrafs | — | **No implementable al món donat** (I12). |
| **P4d** Sense telègraf no circula res | Sense mode degradat. | Absència de codi: sense telegrames no es completa cap autorització. Reenviaments només si es configuren (I9): `Central.reenvia`, `CapEstacio.decideix` pas 5. |
| **P4e** Hora periòdica | La central envia l'hora cada x. | `Central.decideix` (`SINCRONITZACIO_CADA_MIN`); `CapEstacio.decideix` pas 1 (`posar_rellotge`). |
| **P5a** Últim usuari | No s'envia cap tren per una via on l'últim usuari no ha arribat. | `Central.revisaCua` (`tramLliure`); `Central.rebArribada` (allibera). |
| **P5b** Confirmació d'agulles | No hi ha «pot sortir» sense les confirmacions de S i de T. | `Central.rebAgullesAPunt`. |
| **P5c** Cadena de comandament | Ningú no autoritza una sortida sense ordre del superior. | `CapEstacio.decideix` pas 3 (només amb «pot sortir»); `PersonaBanderes.decideix` (només amb ordre del cap); `Maquinista.decideix` (només amb la bandera). |
| **P6** Exemple A → C i excepció | Sol·licitud → vies → confirmacions → sortida → avís. Si no arriba: 15 min i una persona a peu. Si un altre tren vol anar a C i hi ha una altra via, procediment normal. | `CapEstacio.decideix` pas 2 (sol·licitud); `Central.rebSolicitud` i `Central.revisaCua` (assigna una altra via lliure); `CapEstacio.decideix` pas 4 (excepció). |

**No s'ha afegit cap regla de seguretat.** Ningú no comprova res que el paper o la secció 4 no diguin: la central no vigila les agulles compartides, el cap no protegeix les vies reservades, ningú no reacciona a «no ha arribat» ni al paper del missatger, i ningú no vigila els trens accidentats. Les decisions [AFEGIT] d'aquest document només omplen buits d'execució (com s'escriu una ordre, què fa una persona amb dues ordres, què s'apunta a la pissarra).

## 5. Forats

No se n'ha arreglat cap. Els forats previstos són els que es veien llegint el disseny abans de simular. Els observats són els que ha trobat el simulador (hores reals).

### 5.1 Forats previstos

- **F1 Agulles compartides amb les vies dobles.** A-est, B-oest, C-est i D-oest serveixen alhora un tren que surt per una via del tram i un altre que arriba per l'altra. La central autoritza els dos perquè fan servir vies diferents del tram, però l'agulla de l'estació és la mateixa. «Agulles a punt» és una foto d'un moment (P5b): ningú no impedeix que després es mogui per a l'altre tren. Pot acabar en un descarrilament o en un tren que entra a una via ocupada.
- **F2 Aparicions a vies reservades.** Un tren que apareix a l'origen ocupa la via de pas lliure de número més baix (M9), encara que la central l'hagi reservada per a un tren que arriba. El paper no protegeix les vies reservades, i la central només sobreescriu la pissarra quan rep la sol·licitud (A1). *Amb l'A15, un tren ja no apareix a la via d'arribada d'un tren que té «pot sortir». Queda oberta la finestra d'abans del «pot sortir» (F16).*
- **F3 La central no ho sap tot (P4a).** No s'assabenta de les retirades a cotxeres (I8). Les vies de les estacions terminals es queden «ocupades» per sempre, la capacitat baixa i hi ha trens que esperen vies que en realitat són lliures.
- **F4 Telegrames perduts sense recuperació (P4c, P4d, I9).** Un «ha arribat» perdut bloqueja una via del tram la resta del dia. Una ordre, una sol·licitud o una confirmació perduda deixa un tren aturat per sempre, encara que la línia es restableixi. Això contradiu el «fins que es fixés» de P4d.
- **F5 Tren avariat o accidentat.** No arriba mai i la seva via del tram queda bloquejada (P5a). És segur, però el protocol no té cap manera de recuperar-se: «no ha arribat» i el paper del missatger no canvien cap decisió, i tot el que va darrere s'atura.
- **F6 Trams assignats a trens accidentats.** La central no sap que hi ha hagut un accident. Si concedeix una sol·licitud d'un tren accidentat, li assigna una via d'un tram i una via d'estació que no s'alliberaran mai.
- **F7 Temporitzador de 15 minuts.** Compta des de l'H de l'horari (viatgers) o des de l'hora en què la central decideix (mercaderies), no des de la sortida real. Com que el mateix protocol endarrereix les sortides, hi ha falses alarmes.
- **F8 Rellotges.** La sincronització sense compensar deixa tots els rellotges 2 minuts endarrerits (I10). Com que el rellotge decideix la sortida (I5), hi ha un retard sistemàtic.
- **F9 Lentitud.** Entre una sol·licitud i la sortida hi ha uns 11 passos de 1–2 minuts (telegrama, ordre verbal, agulla, «fet», telegrama, «pot sortir», ordre verbal, bandera). Cada parada intermèdia afegeix uns 12–14 minuts de retard, i els retards s'encadenen.
- **F10 Cua sense prioritats (I4).** Una sol·licitud pot agafar una via única abans que un tren que ja hi va de camí cap a l'altre extrem.
- **F11 Una sola bandera per estació.** El paper no diu què passa si dues sortides coincideixen. Al simulador ho resol l'[AFEGIT] A3.
- **F12 «Agulles a punt per tren X.» no diu per a quin tram.** Només la línia del remitent el distingeix. Amb reenviaments, una còpia tardana es podria comptar per al tram següent (no ha passat: els telegrames no s'avancen els uns als altres).
- **F13 Reserva sense fer servir.** Si X entra a T per una via que no és la reservada, la reservada es queda «reservada per X» per sempre (A7).
- **F14 El maquinista avariat no fa res (I13).** Ningú no informa de l'avaria. Només ho detecta, tard, el temporitzador de 15 minuts.

### 5.2 Forats que es veuen amb l'A15

- **F15 Interbloqueig a les estacions.** La central concedeix els trams d'un en un i només mira si a l'estació següent hi ha una via lliure (I4). No mira si el tren hi podrà continuar. Les estacions intermèdies (B, C i D, de 2 vies de pas) s'omplen de trens que volen anar a l'estació del costat, i aquesta també és plena de trens que volen venir cap aquí. Cap no es pot moure i el paper no dona cap manera de sortir-ne. Ho empitjora F3: una via d'on un tren ha marxat a cotxeres continua «ocupada» a la pissarra.
- **F16 Finestra abans del «pot sortir».** L'A15 només considera ocupada la via d'arribada des del «pot sortir». La central ja l'ha reservada abans, a l'«ha d'anar»: entre els dos telegrames hi ha uns 7 minuts, o molt més si una confirmació es perd. Un tren que aparegui en aquest temps s'hi pot posar. També pot passar al revés: un tren apareix a una via lliure, i abans que la seva sol·licitud arribi a la central (A1), la central dona aquella via a un altre tren.

### 5.3 Forats observats

| # | Escenari | Hora | Què passa | Forat |
|---|---|---|---|---|
| O1 | 1, 3, 5 | 09:09–09:27 | A les 09:09 la central reserva la via 1 d'A per a T102, que ve de B, i a les 09:16 envia «Tren T102 pot sortir.». Des d'aleshores, la via 1 d'A es considera ocupada (A15). A les 09:20 T105 apareix a A a la via 2. A les 09:27 T102 entra a la via 1, sense xoc. | F2 |
| O2 | 2, 6 | 08:07–08:25 | A les 08:07 la central envia a D «Tren T101 pot sortir.» (via 1 d'E). A les 08:20 T102 (amb retard) apareix a E a la via 2. A les 08:25 T101 entra a la via 1, sense xoc. | F2 |
| O3 | 3 | 09:17–10:43 | M201 té «pot sortir» cap a la via 2 d'E a les 09:17, surt de D a les 09:21 i s'avaria a les 09:32 al km 30. P5a manté D-E tancat i no hi ha xoc al tram. A les 10:00 M202 apareix a E a la via 3, perquè la 2 és per a M201. M201 arriba a la via 2 a les 10:43, sense xoc. | F2, F5 |
| O4 | 2 | 09:29 → fi | A les 09:29 la central envia a A «Tren T105 pot sortir.» i, en el mateix minut, «Tren T104 arribarà des de B: … via 2». El cap d'A mana posar l'agulla est a la via 2 per a T104 i després mana la bandera per a T105. T105 surt a les 09:34 amb l'agulla a la via 2: **descarrilament**. La via 1 del tram A-B queda assignada a T105 tot el dia: T107 espera a A («A-B via 1: T105 encara no ha arribat») i T106 espera a B («cap via de pas lliure a A»). | F1, F6, F3 |
| O5 | 1, 3, 5 | 09:39 → fi | T103 se'n va a cotxeres des de C a les 09:39, però la central continua creient que la via 2 de C és ocupada. A l'escenari 1, al final: C té T105, que vol anar a D; D té T106 i M202, que volen anar a C; E té T108, que vol anar a D; B té T107, que vol anar a C. Totes esperen «cap via de pas lliure». A partir de les 11:11 no es mou cap tren. A l'escenari 3 passa el mateix (C: T107; D: M202 i T106; E: T108). | F3, F15 |
| O6 | 1 (i 3, 5) | 07:47–08:27 | La cua dona D-E a T102 (E→D, sol·licitud de les 07:45) abans que T101 arribi a D. T101 espera a D de les 07:58 a les 08:27 i arriba a E a les 08:41, 49 minuts tard. | F10, F9 |
| O7 | 1–6 | tot el dia | Falses alarmes. A l'escenari 1, a les 07:52 D telegrafia «Tren T101 no ha arribat a estació D.» i envia una persona a C: T101 arriba a les 07:58, però el temporitzador comptava des de les 07:25 de l'horari. Hi ha 9, 9, 12, 2, 9 i 4 «no ha arribat» (i missatgers) als escenaris 1 a 6. Cap no canvia res. | F7 |
| O8 | 4 | 08:10 → fi | Amb la línia de C caiguda es perden 5 telegrames: a les 08:10, «M201 ha arribat a C» i la sol·licitud de M201; a les 08:16, «T102 arribarà des de D» cap a C; a les 08:30, l'hora cap a C; a les 09:00, la sol·licitud de T104. B-C queda assignat a M201 tot el dia (T103 i T105 es queden a B). C no confirma mai T102: T102 es queda a D i la via 2 de C-D queda bloquejada (T106 es queda a D). T104 es queda a C. A partir de les 09:30 la línia torna a funcionar, però no es recupera res. Cap accident, 1 de 8 viatgers. | F4 |
| O9 | 5 | 06:32 | La sincronització de les 06:30 arriba a E a les 06:32 i el cap hi posa el rellotge a 06:30. Els +10 minuts passen a ser −2, com a la resta d'estacions. L'escenari 5 surt idèntic a l'1: aquí el protocol sí que neutralitza el rellotge avançat. | F8 |
| O10 | 6 | tot el dia | Es combinen O2 (sense xoc a E), O8 (línia de C caiguda) i l'avaria de T106 (09:41–10:41). Només arriba T101 (08:25, 33 minuts tard). Cap accident. | F4 |
| O11 | tots | tot el dia | Els rellotges van 2 minuts endarrerits després de cada sincronització. Els trens surten de l'origen 4 minuts tard (T101 surt d'A a les 07:04) i cada parada intermèdia afegeix uns 13 minuts. Els viatgers que arriben a l'escenari 1 ho fan amb 40–49 minuts de retard. | F8, F9 |

Prova feta amb `REENVIAR_SI_NO_RESPOSTA_MIN = 10` (no és el valor de lliurament). A l'escenari 4 hi ha un xoc a C a les 09:55 (T102+T104): la central reserva la via 1 de C per a T102 a les 08:16, però el «pot sortir» no surt fins a les 09:42, perquè C no podia confirmar; mentrestant, a les 09:00, T104 apareix a C a la via 1. L'escenari 6 té el mateix xoc i un altre a E a les 11:25 (M201+T108): T108 apareix a E a les 10:50 a la via 2, i a les 10:51 la central, que encara no ha rebut la sol·licitud de T108, dona aquella via a M201. Tots dos són el forat F16. Els viatgers arribats i els retards de tots els escenaris surten igual que sense reenviaments.

## 6. Avaluació (06:30–12:30, CONFIG per defecte)

Protocol nostre:

| Escenari | Accidents | Viatgers (de 8) | Retard mitjà | Mercaderies (de 2) |
|---|---|---|---|---|
| 1 Normal | cap | 4 | 44,5 min (4 trens) | 1 |
| 2 Retard | descarrilament, A via 1 (agulla est a la via 2), 09:34, T105 | 4 | 39 min (4) | 1 |
| 3 Avaria | cap | 5 | 51 min (5) | 1 |
| 4 Telègraf | cap | 1 | 49 min (1) | 0 |
| 5 Rellotge | cap | 4 | 44,5 min (4) | 1 |
| 6 Tot alhora | cap | 1 | 33 min (1) | 0 |

## 7. Com s'ha comprovat

**Cap actor accedeix al món.** Ho comproven quatre proves, que s'executen des de Node sobre el bloc `<script id="nucli">` de la pàgina, sense DOM:

1. **Revisió estàtica.** El codi del bloc `ACTORS_NOSTRE`, sense comentaris ni textos, no anomena cap dels 41 símbols del món: `Mon`, `DADES`, `CONFIG`, `EST`, `TRAM`, `trens`, `agulles`, `telegrames`, `escenari`, `window`, `globalThis`… Les úniques funcions externes que criden són ajudes pures: `fmt`, `hm`, `cmp`, `congela` i `filesHorariEstacio`.
2. **Aïllament.** El bloc dels actors es torna a carregar en un context de JavaScript on el món no existeix (només hi ha `fmt`, `hm`, `cmp`, `congela` i `copia`), i es repeteixen les 6 simulacions amb aquests actors. Si un actor toqués el món, petaria. Les 6 simulacions donen exactament el mateix resultat.
3. **Estructura, minut a minut** (2.166 minuts revisats):
   - cada actor només té els camps permesos (`id`, `rol`, `estacio`/`tren`, `coneixement` congelat i `llibreta`, o `pissarra` i les llibretes a la central);
   - la memòria és JSON pla i no conté cap objecte del món;
   - cap percepció comparteix cap objecte amb el món.
4. **No-interferència.** Dues simulacions d'escenaris diferents (1/3, 1/4, 1/2, 1/5 i 3/6) corren en paral·lel. Mentre un actor ha rebut exactament les mateixes percepcions a les dues, ha de fer exactament les mateixes accions (més de 17.000 decisions comparades). La primera diferència sempre apareix en una percepció: per exemple, a l'1/4 és la central a les 08:12, quan no li arriba l'«ha arribat» perdut de M201.

El camp `coneixement` és l'única cosa que els actors tenen a més de la llibreta. És una còpia congelada del mapa, l'horari, els destins i orígens dels mercaderies i els paràmetres del protocol, i no hi ha res de l'escenari: ni retards, ni avaries, ni línies caigudes. No canvia mai, i la pàgina el mostra a la pestanya Central.

**La pàgina funciona oberta des del disc.** S'ha obert `simulador.html` amb Chrome sense interfície, directament des del disc (`file://`), i s'han provat tots els botons: canvi d'escenari, +1, +10, reprodueix i pausa, fins al final, les pestanyes de les llibretes i avalua. No hi ha hagut cap error de JavaScript ni cap petició de xarxa. A 390 px d'amplada no hi ha desplaçament horitzontal. Tot el JavaScript i el CSS són dins del fitxer, sense `fetch`, mòduls ni CDN.

**Determinisme.** No hi ha cap aleatorietat. Les 6 simulacions donen el mateix resultat cada vegada (comprovat repetint-les a la prova 2).

