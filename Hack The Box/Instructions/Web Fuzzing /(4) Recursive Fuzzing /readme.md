### Recursive Fuzzing

Ab tak humne focus kiya hai ke web root ke bilkul neeche wali directories aur kisi ek directory ke andar wali files ko kaise fuzz karein. Lekin agar hamare target ka structure complex ho jismein multiple nested directories hon to kya? Har level ko manually fuzz karna thaka dene wala aur time-consuming hoga. Yahin par recursive fuzzing kaam aati hai.

#### How Recursive Fuzzing Works

Recursive fuzzing web application ke directory structure ki gehrai mein jaane ka ek automated tareeqa hai. Yeh kaafi basic 3-step process hai:

1. **Initial Fuzzing:**
* Fuzzing process top-level directory se shuru hota hai, jo aam tor par web root (`/`) hoti hai.
* Fuzzer potential directory aur file names wali wordlist ke mutabiq requests bhejna shuru karta hai.
* Fuzzer server responses analyze karta hai aur successful results (e.g., HTTP `200 OK`) dekhta hai jo directory ki mojoodgi batate hain.


2. **Directory Discovery and Expansion:**
* Jab koi valid directory milti hai, to fuzzer usay sirf note nahi karta. Woh us directory ke liye ek nayi branch banata hai, aur essentially base URL ke aakhir mein directory ka naam jor deta hai.
* Misaal ke tor par, agar fuzzer ko root level par `admin` naam ki directory milti hai, to woh `http://localhost/admin/` jaisi nayi branch banayega.
* Yeh nayi branch ek naye fuzzing process ka starting point ban jaati hai. Fuzzer phir se wordlist par iterate karega aur har entry ko nayi branch ke URL ke aakhir mein jorega (e.g., `http://localhost/admin/FUZZ`).


3. **Iterative Depth:**
* Yeh process har discover hui directory ke liye repeat hota hai, mazeed branches banata hai, aur web application ke structure mein fuzzing scope ko aur gehra karta hai.
* Yeh tab tak chalta rehta hai jab tak koi specified depth limit na aa jaye (e.g., maximum 3 levels deep) ya koi aur valid directory na mile.



Ek tree structure ka tasavvur karo jismein web root trunk (tana) hai, aur har discover hui directory ek branch (shakh) hai. Recursive fuzzing har branch ko systematically explore karti hai, aur tab tak gehri jaati hai jab tak leaves (files) tak na pohnch jaye ya koi pehle se tay shuda stopping point na aa jaye.

#### Why Use Recursive Fuzzing?

Complex web applications ke saath kaam karte waqt recursive fuzzing ek practical zaroorat hai:

* **Efficiency:** Nested directories ki discovery ko automate karne se manual exploration ke muqable mein kaafi waqt bachta hai.
* **Thoroughness:** Yeh directory structure ki har branch ko systematically explore karti hai, jis se hidden assets miss hone ka khatra kam hota hai.
* **Reduced Manual Effort:** Tumhe fuzz karne ke liye har nayi directory manually input karne ki zaroorat nahi; tool poora process khud handle karta hai.
* **Scalability:** Yeh large-scale web applications ke liye khas tor par qeemati hai jahan manual exploration practical nahi hoti.

Asal mein, recursive fuzzing ka matlab hai *work smarter, not harder*. Yeh tumhe web application ki gehrai ko efficiently aur comprehensively probe karne deti hai, aur un potential vulnerabilities ko samne laati hai jo uske chupay konon mein chupi ho sakti hain.

#### Recursive Fuzzing with ffuf

Follow karne ke liye page ke neeche question section se target system start karo, aur apne spawned instance ke `IP:PORT` se `IP:PORT` ke uses replace karo. In fuzzing tasks ke liye hum `/usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt` wordlist use karein ge.

Recursive fuzzing dikhane ke liye `ffuf` use karte hain:

```text
habib392@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -ic -v -u http://IP:PORT/FUZZ -e .html -recursion

```

Output mein yeh branches banti hain:

* `/level1` (`301`) $\rightarrow$ queue mein add hota hai `http://IP:PORT/level1/FUZZ`
* `/level1/index.html` (`200`, Size: `96`)
* `/level1/level2` (`301`) $\rightarrow$ queue mein add hota hai `http://IP:PORT/level1/level2/FUZZ`
* `/level1/level3` (`301`) $\rightarrow$ queue mein add hota hai `http://IP:PORT/level1/level3/FUZZ`
* `/level1/level2/index.html` (`200`, Size: `96`)
* `/level1/level3/index.html` (`200`, Size: `126`)

`-recursion` flag ke add hone par dhyan do. Yeh `ffuf` ko batata hai ke jo bhi directories milein unhein recursively fuzz karo. Misaal ke tor par, agar `ffuf` ko `admin` directory milti hai, to woh automatically `http://localhost/admin/FUZZ` par naya fuzzing process shuru karega. Un fuzzing scenarios mein jahan wordlists mein comments (`#` se shuru hone wali lines) hon, `ffuf` ka `-ic` option bohat kaam aata hai. Is option ko enable karne se `ffuf` fuzzing ke dauran commented lines ko intelligently ignore karta hai, aur unhein valid inputs ke tor par treat hone se rokta hai.

Fuzzing web root (`http://IP:PORT/FUZZ`) se shuru hoti hai. Shuru mein `ffuf` `level1` naam ki directory pehchanta hai, jo `301` (Moved Permanently) response se zahir hota hai. Yeh redirection ka ishara hai aur tool ko is directory ke andar naya fuzzing process shuru karne ke liye kehta hai, jis se search effectively branch out hoti hai.

Jaise hi `ffuf` `level1` ko recursively explore karta hai, usay do mazeed directories milti hain: `level2` aur `level3`. Har ek ko fuzzing queue mein add kiya jata hai, jis se search depth barhti hai. Iske ilawa `level1` ke andar ek `index.html` file bhi discover hoti hai.

Fuzzer apni queue par systematically kaam karta hai, aur `level2` aur `level3` dono mein `index.html` files pehchanta hai. Khas tor par `level3` ke andar wali `index.html` file baqiyon ke muqable mein bare file size ki wajah se alag nazar aati hai.

Mazeed analysis se pata chalta hai ke is file mein flag `HTB{r3curs1v3_fuzz1ng_w1ns}` hai, jo nested directory structure ki kamyab exploration ko zahir karta hai.

#### Be Responsible

Jabke recursive fuzzing ek powerful technique hai, yeh resource-intensive bhi ho sakti hai — khas tor par bari web applications par. Zyada requests target server ko overwhelm kar sakti hain, jis se performance issues aa sakte hain ya security mechanisms trigger ho sakte hain.

In risks ko kam karne ke liye `ffuf` recursive fuzzing process ko fine-tune karne ke options deta hai:

* **`-recursion-depth`:** Yeh flag tumhe recursive exploration ke liye maximum depth set karne deta hai. Misaal ke tor par, `-recursion-depth 2` fuzzing ko do levels deep (starting directory aur uski immediate subdirectories) tak mehdood karta hai.
* **`-rate`:** Tum is se control kar sakte ho ke `ffuf` per second kitni requests bheje, jis se server overload hone se bachta hai.
* **`-timeout`:** Yeh option individual requests ka timeout set karta hai, taake unresponsive targets par fuzzer hang na ho.

```text
habib392@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -ic -u http://IP:PORT/FUZZ -e .html -recursion -recursion-depth 2 -rate 500

```
