### 6. Arquitectura d'ordinadors: Principis fonamentals, elements principals d'un ordinador
Un ordinador es defineix com a un dispositiu que donades unes dades d’entrada, les processa i dóna com a resultat unes dades de sortida. Per a fer-ho, disposa d’uns elements de programari i maquinari. En el primer resideix un sistema operatiu, des d’on es gestionen els recursos demandats per les aplicacions, en el segon hi ubiquem els components físics on s’executa tota la operativa de la màquina.

La unitat bàsica d’informació en un entorn digital és el bit, representat pels valors 0 ó 1, és a dir l’existència o no d’informació. Donat que per a convertir-ho en informació rellevant és necessita un gran nombre d’unitats, per a referir-nos-hi, s’utilitzen agrupacions d’aquests, com és el Byte que representen 8 bits (2^3) i múltiples. Sobre aquests bits, que actuen com a variables, s’hi poden aplicar operacions aritmètiques que s’encarregarà de processar l’ordinador, mitjançant funcions de lògica binària. És a dir, les diferents instruccions, programes, es converteixen en un flux d’impulsos binaris que el maquinari executa i reverteix en un resultat.  

Per a que això succeeixi, es necessita una estructura bàsica, alimentació a part, que ve donada per tres elements: UCP, memòria principal i dispositius d’E/S, que es comuniquen entre sí mitjançant una estructura de busos. Entrant una mica més en detall, passem a definir els elements comuns que conformen una computadora.

* UCP, és la la Unitat Central de Processos. Aquesta s’encarrega de l’execució de les instruccions ubicades en memòria. El seu funcionament es divideix en l’execució de les operacions aritemètico-lògiques (ALU) i el control, sincronitzat amb el rellotge intern, sobre els dipositius implicats en la operativa (UC). 
* Rellotge, la seva freqüència defineix la velocitat amb que s’executen les instruccions
* Memòria principal, on resideixen els programes, instruccions a executar i/o els resultats derivats i d’accés ràpid. Pot ser de només lectura (ROM) o bé de lectura i escriptura (RAM).
* Memòria secundària, esdevenen aquells dispositius d’emmagatzamament d’alta capacitat d’informació no volàtil amb velocitats substacialment menors a la de les memòries primàries.
* Dispositius E/S, són aquells perifèric que permeten o bé la introducció de dades o bé la sortida de determinada informació. De fet la memòria secundària en prodria formar part, així com monitors o impressores.
* Busos, són els conductors físics d’intercomunicació dividits en tres tipus de canalitazacions:  Adreçament, Dades i Control.
* Placa base, es tracta del circuit imprès on reposa la BIOS, els components de l’ordinador i totes les connexions: xipset, sòculs, ranures d’expansió i ports. 
* Font d’alimentació, converteix l’electricitat alterna en contínua per alimentar els components.
* Sistema Operatiu, interfície entre usuari,  i maquinari  que posa a disposició del programari els recursos del sistema.
* Aplicacions, programes escrits en llenguatges d’alt nivell que són convertits a llenguatge màquina per a que puguin ser executats en l’entorn.

Pel que fa al tipus de connexions, a part de les esmentades pels busos interns,les podem agrupar segons la seva funcionalitat. Tot i no entrar en el detall, cal esmentar que cadascuna disposa d’unes característiques específiques. Així podem trobar-ne per a:

- Connectivitat de dispositius d’emmagatzematge ( IDE, SCSI, Fireware, SATA, SAS)
- Vídeo (VGA/DVI/HDMI/DisplayPort/S-Video)
- Audio (Jack, RCA)
- Xarxa (Ethernet, Wifi):
- Alimentació i connectivat (AT/ATX/MOLEX)
- Intefície gràfica i slots d’expansió d’altres dispositius (AGP/PCI, PCI-e, USB, Bluetooth)
- Ports de connexió estàndard sèrie i paral·lel 
- Específics per a teclat i ratolí (DIN i MiniDIN)

Es pot comprovar com aquests connectors s’utilitzen per a la connexió d’equips perifèrics, és a dir, dispositius que complementen els atributs propis dels ordinadors (monitors, escànners, impressores, tauletes…) 

El fet de fer manteniment dels ordinadors passa tant per a la realització i cura de tasques físiques com lògiques. Així cal proporcionar un entorn amb un flux de corrent estable i continuat, amb baixa humitat relativa, fresc i amb accés controlat. Tan mateix pel que fa al programari, cal anar-ho actualitzat amb pedaços testejats, posar les mesures adients per evitar la instal·lació de programari maliciós o fora de la supervisió de l’administrador i tenir el programari de seguretat cenyit a les característiques singulars de l’entorn. És important, a l’empresa, de que es disposi d’un mitjà de notificacions d’incidències on poder comunicar possibles anomalies. 
