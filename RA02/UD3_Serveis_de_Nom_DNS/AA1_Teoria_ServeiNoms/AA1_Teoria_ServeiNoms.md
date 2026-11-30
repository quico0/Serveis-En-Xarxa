# Pràctica DNS – Projecte de Consultoria TechCloud Solutions

**Alumne/a:** [Nom i cognoms]
**Client:** Innovació Tecnològica del Maresme S.L.
**Data:** [Data de lliurament]

---

## Taula de continguts

1. [Part A. Diagnosi avançada amb dig](#1-part-a-diagnosi-avançada-amb-dig)

2. [Part B. Comprovació amb nslookup (mode interactiu)](#2-part-b-comprovació-amb-nslookup-mode-interactiu)

3. [Part C. Resolució local i mDNS](#3-part-c-resolució-local-i-mdns)

---

## 1. Part A. Diagnosi avançada amb dig

### Comanda 1: Registre A

```bash
dig tecnocampus.cat A
```

![Execució de dig tecnocampus.cat A](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/1.png)

**Anàlisi:**

| Dada | Valor obtingut |
|---|---|
| IP de resposta | [IP] |
| TTL | [segons] |
| Servidor DNS que ha respost | [IP] |

La IP de resposta apareix a l'`ANSWER SECTION`. El TTL indica quants segons es pot conservar el registre a la memòria cau abans de tornar-lo a consultar. El servidor que ha respost es mostra a la línia `SERVER`, al final de la sortida.

### Comanda 2: Registres NS

```bash
dig tecnocampus.cat NS
```

![Execució de dig tecnocampus.cat NS](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/2.png)

**Anàlisi:**

Els servidors de noms autoritatius del domini són:

- [Servidor NS 1]
- [Servidor NS 2]
- [Afegiu-ne més si n'hi ha]

Aquests servidors allotgen la zona del domini i en donen la informació oficial. Disposar-ne de més d'un aporta redundància.

### Comanda 3: Registre SOA

```bash
dig tecnocampus.cat SOA
```

![Execució de dig tecnocampus.cat SOA](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/3.png)

**Anàlisi:**

| Dada | Valor obtingut |
|---|---|
| Correu de l'administrador (rname) | [rname] → [correu amb @] |
| Número de sèrie (serial) | [serial] |

Al camp `rname`, el primer punt no escapat substitueix el símbol `@` (per exemple, `admin.exemple.cat.` equival a `admin@exemple.cat`). El número de sèrie identifica la versió de la zona: quan augmenta, els servidors secundaris saben que han de transferir-la de nou.

### Comanda 4: Resolució inversa

```bash
dig -x 108.157.113.8
```

![Execució de la resolució inversa amb dig -x](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/4.png)

**Anàlisi:**

- Nom consultat (zona `in-addr.arpa`): [nom]
- Registre PTR obtingut: [nom de domini, o "no n'hi ha cap"]

El registre PTR associa una adreça IP amb un nom. La consulta es fa a la zona `in-addr.arpa`, amb els octets de la IP en ordre invers. El nom obtingut pot no ser `tecnocampus.cat` (per exemple, si la IP pertany a un proveïdor d'allotjament), i també pot ser que no hi hagi cap PTR configurat.

[Indiqueu quin d'aquests casos heu obtingut.]

---

## 2. Part B. Comprovació amb nslookup (mode interactiu)

### Comanda 5: Consulta no autoritativa

```plaintext
nslookup
> set type=A
> tecnocampus.cat
```

![Consulta no autoritativa amb nslookup](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/5.png)

**Anàlisi:**

La resposta indica `Non-authoritative answer` perquè el servidor consultat no és autoritatiu per a `tecnocampus.cat`. És un servidor recursiu que ha obtingut la dada d'altres servidors o la tenia a la memòria cau.

IP obtinguda: [IP]. Servidor consultat: [IP del servidor].

### Comanda 6: Consulta autoritativa

```plaintext
nslookup
> server ns-535.awsdns-02.net
> set type=A
> tecnocampus.cat
> exit
```

![Consulta autoritativa amb nslookup](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/6.png)

**Anàlisi:**

| | Comanda 5 | Comanda 6 |
|---|---|---|
| Servidor consultat | [servidor] | [servidor] |
| IP obtinguda | [IP] | [IP] |
| Indicador `Non-authoritative answer` | [Sí/No] | [Sí/No] |

En consultar directament un servidor autoritatiu, l'avís `Non-authoritative answer` ha de desaparèixer, ja que la resposta prové del servidor que gestiona la zona.

---

## 3. Part C. Resolució local i mDNS

### Nom d'host de la màquina

```bash
hostname
```

![Nom d'host de la màquina Zorin OS](/RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_ServeiNoms/media/7.png)

Nom d'host obtingut: quico-VirtualBox

### Ping des d'un altre equip

```bash
ping quico-VirtualBox.local
```