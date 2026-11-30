# Objectiu de l’activitat
 
L'objectiu d'aquesta pràctica ha estat instal·lar i configurar una màquina virtual amb Ubuntu Server 24.04 LTS.
  
Aquest servidor servirà com a base per realitzar futures pràctiques relacionades amb administració de sistemes, xarxes i serveis de servidor.
 
Durant la instal·lació he recuperat coneixements treballats anteriorment, com ara la creació de màquines virtuals i comandes de Linux.
 
# Creació de la màquina virtual
 
He utilitzat VirtualBox per crear la màquina virtual.
 
Característiques de la màquina:
 
- Memòria RAM: 4096 MB
- Processadors: 1 CPU
- Disc dur virtual: 10 GB (dinàmic)
- Xarxa: NAT (que ve per defecte)

![Imatge 2](/RA01/Tasca_Ubuntu_Server/img/5.png)
 
En aquesta captura es pot observar la configuració inicial de la màquina virtual, incloent la memòria RAM assignada, els processadors, el disc virtual i l'adaptador de xarxa.
 
# Instal·lació i configuració
 
Durant la instal·lació es vam seleccionar l'idioma Español, per entendre millor les opcions.
 
![Imatge 3](/RA01/Tasca_Ubuntu_Server/img/6.png)
 
Hem d’configurar la distribució de teclat Spanish, ja que coincideix amb el teclat físic utilitzat.
 
![Imatge 4](/RA01/Tasca_Ubuntu_Server/img/7.png)
 
Hem d’escollir l'opció Ubuntu Server estàndard, que inclou els paquets bàsics necessaris per al funcionament del servidor.
 
![Imatge 5](/RA01/Tasca_Ubuntu_Server/img/8.png)
 
La màquina virtual esta configurada en mode NAT a VirtualBox. Per aquest motiu, la configuració de xarxa es va obtenir automàticament mitjançant DHCP.
 
![Imatge 6](/RA01/Tasca_Ubuntu_Server/img/9.png)
 
Deixem el camp del proxy en blanc.
 
![Imatge 7](/RA01/Tasca_Ubuntu_Server/img/10.png)
 
He d’utilitzar el mirror predeterminat proporcionat per Ubuntu per descarregar els paquets necessaris durant la instal·lació.
 
![Imatge 8](/RA01/Tasca_Ubuntu_Server/img/11.png)
 
Hem de seleccionar el particionament automàtic proposat per l'instal·lador.
 
![Imatge 9](/RA01/Tasca_Ubuntu_Server/img/12.png)
 
Es va crear l'usuari administrador del sistema amb les dades personals corresponents.
 
![Imatge 10](/RA01/Tasca_Ubuntu_Server/img/13.png)
 
No activem ubuntu pro ja que no ho necessitem.
 
![Imatge 11](/RA01/Tasca_Ubuntu_Server/img/14.png)
 
Hem de marcar l'opció d'instal·lar OpenSSH Server.
 
![Imatge 12](/RA01/Tasca_Ubuntu_Server/img/15.png)
 
No hem de instal·lar serveis addicionals durant aquest pas de la instal·lació.
 
![Imatge 13](/RA01/Tasca_Ubuntu_Server/img/16.png)
 
Una vegada finalitzada la instal·lació, es va reiniciar el servidor per carregar correctament totes les configuracions.
 
![Imatge 14](/RA01/Tasca_Ubuntu_Server/img/17.png)
 
## Instalacio de NetPlan
 
El primer és afegir un segon adaptador de xarxa. Ho farem amb els següents paràmetres:
 
![Imatge 15](/RA01/Tasca_Ubuntu_Server/img/18.png)
 
Ara executarem les següents comandes i guardem els resultats ja que els necessitarem després:
 
```bash
ip -br link
ip -br a
ip route
resolvectl status
```
 
![Imatge 15](/RA01/Tasca_Ubuntu_Server/img/19.png)
 
## Funció de cada adaptador
 
L'adaptador NAT proporciona connexió a Internet i permet descarregar actualitzacions i paquets des dels repositoris d'Ubuntu.
 
L'adaptador de xarxa interna SMX-LAB permet la comunicació entre màquines virtuals sense necessitat d'accedir a Internet.
 
## Localització del fitxer Netplan
 
Abans de modificar la configuració es va comprovar quin fitxer existia realment dins del directori `/etc/netplan`.
 
Per fer-ho es van executar les ordres:
 
```bash
ls -lah /etc/netplan
sudo netplan get
```
 
![Imatge 16](/RA01/Tasca_Ubuntu_Server/img/20.png)
 
Ara hem d’entrar en el arxiu que tinguem, en el meu cas es `50-cloud-init.yaml`.
 
I haurem de posar a mà a partir de `enp0s8`.
 
![Imatge 17](/RA01/Tasca_Ubuntu_Server/img/21.png)
 
