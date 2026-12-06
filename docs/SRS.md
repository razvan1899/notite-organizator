# SRS

## Introducere

Documentul descrie cerințele pentru aplicația „Roast”. Cerințele sunt separate în funcționale și nefuncționale.

Scop. Documentul servește ca bază pentru proiectare, implementare și testare.

Domeniu. Aplicație mobilă pentru crearea, organizarea, partajarea și sincronizarea notițelor.

## Descriere generală

Aplicația este un produs independent, format dintr-un client mobil și un server cloud. Clientul păstrează o copie locală a notelor, iar serverul stochează copia comună folosită pentru sincronizare și partajare.

Utilizatorii sunt persoane fără pregătire tehnică. Se presupune că dispozitivul are acces la internet ocazional, nu permanent. Constrângerile principale sunt păstrarea confidențialității datelor și respectarea legislației privind datele personale.

## Cerințe funcționale

|ID|Cerință funcțională|Prioritate|
|-|-|-|
|FR-01|Sistemul permite înregistrarea și autentificarea utilizatorului prin e-mail și parolă (opțional, prin amprentă sau recunoaștere facială).|Înaltă|
|FR-02|Utilizatorul poate crea o notă nouă cu titlu și conținut text.|Înaltă|
|FR-03|Utilizatorul poate edita o notă existentă (titlu, conținut, formatare de bază); modificările se salvează automat.|Înaltă|
|FR-04|Utilizatorul poate șterge o notă; nota ajunge în coș și poate fi restaurată timp de 30 de zile.|Medie|
|FR-05|Utilizatorul poate atașa imagini sau fișiere la o notă.|Medie|
|FR-06|Utilizatorul poate crea sarcini cu oră limită, afișate în „Planul de azi”, și primește notificări.|Medie|
|FR-07|Utilizatorul poate organiza notele pe categorii (Personal, Muncă, Liste) și le poate filtra.|Medie|
|FR-08|Sistemul oferă căutare după titlu, conținut și categorie.|Înaltă|
|FR-09|Utilizatorul poate fixa notele importante în partea de sus a listei.|Scăzută|
|FR-10|Utilizatorul poate partaja o notă cu alt utilizator, indicând dreptul de acces (citire sau editare).|Înaltă|
|FR-11|Utilizatorul poate genera un link de partajare și îl poate revoca ulterior.|Scăzută|
|FR-12|Sistemul sincronizează notele cu cloudul automat și la cererea utilizatorului.|Înaltă|
|FR-13|Aplicația funcționează fără internet; modificările se pun în coadă și se sincronizează la reconectare.|Înaltă|
|FR-14|Utilizatorul poate exporta o notă în format PDF sau TXT.|Scăzută|

## Cerințe nefuncționale

|ID|Cerință nefuncțională|Categorie|
|-|-|-|
|NFR-01|Conținutul notelor este criptat cu AES-256 înainte de salvarea locală și este păstrat criptat pe server.|Securitate|
|NFR-02|Transmiterea datelor între aplicație și server se face exclusiv prin HTTPS (TLS 1.2 sau mai nou).|Securitate|
|NFR-03|Parolele sunt protejate prin hash cu salt. Cheile de criptare sunt păstrate în depozitul securizat al dispozitivului; pe server, cheile sunt gestionate separat de date.|Securitate|
|NFR-04|O notă se deschide în cel mult 1 secundă, iar căutarea returnează rezultate în cel mult 2 secunde pentru 5000 de note.|Performanță|
|NFR-05|Sincronizarea unei note modificate durează cel mult 5 secunde la o conexiune normală.|Performanță|
|NFR-06|Interfața este disponibilă în română și engleză, iar crearea unei note necesită cel mult două atingeri de la ecranul principal.|Utilizabilitate|
|NFR-07|Aplicația rulează pe Android 8.0 sau mai nou și pe iOS 14 sau mai nou.|Compatibilitate|
|NFR-08|Datele nu se pierd la întreruperea conexiunii sau la închiderea forțată a aplicației; serverul face copii de rezervă zilnice.|Fiabilitate|
|NFR-09|Serverul este disponibil cel puțin 99% din timp pe lună.|Disponibilitate|
|NFR-10|Prelucrarea datelor personale respectă Regulamentul (UE) 2016/679 (GDPR); utilizatorul își poate șterge contul și datele.|Confidențialitate|
|NFR-11|Codul este structurat modular, cu teste automate care acoperă cel puțin 70% din logica de bază.|Mentenabilitate|
|NFR-12|Textul poate fi mărit din setările sistemului, iar contrastul culorilor respectă recomandările de accesibilitate.|Accesibilitate|



