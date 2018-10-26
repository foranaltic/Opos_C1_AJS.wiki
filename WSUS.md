### 8. Windows Server Update Services (WSUS): Definició i principis de funcionament. Implementació i gestió del servei corporatiu.

El WSUS (Windows Server Update Services) permet centralitzar les actualitzacions de productes Microsoft, sobre els equips que formen part d’una xarxa Windows. En un origen, es tractava d’un programari que s’havia de descarregar a part i s’anomenava SUS (Software Update Service) únicament destinat a actualitzar el sistema operatiu. Actualment, ja ve incorporat dins el catàleg de rols, disponible a partir del W2K8 formant-ne part. Pel que fa a la seva estructura, es basa en un servei repositori de paquets d’actualització que, mitjançant una base de dades (WID o MsSQL) alimentada amb els equips assignats, es pot gestionar gracies a una instància IIS.   

Entrant en el funcionament del producte, cal abans de tot fer-ne el desplegament en un o varis servidors. Les maquines pertanyents a la xarxa se’ls aniran assignat segons l’estipulat en les directives de grup del Domini, o directives locals en cas d’una xarxa de treball. Així doncs, com a mínim, es disposara d’un servidor que tindrà la possibilitat de descarregar-se les actualitzacions en local i gestionarà l’entorn. En cas de tractar-se d’una xarxa gran i/o desplegada per diferents “sites”, es possible repartir la càrrega de treball entre diferents servidors Aquests poden actuar com a rèplica del primer o de manera independent, depenent de les capacitats dels mateixos i les connectivitats de xarxa.

Pel que fa a la gestió, passem a indicar els punts a tenir més en compte de cada menú principal. Cal indicar que en la pantalla de presentació del servidor es mostra un resum dels aspectes més rellevants de la instal·lació:

* Actualitzacions, apareixen distribuïdes segons la seva natura i, entre d’altres, és possible aprovar o declinar la seva instal·lació de manera individual. És a dir, serveix per a definir singularitats fora de les regles automatitzades.

* Equips, espai on definir grups per  incorporar i distribuir els ordinadors assignats.

* Servidors que segueixen a la cadena, possibilita veure l’estat dels altres equips WSUS depenents, en cas d’haver-hi.

* Sincronitzacions, mostra l’estat de les darreres connexions amb el repositori d’actulitzacions. 

* Informes, es poden confeccionar documents automatizats específics de l’estat dels components indicats en els menús anteriors.

* Opcions, en aquest menú és possible definir tasques automatizades com pot ser aprovacions automàtiques, tipus de descàrregues a realitzar segons el producte o assignació d’equips a grups. També esdevé l’espai encarregat de definir des d’on descarregar les actualitzacions, desar-les i indicar, si és el cas, d’altres servidors replicats. Com a darrers punts destacables també cal assenyalar que disposa d’una eina automatitzada per a la neteja i d’un assistent de deplegament.

En definitiva, i a grans trets, es tracta d’una eina d’actualitzacions pròpies per administradors de xarxa, integrada en el directori actiu i que és assignada als usuaris mitjançant polítiques de grup. Això fa que es pugui centralitzar la gestió tot denegant la possibilitat de que els usuaris interfereixin en la fortificació dels equips.
