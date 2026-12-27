### Parameter and Value Fuzzing

Hidden directories aur files discover karne ke baad, ab hum parameter aur value fuzzing mein gehray jaate hain. Yeh technique web requests ke andar parameters aur unki values ko manipulate karne par focus karti hai, taake yeh pata chal sake ke application input ko kaise process karti hai aur usmein kya vulnerabilities hain.

Parameters web ke messengers hain, jo tumhare browser aur web application ko host karne wale server ke darmiyan zaroori info le jaate hain. Yeh programming ke variables ki tarah hain, jo specific values rakhte hain aur application ke behavior par asar daalte hain.

#### GET Parameters: Openly Sharing Information

Tumhe aksar GET parameters URL mein hi milenge, question mark (`?`) ke baad. Multiple parameters ko ampersands (`&`) se jora jata hai. Misaal ke tor par:

```text
https://example.com/search?query=fuzzing&category=security

```

Is URL mein:

* `query` ek parameter hai jiski value `"fuzzing"` hai
* `category` ek aur parameter hai jiski value `"security"` hai

GET parameters postcards ki tarah hain — unki info har us bande ko nazar aati hai jo URL dekhta hai. Yeh zyada tar un actions ke liye use hotay hain jo server ki state change nahi karte, jaise searching ya filtering.

#### POST Parameters: Behind-the-Scenes Communication

Jabke GET parameters khulay postcards ki tarah hain, POST parameters sealed envelopes (band lifafon) ki tarah hain, jo apni info HTTP request ki body ke andar chhupa kar le jaate hain. Yeh directly URL mein nazar nahi aate, is liye sensitive data — jaise login credentials, personal info, ya financial details — bhejne ke liye yeh preferred method hain.

Jab tum koi form submit karte ho ya aise web page se interact karte ho jo POST requests use karta hai, to yeh hota hai:

1. **Data Collection:** Form fields mein enter ki gayi info jama ki jaati hai aur transmission ke liye tayyar hoti hai.
2. **Encoding:** Yeh data ek specific format mein encode hota hai, aam tor par `application/x-www-form-urlencoded` ya `multipart/form-data`:
* `application/x-www-form-urlencoded`: Yeh format data ko ampersands (`&`) se alag key-value pairs mein encode karta hai — GET parameters ki tarah, lekin URL ke bajaye request body mein.
* `multipart/form-data`: Yeh format tab use hota hai jab doosre data ke saath files submit karni hon. Yeh request body ko multiple parts mein taqseem karta hai, aur har part mein ek specific data ya file hoti hai.


3. **HTTP Request:** Encoded data ko HTTP POST request ki body mein rakha jata hai aur web server ko bheja jata hai.
4. **Server-Side Processing:** Server POST request receive karta hai, data decode karta hai, aur application ki logic ke mutabiq usay process karta hai.

Ek simplified misaal ke tor par, login form submit karte waqt POST request aisi lag sakti hai:

```text
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded

username=your_username&password=your_password

```

* `POST`: HTTP method (`POST`) batata hai.
* `/login`: URL path batata hai jahan form data bheja jata hai.
* `Content-Type`: Batata hai ke request body mein data kaise encode hai (is case mein `application/x-www-form-urlencoded`).
* `Request Body`: Encoded form data key-value pairs (`username` aur `password`) ki shakal mein rakhta hai.

#### Why Parameters Matter for Fuzzing

Parameters woh gateways hain jin ke zariye tum web application se interact kar sakte ho. Unki values ko manipulate karke tum test kar sakte ho ke application mukhtalif inputs par kaise respond karti hai, aur shayad vulnerabilities samne aa jayein. Misaal ke tor par:

* Shopping cart URL mein product ID badalne se pricing errors ya doosre users ke orders tak unauthorized access mil sakti hai.
* Request mein hidden parameter modify karne se hidden features ya administrative functions unlock ho sakte hain.
* Search query mein malicious code inject karne se Cross-Site Scripting (XSS) ya SQL Injection (SQLi) jaisi vulnerabilities expose ho sakti hain.

#### wenum

Is section mein hum apne target web application ke andar GET aur POST parameters dono ko explore karne ke liye `wenum` use karein ge, taake aisi hidden values nikal sakein jo unique responses trigger karein aur shayad vulnerabilities dikhayein.

Follow karne ke liye page ke neeche question section se target system start karo, aur apne spawned instance ke `IP:PORT` se `IP:PORT` ke uses replace karo. In fuzzing tasks ke liye hum `/usr/share/seclists/Discovery/Web-Content/common.txt` wordlist use karein ge.

Pehle apne attack host par `wenum` install karke tools tayyar karte hain:

