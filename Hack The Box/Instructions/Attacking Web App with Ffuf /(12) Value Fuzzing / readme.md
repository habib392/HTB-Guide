Yeh **Section 12 / 13: Value Fuzzing** hai. Pichlay section mein hum ne id jaisa kaam karnay wala POST parameter nikala tha, aur ab us id ki **sahi value** fuzz karni hai taake flag mil jaye.
### 1. Custom Wordlist Kyun Banani Parti Hai?
 * Har parameter ki value pre-made wordlist mein nahi hoti (jaise usernames ke liye SecLists mil jati hai, lekin numeric IDs ke liye khud banani parti hai).
 * Is lab mein id aik number ho sakta hai (maslan 1 se 1000 ya us se aage).
 * Bash mein 1 se 1000 tak ki file yun banti hai:
   ```bash
   for i in $(seq 1 1000); do echo $i >> ids.txt; done
   
   ```
### 2. Value Fuzzing (ffuf) Kaise Chalti Hai?
 * Command POST fuzzing jaisi hi hoti hai, bas FUZZ ab **parameter name** ki jagah **value** (id=FUZZ) mein hota hai:
   ```bash
   ffuf -w ids.txt:FUZZ \
     -u http://admin.academy.htb:PORT/admin/admin.php \
     -X POST -d 'id=FUZZ' \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -fs xxx
   
   ```
 * -fs xxx se "Invalid id!" (ya default error page) ka size filter kar diya jata hai taake sirf valid id samne aaye.
### 3. Aakhri Step: curl Se Flag Lena
 * Jaise hi ffuf mein koi id hit ho, usay POST request ke zariye curl mein bhej kar flag read kiya jata hai:
   ```bash
   curl http://admin.academy.htb:PORT/admin/admin.php -X POST \
     -d 'id=<FOUND_ID>' \
     -H 'Content-Type: application/x-www-form-urlencoded'
   
   ```
### Windows CMD Note (Tumharay Setup Ke Mutabiq)
 * Agar Windows CMD mein ho to ids.txt bananay ke liye PowerShell mein 1..1000 | Out-File -Encoding ascii ids.txt chala saktay ho, aur ffuf mein -H "Host: admin.academy.htb" + actual live IP:PORT rakhna taake quote/host issue na aaye.

### Full Method From Windows CMD

cd /d C:\wordlists **(Select Directory)**

(for /L %i in (1,1,1000) do @echo %i) > ids.txt

