## FFUF Tool sy kya kuch hoo skta hao?

1. Directory find hoo skti hai:

**ffuf -w "C:\wordlists\directory-list-2.3-small.txt:FUZZ" -u "http://SERVER_IP:PORT/FUZZ"**

---

#### Pages find krny ky 2 methods hain pehla page with extension aur dosra Recursive scanning 

### First Method 

2. Extension find hoo skti hai:

**ffuf -w "C:\wordlists\web-extensions.txt:FUZZ" -u "http://SERVER_IP:PORT/blog/indexFUZZ"**

3. Page Fuzzing:

**ffuf -w "C:wordlists\directory-list-2.3-small.txt:FUZZ" -u "http://SERVER_IP:PORT/blog/FUZZ.php"**

---

### Second Method

4. Recursive scanning sy bhot kuch find hoo skta hain yani aik directory ky andar page or phir iusky andar extension waghaira sub kuch:

**ffuf -w C:\wordlists\directory-list-2.3-small.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ -recursion -recursion-depth 1 -e .php -v**

---

5. Sub-domain Fuzzing hoo skti hai

**ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u "https://FUZZ.inlanefreight.com"**

---

6. VHost Fuzzing bhi hoti hai
Sub-domain fuzzing sirf public DNS records check karti hai, is liye private ya internal names wahan nahi milte.

**ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u http://academy.htb:PORT/ -H "Host: FUZZ.academy.htb" -fs 900**

Iss command main Host Header bhi lagaya jata hai joky bhot zaroori hai.

Iss method main C:\Windows\System32\drivers\etc\hosts file ko run as administrator main notepad main khol kr jo current ip address chal rha hota hai woh likh kr iusky sath domain name likh diya jata hai jo pehly khul nhi rha hota or phir save kr diya jata hai 
iss tarah
**152.23.15.16 academy.htb**
iss ky baad iss domain ko iss ip address ki port ky sath browser ky url main khola jata hai 
iss tarah 
**http://academy.htb:53522** or phir yeh issue solve hoo jata hai or page khul jata hai or subdomains ky sath bhi aisa hi hota hai
real websites main shahid sath port na likhna pary kiunky wahan by default 80 ya 443 PORT hi use hota hai 

---

7. Parameter Fuzzing hoo skti hai jis main parameters find kiye jaty hain -d "FUZZ=key" waghaira

Humy aik page milta hai fuzzing ky zariye magar jab hum ius pr jaty hain too **"You don't have access to read the flag!"** likha aata hai

ffuf -w "C:\wordlists\burp-parameter-names.txt:FUZZ" -u "http://admin.academy.htb:PORT/admin/admin.php?FUZZ=key"

---

8. GET aur POST dono methods ky sath Parameter Fuzzing hoo skti hai

Jab hamy GET method sy parameter milta hai too hum isay browser main kholty hain too error aata hai "This method is deprecated." yani ab yeh method purana hoo chuka iss liye phir wahan POST method use hota hai

**ffuf -w "C:\wordlists\burp-parameter-names.txt:FUZZ" -u http://admin.academy.htb:PORT/admin/admin.php -X POST -d "FUZZ=key" -H "Content-Type: application/x-www-form-urlencoded"**

9. Phir Parameter ky andar ki value bhi Fuzz hoo skti hai

**ffuf -w "C:\ids.txt:FUZZ"\ -u "http://admin.academy.htb:PORT/admin/admin.php" -X POST -d "id=FUZZ" -H "Content-Type: application/x-www-form-urlencoded"**

10. Kuch domains or subdomains browser main nhi khulti ya 301 redirect aata hai inn ko ip address ky sath link kr ky PORT ky zariye khola jata hai

