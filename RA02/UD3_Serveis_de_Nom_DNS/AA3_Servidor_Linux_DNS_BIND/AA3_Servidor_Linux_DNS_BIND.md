# AA3 · Servidor Linux DNS amb BIND9 — Guia de treball i memòria

> **MP 0227 · Serveis de xarxa · 2n SMX (grup A) · RA2**

Aquesta guia és la base de treball de la pràctica. Cada bloc comença amb la seva **taula de continguts**, porta les ordres amb les dades ja substituïdes i inclou les **captures** de cada pas (numerades de manera correlativa) i un resum final amb el resultat observat i la conclusió.

## Dades assignades

| Marcador | Valor | Estat |
|---|---|---|
| `XX` | `04` → domini `serveis04.test` | ✅ Confirmat |
| `C` | `2` (2n A) → xarxa `192.168.2.0/24` | ✅ Confirmat |
| `nsl` | Nom curt del servidor (`nsl.serveis04.test`) | ✅ Segons el document |
| `gw` / `client` / `server` | Noms dels registres de la zona directa | ✅ Segons el document |
| Gateway | `192.168.2.254` | ✅ Segons el document |
| Reenviador absolut | `8.8.8.8` | ✅ Segons el document |
| Zona secundària | `waytoit.test` | ✅ Segons el document |
| Reenviador condicional | `escolapia.cat` → `81.88.57.102` | ✅ Segons el document |
| Xarxa de les VM | Adaptador pont (mateix adaptador físic al servidor i al client) | ✅ Decidit |
| `X` | Darrer octet de la IP del servidor | ⏳ Pendent |
| `Y` | Darrer octet de la IP del client | ⏳ Pendent |
| `INTERFICIE_REAL` | Nom de la interfície a Ubuntu (`ip -br link`) | ⏳ Pendent |
| `IP_SECUNDARI_AUTORITZAT` / `IP_SECUNDARI` | IP del servidor secundari del company | ⏳ Pendent |
| `IP_DEL_SERVIDOR_PRIMARI` | IP del servidor mestre de `waytoit.test` | ⏳ Pendent |
| Tipus de client | Linux (Zorin OS) o Windows 11 | ⏳ Pendent |

> [!IMPORTANT]
> Les adreces amb `X`, `Y` i els marcadors en majúscules **no s'han de copiar literalment**: se substitueixen pels valors reals quan es coneguin.

## Índex general

