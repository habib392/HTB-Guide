
### 1. Default Behavior Aur Kyun Kaafi Nahi Hota?

* By default `ffuf` sirf `404 NOT FOUND` ko hata kar baqi codes (`200, 204, 301, 302, 307, 401, 403`) dikhata hai.
* Lekin VHost fuzzing mein aksar har request par `200 OK` aur aik hi size/words/lines aatay hain—is liye status code se kaam nahi chalta aur response ke **size, words, lines, ya regex** se filter karna parta hai.

### 2. Matcher vs. Filter Flags (`ffuf -h`)

* **Matcher Options (sirf woh dikhao jo match karein):**
* `-mc`: HTTP status codes (ya `all`)
* `-ms`: response size
* `-mw`: words count
* `-ml`: lines count
* `-mr`: regular expression


* **Filter Options (jo noise ho usay chhupa do):**
* `-fc`: HTTP status codes / ranges
* `-fs`: response size / ranges
* `-fw`: words count / ranges
* `-fl`: lines count / ranges
* `-fr`: regular expression



### 3. VHost Mein Filter Kyun Zaroori Hai?

* Yahan **matching** (`-ms`) is liye kaam nahi karti ke humein pehle se nahi pata ke asli VHost ka size kya hoga.
* Lekin **noise ka size** humein pata hota hai (example mein `900`, aur tumhare lab run mein `986` tha), is liye `-fs` se usay hata diya jata hai:
```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H 'Host: FUZZ.academy.htb' -fs 900

```


* Is ke baad `admin` (`Status: 200, Size: 0`) jaisa asli hit samne aa jata hai.

### 4. Verification Aur Agla Qadam

* `admin.academy.htb` ko `hosts` file mein add karo (aur restart ke baad port check kar lo).
* Browser mein kholnay par agar empty page aaye aur `admin.academy.htb:PORT/blog/index.php` par `404` aaye, to confirm ho jata hai ke yeh alag VHost hai.
* Ab `admin.academy.htb` par **recursive scan** (jaise `-recursion` ya `-H "Host: admin.academy.htb"` ke saath path fuzzing) chala kar andar ke pages/files nikalne hain.
