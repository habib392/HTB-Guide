### HTTP Kya Hai?
Aaj kal zyada tar web aur mobile apps internet par data bhejne aur mangwane ke liye **HTTP** (HyperText Transfer Protocol) ka istemal karti hain. Yeh ek application-level protocol hai jo World Wide Web ke resources tak pohnchne ke kaam aata hai.
 * **Hypertext:** Aisa text jisme doosre resources ke links hon aur jise reader aasani se samajh aur parh sake.
 * **Client aur Server:** HTTP communication mein ek **client** (jaise aapka browser ya script) hota hai aur ek **server** (jahan website ya app host hoti hai). Client resource mangwata hai, server us request ko process karta hai, aur jawab mein resource bhejta hai.
 * **Ports:** HTTP ka default port **80** hota hai (aur HTTPS ka **443**), lekin server configuration ke mutabiq kisi aur port par bhi chal sakta hai.
 * **Domain aur URL:** Jab hum kisi site par jaate hain to aksar ek **FQDN** (Fully Qualified Domain Name) ko **URL** (Uniform Resource Locator) ke zariye likhte hain, jaise [www.hackthebox.com](https://www.hackthebox.com).
### URL Kya Hai Aur Iske Hisse?
HTTP par resources tak pohnchne ke liye **URL** istemal hota hai. URL sirf site ka naam nahi batata, balkay uske andar ka exact rasta, parameters, aur doosri details bhi batata hai.
| Component | Example | Matlab / Kaam |
|---|---|---|
| **Scheme** | http:// https:// | Batata hai ke client kaunsa protocol use kar raha hai. Iske aakhir mein :// hota hai. |
| **User Info** | admin:password@ | Yeh optional hissa hai jisme host par authenticate karne ke liye credentials (username:password) hote hain aur aakhir mein @ lagta hai. |
| **Host** | inlanefreight.com | Resource ki location batata hai. Yeh hostname (domain) ya IP address ho sakta hai. |
| **Port** | :80 | Host ke baad colon (:) ke saath aata hai. Agar na likha ho to http ke liye 80 aur https ke liye 443 default mana jata hai. |
| **Path** | /dashboard.php | Us file ya folder ka rasta batata hai jo access ho raha hai. Agar path na diya ho to server default index file (jaise index.html) bhejta hai. |
| **Query String** | ?login=true | Question mark (?) se shuru hota hai aur ismein parameter=value pair hota hai. Ek se zyada parameters ho to unhe & se alag karte hain. |
| **Fragments** | #status | Browser isko client-side par handle karta hai taake page ke kisi khaas section ya heading par jump kar sake. |
### Sabse Zaroori Baat
Har URL mein saare parts hona zaroori nahi hota. **Scheme** aur **Host** main mandatory cheezein hain; inke baghair request ko pata hi nahi chalega ke kis protocol se kis target par jaana hai.
Penetration testing ke nazar se **Path**, **Query String**, aur **User Info** bohot kaam ke hote hain kyunki yahin se aksar user input server tak pohnchta hai.

---

### 1. DNS Resolution (Domain se IP Lena)
Jab aap pehli baar browser mein inlanefreight.com likhte hain, to server direct domain naam se baat nahi kar sakta; usko **IP address** chahiye hota hai.
 * Browser sabse pehle **DNS** (Domain Name System) server ko request bhejta hai taake inlanefreight.com ka IP address mil sake.
 * DNS server us domain ka IP dhoondh kar browser ko wapas bhejta hai.
### 2. Local /etc/hosts File Ka Kaam
 * Aksar browsers bahar ke DNS server par jaane se pehle system ki local /etc/hosts file check karte hain.
 * Agar domain wahan mil jaye to wahi IP use hota hai; warna external DNS servers se poocha jata hai.
 * Pentesting aur lab practice mein (jaise HTB ya local labs) hum /etc/hosts mein manually IP ke aage domain name likh kar custom resolution set kar sakte hain.
### 3. HTTP GET Request Bhejna
 * IP address milne ke baad browser default HTTP port (jaise **80**) par ek **GET** request bhejta hai.
 * Is request mein root path / maanga jata hai (matlab website ka main root).
### 4. Server Processing Aur 200 OK Response
 * Web server request receive karke usko process karta hai.
 * Jab / path ki request aati hai, to server by default index file (jaise index.html) read karta hai.
 * Server us file ka content aur ek **HTTP response** bhejta hai, jisme status code jaise 200 OK hota hai—iska matlab request successfully process ho gayi.
### 5. Browser Rendering
 * Aakhir mein browser index.html ka data receive karke usko render (display) karta hai aur screen par page user ko nazar aa jata hai.
 * Yeh module khaas tor par **HTTP web requests** par focus karta hai, jabke HTML aur web apps ki mazeed tafseel *Introduction to Web Applications* module mein aati hai.

---

### 1. cURL Kya Hai?
cURL (**client URL**) ek command-line tool aur library hai jo HTTP ke saath-saath bohot se doosre protocols ko bhi support karta hai.
 * Penetration testing mein hum aksar raw request aur response dekhna chahte hain, jo terminal mein browser ke muqable zyada fast aur asaan hota hai.
 * Example mein [http://info.cern.ch/](http://info.cern.ch/) use hua hai—yeh duniya ki pehli website maani jaati hai, jise 1990 mein banaya gaya aur August 1991 mein CERN par Tim Berners-Lee ne public kiya.
### 2. Basic Request Aur Raw Output
Jab aap curl [http://info.cern.ch/](http://info.cern.ch/) chalate hain:
 * Browser ki tarah cURL HTML, CSS, ya JavaScript ko render karke visual page nahi dikhata.
 * Balkay raw response (jaise HTML tags <html>, <h1> waghera) terminal mein print kar deta hai.
### 3. Output Ko File Mein Save Karna (-o aur -O)
 * **-O (capital O):** Remote file ke original naam se hi output save karta hai, jaise curl -O [http://info.cern.ch/index.html](http://info.cern.ch/index.html) se index.html ban jayegi.
 * **-o (small o):** Apni marzi ka output file naam dene ke liye use hota hai.
 * **-s (silent):** Download/progress status chhupane ke liye use hota hai, jaise curl -s -O [http://info.cern.ch/index.html](http://info.cern.ch/index.html).
### 4. Zaroori Flags Aur Help (-h, man curl)
curl -h se common flags ki list milti hai. Aage aane wale sections mein inme se zyada tar flags ka practical use aayega:
| Flag | Long Form | Kaam |
|---|---|---|
| -d | --data <data> | HTTP **POST** data bhejne ke liye |
| -h | --help <category> | Help ya kisi category ki help dekhne ke liye |
| -i | --include | Output mein response headers bhi shamil karne ke liye |
| -o | --output <file> | Output ko apni di hui file mein likhne ke liye |
| -O | --remote-name | Remote file ke naam se output save karne ke liye |
| -s | --silent | Progress/status output ko silent karne ke liye |
| -u | --user <user:password> | Server authentication ke liye username aur password |
| -A | --user-agent <name> | Custom User-Agent header bhejne ke liye |
| -v | --verbose | Request aur response ki detailed (talkative) info dekhne ke liye |
Mazeed options ke liye curl --help all, kisi category ke liye --help category (jaise -h http), aur full manual ke liye man curl use kiya ja sakta hai.

