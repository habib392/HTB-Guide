### 1. Shuruat Aur Masla

* Module mein directories fuzz karnay ke liye **ffuf** ke bunyadi istemal se shuruat ki ja rahi hai.


* Exercise ka URL kholnay par sirf *"Welcome to HTB Academy"* nazar aata hai—na koi links hain aur na aagay janay ka koi ishara, is liye website ko **fuzz** karna paray ga.



### 2. Fuzzing Kya Hai?

* **Fuzzing** aik testing technique hai jis mein kisi interface ko mukhtalif user inputs bhejay jatay hain taake dekha ja sakay ke woh kaisa react karta hai.


* Maslan: SQL injection ke liye random special characters bhejay jatay hain, aur buffer overflow ke liye lambi strings bhej kar un ki length barhai jaati hai taake pata chalay ke binary kab break hoti hai.


* Web fuzzing mein hum aam taur par **pre-defined wordlists** (pehle se banay alfaaz ki lists) istemal kartay hain taake dekhein ke webserver unhein accept karta hai ya nahi.


* Web servers aam tor par apnay sab links aur domains ki poori directory khud nahi dikhatay (jab tak bohot buri tarah configure na hon), is liye humein mukhtalif paths check karnay partay hain.


* **404 vs 200:** Agar kisi na-mojood page par jaein (maslan `/doesnotexist`), to **404 Page Not Found** milta hai. Lekin agar koi mojood page khulay (maslan `/login`), to login page aata hai aur HTTP status code **200 OK** milta hai.


* Yeh kaam manually karna bohot waqt leta hai, is liye automated tools har second saikron requests bhejtay hain, HTTP status code dekhtay hain, mojood pages nikal letay hain, aur phir hum unhein manually check kartay hain.



### 3. Wordlists Aur SecLists

* Kon se pages mojood hain yeh jan-nay ke liye humein aik aisi **wordlist** chahiye jis mein web directories aur pages ke aam istemal honay walay naam hon—bilkul **Password Dictionary Attack** ki tarah.


* Is se har page to nahi milta (kyunke kuch pages ke naam random ya unique hotay hain), lekin aam tor par zyada tar pages mil jatay hain aur kuch websites par **90% tak success rate** bhi mil sakta hai.


* Har baar khud se wordlist bananay ki zaroorat nahi; **GitHub SecLists** repository mein mukhtalif qisam ki fuzzing ke liye mashहूर wordlists mojood hain (jin mein passwords ki lists bhi hain).


* **PwnBox mein location:** Poori SecLists repo `/opt/useful/SecLists` mein mojood hai. Pages aur directory fuzzing ke liye is section mein **`directory-list-2.3`** istemal ho rahi hai, jo `locate directory-list-2.3-small.txt` se `/opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt` par milti hai.


* **Tip (`-ic` flag):** Is wordlist ke shuru mein copyright comments hotay hain jo wordlist ka hissa ban kar results ko ghalat/bharay kar saktay hain. Ffuf mein un lines ko hatanay ke liye **`-ic`** flag istemal kiya ja sakta hai.


