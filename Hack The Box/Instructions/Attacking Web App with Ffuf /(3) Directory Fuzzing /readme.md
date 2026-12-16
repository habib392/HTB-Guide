### 1. Ffuf Setup Aur Help (`ffuf -h`)

* PwnBox mein **ffuf** pehle se installed hota hai. Apni machine par lena ho to `sudo apt install ffuf -y` ya GitHub Releases se download kar ke chala saktay hain.


* `ffuf -h` chalane par kaafi options aatay hain, jin mein se is module ke kaam ke ahem flags yeh hain:


* **`-u`**: Target URL.


* **`-w`**: Wordlist file ka path, aur saath optional keyword (`path:KEYWORD`).


* **`-mc`**: Match HTTP status codes (default mein `200,204,301,302,307,401,403` match hotay hain, ya `all` likh kar sab match kar saktay hain).


* **`-fs`**: Match HTTP response size.


* **`-fc`**: Filter HTTP status codes (jo codes output mein nahi chahiye unhein chhaantne ke liye).


* **`-fs` (Filter Options ke under)**: Filter HTTP response size (kisi khaas size ke responses chhaantne ke liye).


* **`-o`**: Output kisi file mein likhne ke liye.





### 2. Directory Fuzzing Kaise Hoti Hai?

* Sab se zaroori do options **`-w`** (wordlist) aur **`-u`** (URL) hain.


* Wordlist ko kisi keyword ke saath jora ja sakta hai taake pata chalay fuzzing kahan karni hai—maslan `-w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ`.


* Phir URL mein jahan directory aani hai wahan **`FUZZ`** likh diya jata hai: `-u http://SERVER_IP:PORT/FUZZ`.


* Poori command run karnay par ffuf hazaron requests chand seconds mein bhejta hai (maslan example mein ~9700 req/sec ki speed par `blog` jaisay hits milay).



### 3. Speed Aur Empty Directory Ka Matlab

* **Threads (`-t`):** Agar kaam tez karna ho to `-t 200` jaisay flags se threads barhaye ja saktay hain. Lekin remote sites par yeh **recommended nahi** kyunke is se server crash ho sakta hai, **Denial of Service (DoS)** ban sakta hai, ya tumhara apna internet connection bhi down ho sakta hai.


* **Empty Page (`200` + khaali page):** Agar kisi hit (maslan `/blog`) ko open karnay par khaali page aaye, to is ka matlab hai ke is directory ka apna koi dedicated index/page nahi hai, lekin humein us tak **access** hai—kyunke humein **404 Not Found** ya **403 Access Denied** nahi mila. Agle section mein is ke andar fuzz kar ke dekha jaye ga ke yeh waqai khaali hai ya is mein hidden files/pages hain.

