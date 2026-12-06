### 1. Back End Server Kya Hai?
**Back-end server** back end par mojood woh hardware aur operating system hota hai jo web application chalane ke liye zaroori tamam applications ko host karta hai. Yeh woh asal system hai jo poori web application banane wale tamam processes chalata aur tasks pooray karta hai. Back-end server **Data access layer** mein fit aata hai.
### 2. Software Aur Mashhoor Stacks
Back-end server ke andar baqi 3 back-end components hotay hain:
 * **Web Server:** Maslan Apache, NGINX, IIS.
 * **Database:** Maslan MySQL, MS SQL, Oracle.
 * **Development Framework / Web Application:** Maslan PHP, C#, Java.
Is ke ilawa back-end server par **hypervisors**, **containers**, aur **WAFs** jaisay doosray software components bhi ho saktay hain.
Back-end servers ke liye "stacks" ke bohot se mashhoor combinations hotay hain, jin mein back-end components ka aik khas set hota hai. Screenshot mein di gayi aam misalein:
 * **LAMP:** Linux, Apache, MySQL, aur PHP.
 * **WAMP:** Windows, Apache, MySQL, aur PHP.
 * **WINS:** Windows, IIS, .NET, aur SQL Server.
 * **MAMP:** macOS, Apache, MySQL, aur PHP.
 * **XAMPP:** Cross Platform, Apache, MySQL, aur PHP/Perl.
### 3. Hardware
Back-end server mein tamam zaroori hardware hota hai. Hardware ki power aur performance capabilities se tay hota hai ke web application kitni stable aur responsive hogi. Jaisa ke *Architecture* section mein pehle discuss hua, bohot si architectures — khas tor par bari web applications ke liye — is tarah design ki jaati hain ke woh apna load bohot se back-end servers par distribute kar saken jo mil kar aik hi tasks kartay hain aur end-user tak web application pohanchatay hain. Web applications ko seedha kisi aik back-end server par chalne ki zaroorat nahi hoti, balkay woh **data centers** aur **cloud hosting services** ka istemal kar sakti hain jo web application ke liye virtual hosts deti hain.
### 4. Screenshot Ke Neeche Diye Gaye Question 1 Ka Jawab
Sawal poochta hai: *"What operating system is 'WAMP' used with?"*
Stack table ke mutabiq **WAMP** mein W **Windows** ke liye hai, is liye is ka jawab hai:
Windows
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab kisi target ka stack (jaise Linux vs. Windows, Apache vs. IIS/NGINX, PHP vs. .NET/Java, MySQL vs. MS SQL) pehchan mein aaye, toh us hisaab se files, paths, errors, aur back-end behavior ko samajhna bohot aasan ho jata hai.