| Bloc | Contingut | Captures |
|---|---|---|
| [1. Preparar Ubuntu Server](#bloc-1) | Nom, interfícies i IP estàtica | 1–7 |

| [2. Instal·lar i protegir BIND9](#bloc-2) | Servei, recursió restringida, reenviador absolut i DNS propi | 8–16 |

| [3. Zones directa i inversa](#bloc-3) | Declaració, registres i validació | 17–30 |

| [4. Zona secundària i transferències](#bloc-4) | `waytoit.test` i transferència de la zona pròpia | 31–41 |

| [5. Reenviador condicional](#bloc-5) | Consultes de `escolapia.cat` | 42–45 |

| [6. Client i proves](#bloc-6) | Configuració DNS i resolució des del client | 46–55 |

| [7. Validació i diagnosi d'errors](#bloc-7) | Eines, símptomes i incidències | 56–59 |

| [8. Memòria, evidències i lliurament](#bloc-8) | Llista de comprovació del lliurament | — |

| [9. Rúbrica d'avaluació](#bloc-9) | Criteris i puntuació | — |

| [Fonts i declaració d'ús d'IA](#fonts) | Fonts consultades i ús d'IA | — |

---

<a id="bloc-1"></a>

## Bloc 1. Preparar Ubuntu Server

### 1.1 Nom i interfícies

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts
```

Línia a afegir a `/etc/hosts` (conserva `localhost`):

```text
127.0.1.1 nsl.serveis4.test nsl
```

**Captura 1.** Fitxer `/etc/hosts` amb la línia del servidor.

![Fitxer /etc/hosts amb la línia 127.0.1.1 nsl.serveis04.test nsl](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/1.png)

```bash
hostname
hostname -f
```

`hostname -f` ha de mostrar `nsl.serveis04.test`.

**Captura 2.** Sortida de `hostname` i `hostname -f`.

![Sortida de hostname i hostname -f mostrant nsl i nsl.serveis04.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/2.png)

```bash
ip -br address
ip -br link
```

**Captura 3.** Interfícies de xarxa del servidor abans de configurar la IP estàtica.

![Sortida de ip -br address i ip -br link amb les interfícies del servidor](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/3.png)

```bash
ip route
```

**Captura 4.** Ruta per defecte abans del canvi.

![Sortida de ip route abans de configurar la IP estàtica](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/4.png)

### 1.2 IP estàtica

Edita el fitxer existent a `/etc/netplan/`:

```yaml
network:
  version: 2
  ethernets:
    INTERFICIE_REAL:
      dhcp4: false
      addresses:
        - 192.168.2.X/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 8.8.8.8
```

**Captura 5.** Fitxer Netplan amb la IP estàtica, el gateway i el DNS.

![Fitxer Netplan amb la IP estàtica 192.168.2.X/24, el gateway 192.168.2.254 i el DNS 8.8.8.8](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/5.png)

```bash
sudo netplan generate
sudo netplan try
```

**Captura 6.** Validació i aplicació de la configuració amb `netplan generate` i `netplan try`.

![Sortida de netplan generate i netplan try confirmant la configuració](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/6.png)

Comprova l'adreça, la ruta i la connectivitat:

```bash
ip -br address
ip route
ping -c 4 192.168.2.254
ping -c 4 8.8.8.8
```

**Captura 7.** IP, ruta per defecte i connectivitat amb el gateway i amb Internet.

![Sortida de ip address, ip route i ping al gateway i a 8.8.8.8 després de la IP estàtica](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/7.png)

### 1.3 Resum del bloc 1

| Element | Contingut |
|---|---|
| Resultat observat | ⏳ |
| Conclusió | ⏳ |

---

<a id="bloc-2"></a>

## Bloc 2. Instal·lar i protegir BIND9

### 2.1 Instal·lació

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

| Fitxer | Contingut |
|---|---|
| `/etc/bind/named.conf` | Configuració principal |
| `/etc/bind/named.conf.options` | Opcions, ACL, recursió i reenviadors |
| `/etc/bind/named.conf.local` | Declaració de zones |
| `/etc/bind/zones/` | Fitxers de zona primària |

**Captura 8.** Instal·lació dels paquets `bind9`, `bind9-utils` i `dnsutils`.

![Sortida de apt install bind9 bind9-utils dnsutils](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/8.png)

```bash
sudo systemctl status bind9
```

**Captura 9.** Estat del servei `bind9` just després d'instal·lar-lo.

![Estat del servei bind9 actiu després de la instal·lació](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/9.png)

### 2.2 Recursió i reenviador absolut


**Què s'aconsegueix:** que BIND només respongui a la teva xarxa (`192.168.2.0/24`) i que, quan no conegui un nom, el demani a Google (`8.8.8.8`).
 
**Pas 1.** Fare una copia de seguritat per si faig un error
 
```bash
sudo cp /etc/bind/named.conf.options /etc/bind/named.conf.options.bak
```
 
**Pas 2.** Obrim el fitxer amb l'editor:
 
```bash
sudo nano /etc/bind/named.conf.options
```
 
**Pas 3.** Esborra tot el contingut. A `nano`, prem `Ctrl+K` repetidament (cada pulsació esborra una línia) fins que el fitxer quedi buit.
 
**Pas 4.** Enganxa el bloc següent. Només has de canviar `192.168.2.X` de la línia `listen-on` per la IP real del servidor (la que has posat al Netplan). Si hi deixes la `X` literal, BIND no arrencarà.
 
**Pas 5.** Desa i surt: `Ctrl+O`, `Enter`, `Ctrl+X`.
 
Contingut del fitxer `/etc/bind/named.conf.options`:
 
```conf
acl "xarxa_local" {
    127.0.0.1;
    192.168.2.0/24;
};
 
options {
    directory "/var/cache/bind";
 
    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.X; };
 
    forwarders {
        8.8.8.8;
    };
    forward only;
};
```

**Captura 10.** Fitxer `named.conf.options` amb l'ACL, la recursió restringida i el reenviador.
 
![Fitxer named.conf.options amb l'ACL xarxa_local, la recursió restringida i el reenviador 8.8.8.8](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/10.png)
 
**Pas 6.** Valida la sintaxi. Si no mostra res, és correcte; si mostra un error, indica la línia afectada (sol ser un `;` o una `}` que falta):
 
```bash
sudo named-checkconf
```
 
**Captura 11.** Validació de la sintaxi amb `named-checkconf` sense errors.
 
![Sortida de named-checkconf sense errors](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/11.png)
 
**Pas 7.** Reinicia el servei i comprova'n l'estat. Ha de sortir `active (running)` en verd; surt de la pantalla amb `q`:
 
```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```
 
**Captura 12.** Reinici i estat del servei `bind9` amb la nova configuració.
 
![Reinici de bind9 i estat del servei actiu amb la configuració nova](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/12.png)
 
**Pas 8.** Prova que resol un domini extern a través del BIND local:
 
```bash
dig @127.0.0.1 google.com A
```
 
Resposta esperada: `status: NOERROR` i una adreça a la secció `ANSWER`. Si falla, comprova que el servidor té Internet (`ping -c 4 8.8.8.8`) i que `systemctl status bind9` no mostra errors. No passis al Bloc 3 fins que això funcioni.
 
**Captura 13.** Consulta `dig @127.0.0.1 google.com A` resolta pel BIND local.
 
![Sortida de dig @127.0.0.1 google.com A amb status NOERROR i resposta a la secció ANSWER](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/13.png)
 
### 2.3 DNS del servidor a la seva pròpia IP
 
Quan BIND ja funciona, canvia el DNS del servidor a la seva pròpia IP al Netplan:
 
```yaml
      nameservers:
        addresses:
          - 192.168.2.X
```
 
```bash
sudo netplan try
```
 
**Captura 14.** Fitxer Netplan amb el DNS apuntant a la IP del propi servidor.
 
![Fitxer Netplan amb el DNS 192.168.2.X apuntant al propi servidor](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/14.png)
 
```bash
resolvectl status
```
 
**Captura 15.** Estat de `resolvectl` amb el servidor DNS configurat.
 
![Sortida de resolvectl status mostrant 192.168.2.X com a servidor DNS](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/15.png)
 
```bash
dig google.com A
```
 
**Captura 16.** Resolució d'un domini extern sense indicar `@`, usant el DNS configurat al sistema.
 
![Sortida de dig google.com A resolta pel servidor DNS propi sense especificar @](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/16.png)
 
---
 
<a id="bloc-3"></a>
 
## Bloc 3. Zones directa i inversa

### 3.1 Declarar les zones
 
```bash
sudo mkdir -p /etc/bind/zones
sudo nano /etc/bind/named.conf.local
```
 
`/etc/bind/named.conf.local`:
 
```conf
zone "serveis04.test" {
    type primary;
    file "/etc/bind/zones/db.serveis04.test";
    allow-transfer { IP_SECUNDARI_AUTORITZAT; };
    notify yes;
};
 
zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { IP_SECUNDARI_AUTORITZAT; };
    notify yes;
};
```
 
**Captura 17.** Declaració de les zones primàries directa i inversa a `named.conf.local`.
 
![Fitxer named.conf.local amb les zones primàries serveis04.test i 2.168.192.in-addr.arpa](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/17.png)
 
```bash
ls -l /etc/bind/zones/
```
 
**Captura 18.** Directori `/etc/bind/zones/` creat amb els dos fitxers de zona.
 
![Llistat del directori /etc/bind/zones amb els fitxers db.serveis04.test i db.192.168.2](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/18.png)
 
### 3.2 Zona directa
 
**Què s'aconsegueix:** un fitxer que diu a quina IP correspon cada nom de la zona `serveis04.test`.
 
**Pas 1.** Crea i obre el fitxer (encara no existeix; `nano` el crea en desar):
 
```bash
sudo nano /etc/bind/zones/db.serveis04.test
```
 
**Pas 2.** Enganxa-hi el contingut següent, substituint `X` per l'últim octet de la IP del servidor i `Y` per l'últim octet de la IP del client. En aquest fitxer s'escriu la IP completa (`192.168.2.X`).
 
**Pas 3.** Desa i surt: `Ctrl+O`, `Enter`, `Ctrl+X`.
 
Contingut del fitxer `/etc/bind/zones/db.serveis04.test`:
 
```dns
$TTL 604800
@   IN  SOA nsl.serveis04.test. admin.serveis04.test. (
        2026113001 ; serial: incrementa'l a cada canvi
        3600       ; refresh
        900        ; retry
        2419200    ; expire
        86400 )    ; negative cache TTL
 
@       IN  NS      nsl.serveis04.test.
nsl     IN  A       192.168.2.X
gw      IN  A       192.168.2.254
client  IN  A       192.168.2.Y
server  IN  CNAME   nsl.serveis04.test.
```
 

**Captura 19.** Contingut del fitxer de zona directa.
 
![Fitxer de zona directa db.serveis04.test amb els registres SOA, NS, A i CNAME](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/19.png)
 
### 3.3 Zona inversa
 
`/etc/bind/zones/db.192.168.2`:
 
```dns
$TTL 604800
@   IN  SOA nsl.serveis04.test. admin.serveis04.test. (
        2026113001
        3600
        900
        2419200
        86400 )
 
@       IN  NS      nsl.serveis04.test.
X       IN  PTR     nsl.serveis04.test.
254     IN  PTR     gw.serveis04.test.
Y       IN  PTR     client.serveis04.test.
```
 
Al camp `PTR`, `X` i `Y` són només el darrer octet, sense la IP completa.
 
Comprovació opcional: `ls -l /etc/bind/zones/` ha de mostrar ara els dos fitxers (`db.serveis04.test` i `db.192.168.2`).
 
**Captura 20.** Contingut del fitxer de zona inversa.
 
![Fitxer de zona inversa db.192.168.2 amb els registres SOA, NS i PTR](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/20.png)
 
### 3.4 Validar i provar
 
```bash
sudo named-checkconf
```
 
**Captura 21.** `named-checkconf` sense errors després de declarar les zones.
 
![Sortida de named-checkconf sense errors amb les zones declarades](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/21.png)
 
```bash
sudo named-checkzone serveis04.test /etc/bind/zones/db.serveis04.test
```
 
**Captura 22.** Validació de la zona directa amb `named-checkzone`.
 
![Sortida de named-checkzone de la zona serveis04.test amb OK](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/22.png)
 
```bash
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/zones/db.192.168.2
```
 
**Captura 23.** Validació de la zona inversa amb `named-checkzone`.
 
![Sortida de named-checkzone de la zona 2.168.192.in-addr.arpa amb OK](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/23.png)
 
```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```
 
**Captura 24.** Reinici i estat de `bind9` amb les zones carregades.
 
![Reinici de bind9 i estat del servei actiu amb les zones carregades](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/24.png)
 
```bash
dig @192.168.2.X nsl.serveis04.test A
```
 
**Captura 25.** Consulta del registre `A` del servidor.
 
![Sortida de dig nsl.serveis04.test A amb l'adreça 192.168.2.X](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/25.png)
 
```bash
dig @192.168.2.X server.serveis04.test A
```
 
**Captura 26.** Consulta de l'àlies `server` (`CNAME` cap a `nsl`).
 
![Sortida de dig server.serveis04.test A amb el CNAME cap a nsl.serveis04.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/26.png)
 
```bash
dig @192.168.2.X gw.serveis04.test A
```
 
**Captura 27.** Consulta del registre del gateway.
 
![Sortida de dig gw.serveis04.test A amb l'adreça 192.168.2.254](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/27.png)
 
```bash
dig @192.168.2.X client.serveis04.test A
```
 
**Captura 28.** Consulta del registre del client.
 
![Sortida de dig client.serveis04.test A amb l'adreça 192.168.2.Y](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/28.png)
 
```bash
dig @192.168.2.X -x 192.168.2.X
```
 
**Captura 29.** Consulta inversa de la IP del servidor.
 
![Sortida de dig -x de la IP del servidor amb el PTR nsl.serveis04.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/29.png)
 
```bash
dig @192.168.2.X -x 192.168.2.Y
```
 
**Captura 30.** Consulta inversa de la IP del client.
 
![Sortida de dig -x de la IP del client amb el PTR client.serveis04.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/30.png)
 
---
 
<a id="bloc-4"></a>
 
## Bloc 4. Zona secundària i transferències
 
| Apartat | Què es fa | Captures | Estat |
|---|---|---|---|
| [4.1 Secundari de `waytoit.test`](#41-secundari-de-waytoittest) | Descarregar la zona del primari | 31–36 | ⏳ |
| [4.2 Autoritzar el secundari del company](#42-autoritzar-el-secundari-del-company) | Transferència de `serveis04.test` | 37–41 | ⏳ |
| [4.3 Resum del bloc](#43-resum-del-bloc-4) | Resultat i conclusió | — | ⏳ |
 
### 4.1 Secundari de `waytoit.test`
 
`/etc/bind/named.conf.local`:
 
```conf
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { IP_DEL_SERVIDOR_PRIMARI; };
};
```
 
**Captura 31.** Declaració de la zona secundària `waytoit.test` a `named.conf.local`.
 
![Fitxer named.conf.local amb la zona secundària waytoit.test i la IP del servidor primari](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/31.png)
 
```bash
sudo named-checkconf
sudo systemctl restart bind9
```
 
**Captura 32.** Validació i reinici de BIND amb la zona secundària declarada.
 
![Sortida de named-checkconf i reinici de bind9 amb la zona secundària declarada](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/32.png)
 
```bash
sudo rndc refresh waytoit.test
```
 
**Captura 33.** Petició d'actualització de la zona amb `rndc refresh`.
 
![Sortida de rndc refresh waytoit.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/33.png)
 
```bash
sudo journalctl -u bind9 -n 50 --no-pager
```
 
**Captura 34.** Registres de BIND amb la transferència de `waytoit.test`.
 
![Registres de journalctl de bind9 amb la transferència de la zona waytoit.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/34.png)
 
```bash
ls -l /var/cache/bind/
```
 
**Captura 35.** Fitxer de la zona secundària descarregat a `/var/cache/bind`.
 
![Llistat de /var/cache/bind amb el fitxer db.waytoit.test descarregat](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/35.png)
 
```bash
dig @127.0.0.1 waytoit.test SOA
```
 
**Captura 36.** Consulta del `SOA` de `waytoit.test` al servidor local.
 
![Sortida de dig @127.0.0.1 waytoit.test SOA amb la resposta de la zona secundària](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/36.png)
 
### 4.2 Autoritzar el secundari del company
 
A les zones primàries, `allow-transfer` només ha de contenir la IP del secundari del company (mai `any`).
 
**Captura 37.** Directives `allow-transfer` i `notify yes;` a les zones primàries.
 
![Fitxer named.conf.local amb allow-transfer limitat a la IP del secundari i notify yes a les zones primàries](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/37.png)
 
Proves des del servidor secundari del company (o contra la seva IP):
 
```bash
dig @IP_SECUNDARI serveis04.test SOA
```
 
**Captura 38.** `SOA` de la teva zona consultat al secundari.
 
![Sortida de dig serveis04.test SOA consultat al servidor secundari del company](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/38.png)
 
```bash
dig @IP_SECUNDARI serveis04.test NS
```
 
**Captura 39.** `NS` de la teva zona consultat al secundari.
 
![Sortida de dig serveis04.test NS consultat al servidor secundari del company](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/39.png)
 
```bash
dig @IP_SECUNDARI 2.168.192.in-addr.arpa SOA
```
 
**Captura 40.** `SOA` de la zona inversa consultat al secundari.
 
![Sortida de dig 2.168.192.in-addr.arpa SOA consultat al servidor secundari del company](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/40.png)
 
```bash
dig @192.168.2.X serveis04.test SOA
```
 
**Captura 41.** `SOA` al primari per comparar-ne el serial amb el del secundari (captures 38 i 41).
 
![Sortida de dig serveis04.test SOA al servidor primari per comparar el serial amb el secundari](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/41.png)
 
### 4.3 Resum del bloc 4
 
| Zona | Primari | Secundari | Serial primari | Serial secundari |
|---|---|---|---|---|
| `waytoit.test` | `IP_DEL_SERVIDOR_PRIMARI` | Servidor propi (`192.168.2.X`) | ⏳ | ⏳ |
| `serveis04.test` | Servidor propi (`192.168.2.X`) | `IP_SECUNDARI_AUTORITZAT` | ⏳ | ⏳ |
 
| Element | Contingut |
|---|---|
| Resultat observat | ⏳ |
| Conclusió | ⏳ |
 
---
 
<a id="bloc-5"></a>
 
## Bloc 5. Reenviador condicional
 
| Apartat | Què es fa | Captures | Estat |
|---|---|---|---|
| [5.1 Declarar la zona de reenviament](#51-declarar-la-zona-de-reenviament) | `type forward` | 42–43 | ⏳ |
| [5.2 Comprovar-ho](#52-comprovar-ho) | `dig` i `nslookup` | 44–45 | ⏳ |
| [5.3 Resum del bloc](#53-resum-del-bloc-5) | Resultat i conclusió | — | ⏳ |
 
### 5.1 Declarar la zona de reenviament
 
`/etc/bind/named.conf.local`:
 
```conf
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```
 
**Captura 42.** Declaració de la zona de reenviament a `named.conf.local`.
 
![Fitxer named.conf.local amb la zona de reenviament escolapia.cat cap a 81.88.57.102](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/42.png)
 
```bash
sudo named-checkconf
sudo systemctl restart bind9
```
 
**Captura 43.** Validació i reinici de BIND amb el reenviador condicional.
 
![Sortida de named-checkconf i reinici de bind9 amb el reenviador condicional](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/43.png)
 
### 5.2 Comprovar-ho
 
```bash
dig @192.168.2.X escolapia.cat NS
```
 
**Captura 44.** Consulta `dig` de `escolapia.cat`.
 
![Sortida de dig escolapia.cat NS consultat al servidor DNS propi](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/44.png)
 
```text
nslookup
> server 192.168.2.X
> set type=NS
> escolapia.cat
> exit
```
 
**Captura 45.** Consulta equivalent amb `nslookup`.
 
![Sessió de nslookup amb server 192.168.2.X consultant els NS de escolapia.cat](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/45.png)
 
### 5.3 Resum del bloc 5
 
| Element | Contingut |
|---|---|
| Resultat observat | ⏳ |
| Conclusió | ⏳ |
 
---
 
<a id="bloc-6"></a>
 
## Bloc 6. Client i proves
 
| Apartat | Què es fa | Captures | Estat |
|---|---|---|---|
| [6.1 Configuració del client](#61-configuracio-del-client) | IP, gateway i DNS | 46–50 | ⏳ |
| [6.2 Proves de resolució](#62-proves-de-resolucio) | Cinc comprovacions | 51–55 | ⏳ |
| [6.3 Resum del bloc](#63-resum-del-bloc-6) | Resultat i conclusió | — | ⏳ |
 
### 6.1 Configuració del client
 
| Paràmetre | Valor |
|---|---|
| IP | `192.168.2.Y` |
| Màscara | `/24` |
| Gateway | `192.168.2.254` |
| DNS | `192.168.2.X` |
 
**Captura 46.** Configuració de xarxa del client (pantalla de configuració o fitxer).
 
![Configuració de xarxa del client amb la IP 192.168.2.Y, el gateway 192.168.2.254 i el DNS 192.168.2.X](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/46.png)
 
```bash
ip address
```
 
_(Windows: `ipconfig /all`)_
 
**Captura 47.** Adreça IP del client.
 
![Sortida de ip address al client amb la IP 192.168.2.Y](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/47.png)
 
```bash
ip route
```
 
**Captura 48.** Ruta per defecte del client.
 
![Sortida de ip route al client amb la ruta per defecte per 192.168.2.254](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/48.png)
 
```bash
resolvectl status
```
 
**Captura 49.** DNS que utilitza el client.
 
![Sortida de resolvectl status al client amb 192.168.2.X com a servidor DNS](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/49.png)
 
```bash
ping -c 4 192.168.2.X
```
 
**Captura 50.** Connectivitat IP del client cap al servidor DNS.
 
![Sortida de ping del client cap a la IP del servidor DNS](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/50.png)
 
### 6.2 Proves de resolució
 
1. Zona pròpia.
2. Resolució inversa de la IP del servidor.
3. Domini extern mitjançant el reenviador absolut.
4. `escolapia.cat` mitjançant el reenviador condicional.
5. Equivalent amb `nslookup` (obligatori si el client és Windows).
 
```bash
dig @192.168.2.X nsl.serveis04.test A
```
 
**Captura 51.** Resolució d'un nom de la zona pròpia des del client.
 
![Sortida de dig nsl.serveis04.test A des del client](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/51.png)
 
```bash
dig @192.168.2.X -x 192.168.2.X
```
 
**Captura 52.** Resolució inversa de la IP del servidor des del client.
 
![Sortida de dig -x de la IP del servidor des del client](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/52.png)
 
```bash
dig @192.168.2.X google.com A
```
 
**Captura 53.** Resolució d'un domini extern des del client (reenviador absolut).
 
![Sortida de dig google.com A des del client resolt pel servidor DNS del laboratori](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/53.png)
 
```bash
dig @192.168.2.X escolapia.cat NS
```
 
**Captura 54.** Resolució de `escolapia.cat` des del client (reenviador condicional).
 
![Sortida de dig escolapia.cat NS des del client resolt pel servidor DNS del laboratori](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/54.png)
 
```text
nslookup
> server 192.168.2.X
> nsl.serveis04.test
> exit
```
 
**Captura 55.** Consulta amb `nslookup` des del client.
 
![Sessió de nslookup al client amb server 192.168.2.X consultant nsl.serveis04.test](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/55.png)
 
> [!NOTE]
> Un error de `ping` no és necessàriament un error DNS: ICMP pot estar filtrat encara que la resolució funcioni.
 
### 6.3 Resum del bloc 6
 
| Element | Contingut |
|---|---|
| Resultat observat | ⏳ |
| Conclusió | ⏳ |
 
---
 
<a id="bloc-7"></a>
 
## Bloc 7. Validació i diagnosi d'errors
 
| Apartat | Què es fa | Captures | Estat |
|---|---|---|---|
| [7.1 Ordres de diagnosi](#71-ordres-de-diagnosi) | Estat i registres final | 56–57 | ⏳ |
| [7.2 Símptomes i causes](#72-simptomes-i-causes) | Taula de consulta | — | — |
| [7.3 Incidències trobades](#73-incidencies-trobades) | Registre propi | 58–59 | ⏳ |
 
### 7.1 Ordres de diagnosi
 
```bash
sudo journalctl -u bind9 -n 50 --no-pager
```
 
**Captura 56.** Registres finals de BIND, sense errors.
 
![Registres finals de journalctl de bind9 sense errors](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/56.png)
 
```bash
sudo systemctl status bind9
```
 
**Captura 57.** Estat final del servei amb totes les zones carregades.
 
![Estat final del servei bind9 actiu amb totes les zones carregades](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/57.png)
 
### 7.2 Símptomes i causes
 
| Símptoma | Què cal revisar |
|---|---|
| `SERVFAIL` en consulta externa | Connectivitat, IP del reenviador, `forward only;`, registres del servei |
| `NXDOMAIN` per a un nom propi | Nom consultat, fitxer de zona, declaració i registre |
| `REFUSED` | ACL, `allow-query`, `allow-recursion` i servidor consultat |
| Zona inversa sense resposta | Declaració `in-addr.arpa`, octets invertits i `PTR` |
| Error a `named-checkzone` | Nom de zona, punt final dels FQDN, parèntesis del `SOA`, serial |
| Zona secundària no es descarrega | IP del primari, `allow-transfer`, port DNS, registres als dos servidors |
| El secundari té dades antigues | Serial no incrementat o actualització pendent |
| El client no resol noms propis | DNS del client, connectivitat i ACL |
 
### 7.3 Incidències trobades
 
Documenta cada error real que et surti: captura de l'error, causa i captura de la solució. Si en tens més d'una, continua la numeració (`60.png`, `61.png`, …).
 
| Incidència | Causa | Solució |
|---|---|---|
| ⏳ | ⏳ | ⏳ |
 
**Captura 58.** Incidència 1: error observat.
 
![Error observat a la incidència 1](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/58.png)
 
**Captura 59.** Incidència 1: comprovació un cop resolta.
 
![Comprovació de la incidència 1 un cop resolta](/RA02/UD3_Serveis_de_Nom_DNS/AA3_Servidor_Linux_DNS_BIND/media/59.png)
 
---
 
<a id="bloc-8"></a>
 
## Bloc 8. Memòria, evidències i lliurament
 
| Apartat | Què es fa | Estat |
|---|---|---|
| [8.1 Llista de comprovació](#81-llista-de-comprovacio) | Evidències necessàries | ⏳ |
| [8.2 Dades del lliurament](#82-dades-del-lliurament) | Format i plataforma | ⏳ |
 
### 8.1 Llista de comprovació
 
- [ ] `hostname`, `hostname -f` i configuració de xarxa del servidor (captures 1–7).
- [ ] BIND instal·lat, `named.conf.options` i reenviador absolut (captures 8–13).
- [ ] DNS del servidor apuntant a la seva pròpia IP (captures 14–16).
- [ ] Zones directa i inversa, validacions i consultes (captures 17–30).
- [ ] `waytoit.test` com a secundària i transferència de la zona pròpia (captures 31–41).
- [ ] Reenviador condicional de `escolapia.cat` (captures 42–45).
- [ ] Configuració DNS del client i resolució des del client (captures 46–55).
- [ ] Diagnosi i incidències (captures 56–59).
- [ ] Fonts consultades i declaració d'ús d'IA.
 
Per a cada prova: comandes, resultat observat i conclusió breu. Les captures han de ser pròpies; no presentis exemples com a evidències teves.
 
### 8.2 Dades del lliurament
 
| Element | Valor |
|---|---|
| Format | ⏳ _(segons el docent)_ |
| Nom del fitxer | ⏳ |
| Plataforma | ⏳ |
 
---
 
<a id="bloc-9"></a>
 
## Bloc 9. Rúbrica d'avaluació
 
| Apartat | Què es fa |
|---|---|
| [9.1 Criteris i puntuació](#91-criteris-i-puntuacio) | Resum dels criteris sobre 10 punts |
| [9.2 Autoavaluació](#92-autoavaluacio) | Marcar l'estat abans de lliurar |
 
### 9.1 Criteris i puntuació
 
| # | Criteri | Punts |
|---|---|---|
| 1 | Preparació del servidor i configuració de xarxa | 1 |
| 2 | BIND9, reenviament absolut i seguretat | 1 |
| 3 | Zona primària directa | 1,25 |
| 4 | Zona inversa i registres PTR | 1 |
| 5 | Zona secundària i transferències | 1,25 |
| 6 | Reenviador condicional per a `escolapia.cat` | 0,75 |
| 7 | Configuració del client i proves de resolució | 1 |
| 8 | Validació, diagnosi i resolució d'incidències | 1 |
| 9 | Memòria, evidències i lliurament | 1,25 |
| 10 | Fonts i declaració d'ús d'IA | 0,5 |
| | **Total** | **10** |
 
### 9.2 Autoavaluació
 
| # | Fet | Comentari |
|---|---|---|
| 1–10 | ⏳ | ⏳ |
 
---
 
<a id="fonts"></a>
 
## Fonts i declaració d'ús d'IA
 
| Apartat | Què es fa |
|---|---|
| [Material docent](#material-docent) | Origen de l'activitat |
| [Documentació tècnica](#documentacio-tecnica) | Fonts consultades |
| [Declaració d'ús d'IA](#declaracio-dus-dia) | Per a què s'ha utilitzat |
 
### Material docent
 
Adaptació de **UD3.AA3. Servidor Linux DNS BIND**, Carlos Alonso Martínez, versió `v20250808`, llicència CC BY-NC-ND 4.0.
 
### Documentació tècnica
 
- [Ubuntu Server — DNS](https://ubuntu.com/server/docs/how-to/networking/install-dns/)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/en/latest/)
- [BIND 9 — ISC](https://www.isc.org/bind/)

### Declaració d'ús d'IA

⏳ S'ha Utilitzat IA per fer una base en d'aquest MD nomes per les rutes de les imatges no m'ha generat cap mena de les comandes que he d'utilizar.

