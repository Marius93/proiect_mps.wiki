###### Scopul documentului (Document purpose)
      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Scopul acestui document este de a oferi o descriere completa a designului aplicatiei, astfel incat 
dezvoltatorii software sa poata intelege si construi produsul in concordanta cu asteptarile arhitectului.
###### Obiective (Objectives)
       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Realizarea unui joc single/multi player. 
###### Conținutul documentului (Document overview)
      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Informatii asupra arhitecturii proiectului.
###### Modelul datelor (Data Design)
       
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date globale (Global Data Structure)<br> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date de legătură (Linking Data Structure) <br> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date temporare (Temporary data structure) <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatul fișierelor utilizate (File Formats) <br> 
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      .java .js .css .html .txt
###### Modelul arhitectural și modelul componentelor (Architectural and component-level design)
       
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Arhitectura sistemului (System Architecture) <br>
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Șabloane arhitecturale folosite (Architectural Patterns)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pentru acest proiect vom utiliza modelul arhitectural client-server.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Modelul client-server este o arhitectura de tip aplicatie distribuita, care partajeaza procesarea intre furnizorii de servicii (serverele) si elementele care solicita servicii (clientii).
            
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Diagrama de arhitectură (Architecture Diagram)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![diagrama_uml](https://github.com/Marius93/proiect_mps/blob/master/docs/Proiect_MPS.png)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Descrierea componentelor (Component Description)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clientul este reprezentat printr-o interfata web in care utilizatorul isi introduce datele. Acestea sunt trimise la server prin request-uri http de tipul POST/GET.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Server-ul are rolul de a valida autentificarea utilizatorilor, de a genera random zarurile precum si de a calcula scorul pe baza cuvintelor introduse de utilizator.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Persistenta datelor este facuta la momentul actual pe baza CSV-urilor,trecandu-se mai apoi la folosirea MongoDb.


###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Restricțiile de implementare (Implementation Requirements)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aceasta aplicatie este o aplicatie de tip desktop, neputand fi accesata de pe platforme mobile.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Interacțiunea dintre componente (Component Interaction)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Serverul asigura gestiunea utilizatorilor si conexiunea dintre ei, iar componenta de tip client solicita 
        serverului informatii prin intermediul request-urilor.

######Modelul interfeței cu utilizatorul (User Interface Design)

######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Succesiunea interfețelor (Flowchart)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primul contact pe care utilizatorul il are cu aplicatia este prin intermediul interfetei de logare. Aici acesta isi introduce credentialele, care vor fi transmise care server. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Urmatorul pas este cel in care jucatorul isi alege modul de joc: single/multi player, dupa care apare fereastra de joc. 

######&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ferestrele aplicației (Screen Images)
#####&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Old version
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![login](https://github.com/Marius93/proiect_mps/blob/master/docs/login.jpg) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![singlePlayer](https://github.com/Marius93/proiect_mps/blob/master/docs/singlePlayer.jpg)

#####&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;New version
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![new_login](https://cloud.githubusercontent.com/assets/8852386/11228484/7d16c358-8d95-11e5-88ba-de8e29a47fc0.jpg) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![new_start_game](https://cloud.githubusercontent.com/assets/8852386/11228575/35a2b134-8d96-11e5-957c-2388db81242d.jpg) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![new_end_game](https://cloud.githubusercontent.com/assets/8852386/11228590/5a76e0d4-8d96-11e5-8906-4e0889911817.jpg)
###### Elemente de testare (Testing Issues)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Componente critice (Critical components)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Este necesare testarea individuala a fiecarei componente (client si server), precum si interactiunea dintre aceastea. Totodata trebuie testata si interfata grafica. 
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alternative (Alternatives)
          


