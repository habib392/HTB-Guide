### 1. Extension Fuzzing (Pehle Extension Maloom Karna)

* Pichlay section mein `/blog` to mil gaya tha lekin woh khaali page dikha raha tha aur koi links nahi thay. Is liye ab `/blog` ke andar chhupay pages nikalnay hain, lekin us se pehle yeh pata hona zaroori hai ke site kon si extensions istemal karti hai (maslan `.html`, `.aspx`, `.php`).
* Sirf HTTP response headers se server dekh kar extension andaza lagana (maslan Apache hai to `.php`, IIS hai to `.asp` ya `.aspx`) har waqt practical nahi hota.
* Is ke bajaye `ffuf` mein extensions ki wordlist (`web-extensions.txt`) ke saath `FUZZ` keyword lagaya jata hai.
* Extension fuzz karnay ke liye aam tor par `index.*` ko base liya jata hai kyunke zyada tar websites mein `index` file mojood hoti hai (aur donon cheezein fuzz karni hon to do wordlists aur alag keywords `FUZZ_1.FUZZ_2` bhi use kiye ja saktay hain).
* `web-extensions.txt` mein entries ke saath pehle se dot (`.`) hota hai, is liye URL mein `indexFUZZ` likha jata hai (`index.FUZZ` nahi):
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://SERVER_IP:PORT/blog/indexFUZZ

```


* Output mein `.php` par **Status: 200** aata hai aur `.phps` par **403**, jis se confirm ho jata hai ke target PHP istemal kar raha hai.

### 2. Page Fuzzing (`FUZZ.php`)

* Ab jab `.php` confirm ho gaya, to wahi `directory-list-2.3-small.txt` wordlist use kar ke filename ki jagah `FUZZ` rakha jata hai:
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://SERVER_IP:PORT/blog/FUZZ.php

```


* Scan mein **200** status walay hits aatay hain:
* `index.php` ka size `0` hai, matlab woh khaali page hai.
* Doosra hit (`REDACTED` wali jagah asli page ka naam) non-zero size (`465` bytes) ke saath aata hai, matlab us ke andar content mojood hai, jisay browser ya curl se khol kar check kiya ja sakta hai.



Yeh step-by-step flow bohot kaam ka hai—pehle directory, phir extension (`indexFUZZ`), aur us ke baad `FUZZ.<ext>` se asli files nikalna.
