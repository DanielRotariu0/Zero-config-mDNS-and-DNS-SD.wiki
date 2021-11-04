# Aplicatie de tip Zero-configuration
    
O aplicatie de tip Zero-configuration este un set de tehnologii care creaza automat o retea de calculatoarea functionala bazata pe adresa IP atunci cand calculatoarele sau perifericele de internet sunt interconectate intre ele. Aceasta nu necesita interventii din partea unui operator sau configurari speciale de server. Fara zero-config, un administrator de retea trebuie sa seteze serviciile de internet, cum ar fi DHCP(Dynamic Host Configuraion Protocop) si DNS(Domain Name System) sau sa configureze setarile la retea a fiecarui calculator manual.

![](https://www.researchgate.net/profile/Michel-Parent-3/publication/228613120/figure/fig3/AS:301804354064384@1448967173036/Zero-Configuration-Networking.png)

### Zero-config este construit pe trei tehnologii de baza, acestea sunt: 
1. Atribuirea automata a adreselor numerice de retea pentru dispozitivele conectate in retea(ceea ce elimina nevoia configurarii serverului DHCP)

    Daca sistemul de retea IPS nu are atribuita o adresa IP, atunci reteaua zero-configuration foloseste adresarea link-local sa creeze o adresa IP intr-un interval de adrese. Cand o adresa IP este aleasa, procesul link-local trimite o interogare cu acea adresa IP in retea pentru a vedea daca adresa IP este deja folosita. Daca nu este niciun raspuns, atunci adresa IP este atribuita sistemului de retea IPS.

2. Distributia si rezolutia automata a numelor de gazda(hostname) ale calculatoarelor(ceea ce elimina nevoia configurarii unui server DNS)

    Reteaua zero-configuration implementeaza multicast-DNS, mDNS permite sistemului de retea IPS sa selecteze un nume de domeniu in spatiul de nume local si apoi acel nume este transmis folosind un multicast special de adresare IP, permitand celorlalte dispozitive din retea sa se conecteze la acesta prin nume in loc de adresa IP.
3. Localizarea automata a serviciilor de retea prin intermediul DNS-SD

    Aplicatia zero-configuration permite sistemului de retea IPS sa utilizeze interogarile standarde DNS pentru a descoperi dispozitive inregistrate in retea care transmit serviciile pe care le furnizeaza.

### DNS
DNS(sistem de nume de domeniu) este un sistem ierarhic si descentralizat pentru calculatoare, servicii sau alte resurse conectate la internet sau o retea privata. 
    Protocoalele de internet folosesc adrese IP pentru comuncatii, dar acestea nu sunt la indemana oamenilor. Pentru a rezolva aceasta problema, se foloseste DNS, care asociaza nume adreselor IP ceea ce permite citirea mai usoara a diferite nume de domenii. Utilizatorii scriu nume de domenii, cum ar fi exemple.org, iar soft-ul DNS al calculatorului cauta in baza de date DNS pentru a obtine adresa IP corespunzatoare.

![](http://hethongbokhoe.com/wp-content/uploads/imager_1_1480_700.jpg)

### Multicast DNS
In retelele de calculatoare, protocolul multicast-DNS(mDNS) rezolva numele de gazda in adresele IP din retelele mici care nu includ un server de nume local.  Este un serviciu zero-configuration, care utilizeaza aceeasi interfata programata, formate de pachete si semantica de operare ca unicast DNS. A fost creat pentru a fi atat un protocol de sine statator cat si sa fie compatibil cu servere standard DNS.

Cand un client mDNS trebuie sa identifice un nume de gazda, trimite o interogare IP multicast care solicita ca gazda ce are acel nume sa se identifice. Dispozitivul cautat trimite apoi un mesaj multicast ce include adresa IP a sa. Toate dispozitivele din acea subretea pot folosi apoi acea informatie pentru a-si actualiza cache-ul mDNS. Orice dispozitiv poate renunta la numele sau trimitand ca raspuns un pachet ce are valoarea zero in campul TTL(time to live).

![](https://www.researchgate.net/publication/345017736/figure/fig5/AS:953311133982722@1604298494369/multicast-DNS-Architecture-DNS-Domain-Name-System.png)

### DNS Service Discovery
Descoperire servicii prin DNS (DNS-SD) este un mod de a folosi standardul DNS de programare a interfetelor, serverelor, si a pachetelor de formare pentru a cauta servicii in retea. DNS-SD permite clientilor sa descopere o lista numita de instante de serviciu si sa rezolve acele servicii la numele de gazda folosind interogarile standard DNS.

Toate dispozitivele pot transmite ce serviciu pun la dispozitie. Spre exemplu, o imprimanta poate transmite ca are servicii de printare disponibile. Celelalte dispozitive din retea care cauta anumite servicii pot vedea o lista de dispozitive care sunt capabile sa ofere acel serviciu si se pot conecta automat la acestea. Un utilizator trebuie doar sa trimita o interogare in retea prin care poate vedea daca un anumit serviciu exista si sa se conecteze cu usurinta la acesta.

![](https://www.researchgate.net/profile/Khaled-Hassan-13/publication/304625682/figure/fig20/AS:378686671998989@1467297346784/Service-Discovery-at-DNS-SD.png)

### SRV Record

O intrare de tip Service (SRV record) contine date specifice DNS care definesc locatia (spre exemplu: numele de gazda, numarul portului) serverului pentru un anumit serviciu specificat.

O intrare de tip SRV are forma:

_service._proto.name. ttl IN SRV priority weight port target.
* service: numele serviciului dorit.
* proto: protocolul de transport pentru serviciul dorit; de obicei este TCP sau UDP.
* name: numele de domeniu unde aceasta intrare este valida.
* ttl: camp standard DNS time to live.
* IN: camp standard DNS class (este mereu IN).
* SRV: tipul intrarii (este mereu SRV).
* priority: prioritatea gazdei tinta, valoare mai mica inseamna prioritate mai ridicata.
* weight: o valoare relativa pentru intrarile cu aceeasi prioritate, o valoare mai mare in acest camp reprezinta o sansa mai mare de a fi aleasa.
* port: portul TCP sau UDP unde serviciul va fi gasit.
* target: numele de gazda al dispozitivului ce pune la dispozitie acel serviciu.

Exemple:

_service._proto.name.  TTL   class SRV priority weight port target.

_sip._tcp.example.com.   86400 IN    SRV 10       60     5060 bigbox.example.com.

_sip._tcp.example.com.   86400 IN    SRV 10       20     5060 smallbox1.example.com.

_sip._tcp.example.com.   86400 IN    SRV 10       20     5060 smallbox2.example.com.

_sip._tcp.example.com.   86400 IN    SRV 20       0      5060 backupbox.example.com.

### Proiectarea Aplicatiei
* Mod responder

    -Prin intermediul interfeței se va putea configura numele echipamentului (folosind domeniul .local)

    -Prin intermediul interfeței vor putea fi adăugate/șterse diferite servicii oferite (intrari de tip SRV)

* Mod resolver

    -Va putea determina adresa IP a unui echipament pe baza numelui din domeniul .local

    -Va putea determina toate serviciile disponibile pe un echipament

    -Va putea determina toate echipamentele din rețeaua locală care oferă un anumit serviciu 

Limbaj folosit: Python 

IDE: PyCharm

Interfata: PyQt

### Implementari cunoscute

* Bonjour

    Aplicatie implementata de Apple ce realizeaza descoperire de servicii, asignare de adrese, rezolutie de nume.

    Bonjour localizeaza dispozitive precum imprimante, calculatoare, si serviciile oferite de acestea intr-o retea locala folosind intrari de tip SRV specifice mDNS.

* Avahi

    Reprezinta o implementare folosita pe sistemele de operare Linux. Avahi este preinstalat pe majoritatea sistemelor Linux si foloseste mDNS si DNS-SD.

### Bibliografie
https://www.ibm.com/docs/en/snips/4.6.0?topic=networking-what-is-zero-configuration

http://www.zeroconf.org/

https://en.wikipedia.org/wiki/Zero-configuration_networking

https://web.archive.org/web/20160103040954/http://www.isoc.org/inet2000/cdproceedings/3c/3c_3.htm

https://documentation.help/Microchip-TCP.IP-Stack/Zero_Configuration_(ZeroConf).html

https://www.oreilly.com/library/view/zero-configuration-networking/0596101007/ch01.html

https://ro.wikipedia.org/wiki/Sistem_de_nume_de_domeniu

https://en.wikipedia.org/wiki/Multicast_DNS

http://www.dns-sd.org/

https://en.wikipedia.org/wiki/SRV_record





