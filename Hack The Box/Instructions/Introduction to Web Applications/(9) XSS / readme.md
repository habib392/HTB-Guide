### 1. XSS Kya Hai Aur HTML Injection Se Kaise Mukhtalif Hai?
**HTML Injection** vulnerabilities ko aksar **Cross-Site Scripting (XSS)** attacks karne ke liye bhi istemal kiya ja sakta hai — is mein **JavaScript code** inject kiya jata hai taake client-side par execute ho. Jab hum victim ki machine par code execute kar saktay hain, toh hum mumkinah tor par victim ke account ya us ki machine tak bhi access pa saktay hain.
 * **Farq:** Practice mein XSS aur HTML Injection bohot milte-julte hain, lekin XSS mein sirf HTML code inject karne ke bajaye **JavaScript code** inject kiya jata hai taake client-side par zyada advanced attacks kiye ja saken.
### 2. XSS Ki 3 Main Types
 * **Reflected XSS:** Tab hoti hai jab user input processing ke baad page par display kiya jata hai (maslan search result ya error message).
 * **Stored XSS:** Tab hoti hai jab user input back end database mein save hota hai aur phir retrieve hone par display hota hai (maslan posts ya comments).
 * **DOM XSS:** Tab hoti hai jab user input browser mein seedha dikhaya jata hai aur kisi HTML **DOM object** mein likha jata hai (maslan vulnerable username ya page title).
### 3. Example: Payload Se Cookie Value Nikalna
Pichli HTML Injection wali misal mein bilkul koi input sanitization nahi thi, is liye wohi page XSS attacks ke liye bhi vulnerable ho sakta hai. Hum yeh **DOM XSS** JavaScript payload daal kar dekh saktay hain jo current user ki cookie value dikhani chahiye:
#"><img src=/ onerror=alert(document.cookie)>
 * **Kya Hota Hai?** Payload daal kar **OK** dabane par aik alert popup window khulti hai jis mein cookie value (cookie=6f1583ba802407f5a624b5ce4c62067) nazar aati hai.
 * **Kaise Kaam Karta Hai?** Yeh payload HTML document tree ko access kar ke cookie object ki value hasil karta hai. Jab browser input process karta hai toh woh aik naya **DOM** mana jata hai aur hamari JavaScript execute ho kar popup mein cookie value wapas dikhati hai.
 * **Attack Ka Khatra:** Attacker is ko cookie sessions churane aur apne paas bhejne ke liye istemal kar sakta hai taake victim ke account mein authenticate kar sakay, aur isi attack se web app ke users ke khilaf doosray attacks bhi kiye ja saktay hain. XSS aik bohot bara topic hai jo aage ke modules mein detail mein parhaya jayega.
### 4. Question 1 Ka Zikr
Screenshot ke neeche **Question 1** poochta hai: *"Try to use XSS to get the cookie value in the above page"* — is ke liye pehle target system spawn kar ke us page par document.cookie access karne wala XSS payload run kar ke cookie value nikalni hogi.
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab kisi input mein onerror= ya <script> ke zariye JS execute ho jaye, toh foran dekho ke kya document.cookie (agar HttpOnly na ho) ya session/token access ho raha hai — aur yeh bhi dekho ke issue **Reflected**, **Stored**, ya **DOM** mein se konsi type hai.