```text
habib392@htb[/htb]$ pipx install git+https://github.com/WebFuzzForge/wenum
habib392@htb[/htb]$ pipx runpip wenum install setuptools

```

Phir shuru mein hum `curl` se endpoint ke saath manually interact karein ge taake uske behavior ki behtar samajh aaye:

```text
habib392@htb[/htb]$ curl http://IP:PORT/get.php
Invalid parameter valuex:

```

Response batata hai ke parameter `x` missing hai. Ek value add karke dekhte hain:

```text
habib392@htb[/htb]$ curl http://IP:PORT/get.php?x=1
Invalid parameter valuex: 1

```

Server is baar `x` parameter ko pehchanta hai lekin batata hai ke di gayi value (`1`) invalid hai. Is se lagta hai ke application waqai is parameter ki value check kar rahi hai aur validity ke mutabiq alag responses de rahi hai. Hamara maqsad woh specific value dhoondna hai jo alag — aur umeed hai zyada reveal karne wala — response trigger kare.

Manually parameter values guess karna thaka dene wala aur time-consuming hoga. Yahin par `wenum` kaam aata hai. Yeh potential values test karne ke process ko automate karta hai, jis se sahi value milne ke chances kaafi barh jaate hain.

`SecLists` ki `common.txt` wordlist se shuru karte hue `"x"` parameter ki value fuzz karne ke liye `wenum` use karte hain:

```text
habib392@htb[/htb]$ wenum -w /usr/share/seclists/Discovery/Web-Content/common.txt --hc 404 -u "http://IP:PORT/get.php?x=FUZZ"

```

* `-w`: Wordlist ka path.
* `--hc 404`: `404` status code (`Not Found`) wale responses chhupata hai, kyunke `wenum` by default har request ka log rakhta hai.
* `http://IP:PORT/get.php?x=FUZZ`: Yeh target URL hai. `wenum` parameter value `FUZZ` ko wordlist ke words se replace karega.

Results analyze karte waqt tumhe nazar aayega ke zyada tar requests `"Invalid parameter value"` message aur woh ghalat value wapas karti hain jo tumne try ki. Lekin ek line alag nazar aati hai:

```text
 200       1 L       1 W        25 B  GET      http://IP:PORT/get.php?x=OA...

```

Is se pata chalta hai ke jab parameter `x` ki value `"OA..."` set ki gayi, to server ne `200 OK` status code diya, jo valid input ka ishara hai.

Agar tum `http://IP:PORT/get.php?x=OA...` access karke dekho ge, to flag nazar aayega:

```text
habib392@htb[/htb]$ curl http://IP:PORT/get.php?x=OA...
HTB{...}

```

#### POST

POST parameters fuzz karne ke liye GET parameters ke muqable mein thora mukhtalif tareeqa chahiye. URL mein values jorne ke bajaye, hum payloads ko request body ke andar bhejne ke liye `ffuf` use karein ge. Is se hum test kar sakte hain ke application forms ya doosre POST mechanisms se aane wale data ko kaise handle karti hai.

Hamari target application mein `post.php` script ke andar `"y"` naam ka POST parameter bhi hai. Uska default behavior dekhne ke liye `curl` se probe karte hain:

```text
habib392@htb[/htb]$ curl -d "" http://IP:PORT/post.php
Invalid parameter valuey:

```

`-d` flag `curl` ko kehta hai ke empty body ke saath POST request bheje. Response batata hai ke parameter `y` expected hai lekin provide nahi kiya gaya.

GET parameters ki tarah, POST parameter values manually test karna inefficient hoga. Is process ko automate karne ke liye hum `ffuf` use karein ge:

```text
habib392@htb[/htb]$ ffuf -u http://IP:PORT/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -mc 200 -v

```

Yahan main farq `-d` flag ka istemal hai, jo `ffuf` ko batata hai ke payload (`"y=FUZZ"`) request body mein POST data ke tor par bheja jaye.

Phir se zyada tar invalid parameter responses hi aayenge. Sahi value (`"SU..."`) apne `200 OK` status code ke saath alag nazar aayegi:

```text
000000326:  200     1 L      1 W     26 Ch     "SU..."

```

Isi tarah, `"SU..."` ko sahi value pehchanne ke baad `curl` se validate karo:

```text
habib392@htb[/htb]$ curl -d "y=SU..." http://IP:PORT/post.php
HTB{...}

```

Real-world scenario mein yeh flags maujood nahi honge, aur valid parameter values pehchanne ke liye responses ka zyada bareek analysis chahiye hoga. Lekin yeh exercise is baat ka simplified demo deti hai ke `ffuf` ko use karke bahut saari potential parameter values test karne ka process kaise automate kiya jata hai.
