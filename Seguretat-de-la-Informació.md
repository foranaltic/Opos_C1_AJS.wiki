### 19. Seguretat de la informació: Sistemes de còpies de seguretat i recuperació davant desastres.

Definim la seguretat de la informació de manera genèrica com aquelles mesures destinades a preservar-ne els aspectes essencials: confidencialitat, integritat i disponibilitat. De forma paral·lela, un cop establerts aquests atributs, s’hauran d’aplicar tècniques d’autenticació que permetin fer un seguiment en l’accés i garanteixin el no repudi.

Les còpies de seguretat són les tasques encarregades de replicar aquesta informació en magatzems alternatius per, en cas de desastre, poder refer el contingut original en un punt determinat en el temps. La feina doncs, és poder disposar d' instantànies de la informació protegides, en espais i suports alternatius, que siguin accessibles i recuperables, segons un històric ponderat. Cal establir doncs un calendari de backups que utilitzant tècniques de còpies totals, incrementals i/o diferencials ens permeti refer des d’un arxiu determinat, a una estructura complerta com podria ser un servidor de fitxers o de BBDD. Si bé històricament s’ha fixat aquesta feina protegir les dades de manera prioritària, deixant en segon terme la recuperació de les màquines que gestionen l’entorn, la virtualització ha canviat aquest paradigma. Així, actualment ja es realitzen còpies tant de les dades com dels propis servidors, cosa que permetria, en cas de desastre total, poder refer un entorn de producció sencer. A més, existeixen mètodes paral·lels, que encara que descriptivament no es poden definir com a backups, permeten la recuperació d’informació donats uns determinats condicionants. Així actualment es disposa d’utitlitats pròpies dels sistemes operatius, com poden ser les instantànies, fins a sistemes integrats que poden desar i replicar externament gran quantitat dades en estadis temporals diferents, tal com fan equips tipus NetApp.  

Cal definir una política de “backup” a l’empresa que s’adapti a les possibilitats, necessitats i característiques de la mateixa. Tot i això, ha de complir un seguit de condicionants per a que sigui d'utilitat i poder-ne garantir el servei: 

* Identificació, cal localitzar les fonts d’informació crítiques per a tractar-les amb prioritat. 
* Punt de no retorn, cal establir i assegurar un estat mínim garantit on es pugui revertir la informació per a que es pugui reprendre l’activitat. 
* Històric, cal definir una política d’emmagatzematge que permeti remuntar-se fins al punt temporal màxim establert. 
* Espai, cal disposar d’un espai  i infraestructura física externa on gestionar, volcar i emmagatzemar els backups. 
* Calendarització, cal establir unes rutines automatizades de realització de les còpies.
* Comprovació, és imprescindible realitzar comprovacions periòdiques de restauració per a  verificar-ne el correcte estat de les mateixes, i si és el cas, fer esmenes
* Seguiment, s’ha de disposar d’un document on indicar totes aquelles incidències succeïdes durant les tasques de còpia i/o restauració.
* Registre, tanmateix cal un document on es reculli l’índex dels històrics desats.
* Alternança, cal disposar d’un entorn alternatiu on fer una restauració sencera de l’orginal en cas d’un desastre total de la infraestructura de treball.