Ara per últim, per comprovar si funciona hem d’executar `sudo netplan try` i després `sudo netplan apply`.
 
I hauria de sortir com a la captura següent:
 
![Imatge 18](/RA01/Tasca_Ubuntu_Server/img/22.png)
 
## Exportar i importar l'OVA
 
Ara exportarem l’OVA de la màquina virtual. El primer serà tancar la màquina virtual i anem a *Exportar una aplicació virtual* o fem `Ctrl+E`.
 
![Imatge 19](/RA01/Tasca_Ubuntu_Server/img/23.png)
 
Ara seleccionem la MV que volem exportar a l'OVA.
 
![Imatge 20](/RA01/Tasca_Ubuntu_Server/img/24.png)
 
Ara hem d’esperar a que s’acabi d’exportar i la tornarem a importar fent doble clic esquerre sobre el fitxer de l'OVA.
 
![Imatge 21](/RA01/Tasca_Ubuntu_Server/img/25.png)
 
S’obrirà a una altra finestra de VirtualBox i simplement tal i com està li donem a *Finish*. En aquest moment ja s’està important, així que esperem. El nom serà el mateix però amb un 1 al final. Obrim la MV i ja estarà.
 
![Imatge 22](/RA01/Tasca_Ubuntu_Server/img/26.png)
 
He fet un `history` ja que així es pot comprovar que és la mateixa MV, és simplement una còpia que es pot executar a qualsevol ordinador.
 
# Comprovacions finals
 
**Comanda:** `whoami`
Serveix per: Mostrar l'usuari que té la sessió iniciada en aquell moment.
 
**Comanda:** `sudo whoami`
Serveix per: Verificar que l'usuari disposa de permisos d'administrador (sudo). El resultat ha de mostrar `root`.
 
**Comanda:** `hostname`
Serveix per: Mostrar el nom assignat al servidor.
 
**Comanda:** `hostname -f`
Serveix per: Mostrar el nom complet del servidor (FQDN).
 
**Comanda:** `ip -br a`
Serveix per: Mostrar de manera resumida les interfícies de xarxa, el seu estat i les adreces IP associades.
 
**Comanda:** `ip route`
Serveix per: Mostrar les rutes de xarxa configurades i comprovar l'existència de la passarel·la per defecte.
 
**Comanda:** `resolvectl status`
Serveix per: Comprovar la configuració DNS utilitzada pel servidor.
 
**Comanda:** `timedatectl`
Serveix per: Verificar la data, l'hora, la zona horària i l'estat de sincronització del rellotge del sistema.
 
**Comanda:** `sudo ss -ltnp`
Serveix per: Mostrar els serveis que estan escoltant connexions TCP i comprovar que serveis com OpenSSH es troben actius.
 
![Imatge 27](/RA01/Tasca_Ubuntu_Server/img/27.png)
 
# Incidències
 
**Problema observat:**
 
Durant la instal·lació d'Ubuntu Server es va activar incorrectament l'opció "Proceed with Unattended Installation", fet que va provocar que el procés d'instal·lació no seguís els passos explicats a la guia de la pràctica.
 
**Solució aplicada:**
 
Es va eliminar la màquina virtual creada i es va tornar a iniciar el procés d'instal·lació. Aquesta vegada es va deixar desmarcada l'opció "Proceed with Unattended Installation" per poder realitzar una instal·lació manual seguint tots els passos indicats.
 
**Verificació de la solució:**
 
Després de repetir la instal·lació, van aparèixer correctament totes les pantalles de configuració (idioma, teclat, xarxa, usuaris, OpenSSH, etc.) i es va poder completar la pràctica seguint la guia proporcionada.
 
# Conclusions
 
La part més fàcil de la pràctica va ser la creació de la màquina virtual i la configuració bàsica d'Ubuntu Server, ja que el procés està força guiat i les opcions són fàcils d'identificar.
 
La part que em va costar més va ser assegurar-me que totes les opcions seleccionades durant la instal·lació eren les correctes i entendre la funció de cadascun dels apartats de configuració.
 
Per realitzar aquesta activitat vaig haver de recuperar coneixements del curs anterior relacionats amb la virtualització, la instal·lació de sistemes operatius Linux, la configuració de xarxa i l'ús de comandes bàsiques d'administració.
 
Considero que hauria de repassar especialment les configuracions de xarxa i els serveis del sistema per entendre millor el seu funcionament.
 
L'única incidència que vaig tenir va ser activar incorrectament l'opció "Proceed with Unattended Installation", fet que em va obligar a repetir la instal·lació. Aquest error em va servir per entendre millor el procés i la importància de revisar les opcions abans de començar.
---

**S'ha utilitzat la IA s'ha extret tota la informacio del word i en el lloc de les fotos m'ha posat la ruta exacta de cada captura**