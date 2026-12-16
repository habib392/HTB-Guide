### 1. Recursive Fuzzing Kyun Zaroori Hai?

* Abhi tak tum pehle directories dhoond rahay thay aur phir un ke andar ja kar pages fuzz kar rahay thay.
* Agar website mein darjanon directories hon aur har aik ke andar sub-directories aur files hon, to yeh kaam alag alag karna bohot waqt leta hai.
* **Recursive fuzzing** mein jaise hi koi nayi directory milti hai, `ffuf` khud-ba-khud us ke andar aik naya scan shuru kar deta hai jab tak main site aur us ki sub-directories cover na ho jaein.

### 2. Recursive Flags Ka Istemal

* Kuch sites mein bohot gehra tree hota hai (maslan `/login/user/content/uploads/...`), jis se scan bohot lamba khinch sakta hai. Is liye **depth** limit karna behtar hota hai, pehle ooper wali directories dekhi jaein, aur phir dilchasp directories par target kar ke naya scan chalaya jaye.
* Is section ke ahem flags yeh hain:
* **`-recursion`**: Recursive scanning on karnay ke liye.
* **`-recursion-depth 1`**: Gehrai mehdood karnay ke liye. Depth `1` ka matlab sirf main directories aur un ki direct sub-directories fuzz hongi; agar koi aur gehri sub-sub-directory (maslan `/login/user`) nikalti hai to us ke andar pages fuzz nahi honge.
* **`-e .php`**: Recursion ke dauran page extension batane ke liye. Chunkay extensions aam tor par poori site mein aik hi hoti hain (maslan `.php`), is liye yahan `.php` diya ja sakta hai.
* **`-v`**: Verbose output ke liye, taake poora URL nazar aaye aur pata chalay kon si `.php` file kis directory ke neechay hai.



### 3. Recursive Scanning Command Aur Asar

* Command:
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ -recursion -recursion-depth 1 -e .php -v

```


* Output mein jab koi directory milti hai to `ffuf` likhta hai: `[INFO] Adding a new job to the queue: http://SERVER_IP:PORT/forum/FUZZ` aur phir us ke andar ke items aur `.php` files bhi scan karta hai.
* **Trade-off:** `-e .php` laganay se wordlist ka size takreeban dugna ho jata hai (aik baar `.php` ke saath aur aik baar baghair `.php` ke), requests lagbhag **6 guna** tak barh jaati hain, aur scan mein pehle se zyada waqt lagta hai—lekin aik hi command se kaafi saare results mil jatay hain.

Tumhare setup ke hisab se yeh kaam ka tareeqa zaroor hai, lekin recursive scan mein requests aur waqt zyada lagta hai—is liye pehle normal scan se ahem directories nikal kar phir `-recursion-depth 1` aur `-e` ke saath targeted scan chalana zyada samajhdari rehti hai.
