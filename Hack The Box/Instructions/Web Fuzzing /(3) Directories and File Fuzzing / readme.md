### Directory and File Fuzzing
Web applications mein aksar aisi directories aur files hoti hain jo users ko directly linked ya visible nahi hotin. In chupay hue resources mein sensitive information, backup files, configuration files, ya purane aur vulnerable application versions ho sakte hain. Directory aur file fuzzing ka maqsad in chupay hue assets ko nikalna hai, taake attackers ko mazeed exploitation ke liye potential entry points ya kaam ki info mil sake.
#### Uncovering Hidden Assets
Web applications mein aksar chupay hue resources ka khazana hota hai — directories, files, aur endpoints jo main interface se aasani se nahi milte. In posheeda jagahon mein attackers ke liye kaam ki info ho sakti hai, jaise:
 * **Sensitive data:** Backup files, configuration settings, ya logs jinmein user credentials ya doosri confidential info ho.
 * **Outdated content:** Files ya scripts ke purane versions jo known exploits ke liye vulnerable hon.
 * **Development resources:** Test environments, staging sites, ya administrative panels jinhe aage ke attacks mein use kiya ja sake.
 * **Hidden Functionalities:** Undocumented features ya endpoints jo unexpected vulnerabilities expose kar sakein.
In hidden assets ko dhoondna security researchers aur penetration testers ke liye bohat zaroori hai. Is se web application ke attack surface aur potential vulnerabilities ki gehri samajh milti hai.
#### The Importance of Finding Hidden Assets
In hidden gems ko nikalna bilkul aasaan nahi hota. Har discovery web application ke structure aur functionality ki mukammal tasveer banati hai, jo thorough security assessment ke liye zaroori hai. In hidden areas mein aksar woh mazboot security measures nahi hotay jo public-facing components mein hotay hain, is liye yeh exploitation ke liye prime targets ban jaate hain. In vulnerabilities ko pehle se pehchan kar tum malicious actors se ek qadam aage reh sakte ho.
Agar koi hidden asset foran vulnerability na bhi dikhaye, tab bhi us se milne wali info penetration test ke aaglay marahil mein bohat qeemati sabit ho sakti hai. Ismein underlying technology stack samajhne se le kar sensitive data nikalne tak sab kuch shamil ho sakta hai jo aage ke attacks mein use ho.
**Directory and File fuzzing** in hidden assets ko dhoondne ke sab se effective tareeqon mein se hain. Ismein potential directory aur file names ki list ke zariye web application ko systematically probe kiya jata hai aur valid resources pehchanne ke liye server ke responses analyze kiye jaate hain.
#### Wordlists
Wordlists directory aur file fuzzing ki jaan hain. Yeh woh potential directory aur file names deti hain jinse tumhara chosen tool web application ko probe karega. Effective wordlists hidden assets dhoondne ke chances ko kaafi barha sakti hain.
Wordlists aam tor par mukhtalif sources se banai jaati hain. Ismein aksar common directory aur file names ke liye web scraping, publicly available data breaches ka analysis, aur known vulnerabilities se directory info nikalna shamil hota hai. Phir in wordlists ko achhi tarah curate kiya jata hai — duplicates aur irrelevant entries hata kar — taake fuzzing operations mein maximum efficiency aur effectiveness mile. Maqsad yeh hota hai ke potential directories aur file names ki ek comprehensive list banayi jaye jo web servers par milne ke chances rakhte hon, taake tum hidden assets ke liye target application ko poori tarah probe kar sako.
Jin tools ka humne zikar kiya — ffuf, wfuzz, waghera — unmein built-in wordlists nahi hotin, balke unhein external wordlist files ke saath smoothly kaam karne ke liye banaya gaya hai. Is flexibility se tum pre-existing wordlists use kar sakte ho ya apni khud ki bana sakte ho taake fuzzing efforts specific targets aur scenarios ke mutabiq hon.
Wordlists ke sab se comprehensive aur widely-used collections mein se ek **SecLists** hai. Yeh open-source GitHub project ([https://github.com/danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)) mukhtalif security testing purposes ke liye wordlists ki bohat bari repository deta hai, jismein directory aur file fuzzing bhi shamil hai.
Khas tor par **pwnbox** par seclists folder /usr/share/seclists/ mein hota hai (sab lowercase), jabke doosri distributions repository ke mutabiq SecLists naam rakh sakti hain, is liye agar command na chale to wordlist path double-check karo.
SecLists mein in cheezon ki wordlists hoti hain:
 * Common directory aur file names
 * Backup files
 * Configuration files
 * Vulnerable scripts
 * Aur bohat kuch
**SecLists** se web directories aur files fuzz karne ke liye sab se zyada use hone wali wordlists yeh hain:
 * Discovery/Web-Content/common.txt: Yeh general-purpose wordlist web servers par common directory aur file names ki broad range rakhti hai. Fuzzing shuru karne ke liye yeh excellent starting point hai aur aksar kaam ke results deti hai.
 * Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt: Yeh directory names par focused ek zyada extensive wordlist hai. Jab potential directories mein gehra jaana ho to yeh acha choice hai.
 * Discovery/Web-Content/raft-large-directories.txt: Is wordlist mein mukhtalif sources se jama kiya gaya directory names ka massive collection hai. Thorough fuzzing campaigns ke liye yeh valuable resource hai.
 * Discovery/Web-Content/big.txt: Jaisa ke naam se zahir hai, yeh ek massive wordlist hai jismein directories aur files dono ke names hain. Jab wide net daalna ho aur saare possibilities explore karne hon to yeh kaam aati hai.
#### Actually Fuzzing
Ab jabke tumhe wordlists ka concept samajh aa gaya hai, fuzzing process mein chalte hain. Hum apne target web application par hidden directories aur files nikalne ke liye **ffuf** (ek powerful aur flexible fuzzing tool) use karein ge.
Follow karne ke liye page ke neeche question section se target system start karo, aur apne spawned instance ke IP:PORT se IP:PORT ke uses replace karo.
#### ffuf
Hum is testing tool ke liye ffuf use karein ge. ffuf aam tor par is tarah kaam karta hai:
 1. **Wordlist:** Tum ffuf ko ek wordlist dete ho jismein potential directory ya file names hon.
 2. **URL with FUZZ keyword:** Tum ek URL banate ho jismein FUZZ keyword placeholder ke tor par hota hai jahan wordlist entries insert hongi.
 3. **Requests:** ffuf wordlist ke zariye iterate karta hai, URL mein FUZZ keyword ko har entry se replace karta hai, aur target web server ko HTTP requests bhejta hai.
 4. **Response Analysis:** ffuf server ke responses (status codes, content length, waghera) analyze karta hai aur tumhare criteria ke mutabiq results filter karta hai.
Misaal ke tor par, agar tumhe directories fuzz karni hon to aisa URL use kar sakte ho:
http://localhost/FUZZ
ffuf FUZZ ko tumhari chosen wordlist ke words (jaise admin, backup, uploads waghera) se replace karega aur http://localhost/admin, http://localhost/backup, waghera par requests bhejega.
#### Directory Fuzzing
Pehla step directory fuzzing karna hai, jo web server par hidden directories dhoondne mein madad karta hai. Hum jo ffuf command use karein ge woh yeh hai:
habib392@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt -u http://IP:PORT/FUZZ
 * -w seclists: Jis wordlist ka path use karna hai usay specify karta hai. Is case mein hum medium-sized directory list DirBuster se use kar rahe hain.
 * -u URL: Fuzz karne ke liye base URL specify karta hai. FUZZ keyword placeholder ke tor par kaam karta hai jahan fuzzer wordlist se words insert karega.
Upar wali output dikhati hai ke ffuf ne target web server par adminarea naam ki directory discover ki hai, jaisa ke 301 (Moved Permanently) status code se zahir hai. Yeh mazeed investigation ke liye ek potential entry point ho sakta hai.
#### File Fuzzing
Directory fuzzing ke baad file fuzzing aati hai: folders dhoondne ke baad, file fuzzing un directories ke andar ya web application ke root mein specific files discover karne ke liye aur gehri jaati hai. Web applications mukhtalif file types use karti hain jo content serve karti hain aur alag-alag functions perform karti hain. Kuch common file extensions yeh hain:
 * .php: PHP code wali files (ek mashhoor server-side scripting language).
 * .html: Web pages ka structure aur content define karne wali files.
 * .txt: Plain text files, jo aksar simple info ya logs store karti hain.
 * .bak: Backup files jo errors ya modifications ki surat mein files ke previous versions bachane ke liye banai jaati hain.
 * .js: JavaScript code wali files jo web pages mein interactivity aur dynamic functionality add karti hain.
In common extensions ko common file names ki wordlist ke saath fuzz karne se un files ke milne ke chances barh jaate hain jo ghalati se exposed ya misconfigured hon, jis se info disclosure ya doosri vulnerabilities ho sakti hain.
Misaal ke tor par, agar website PHP use karti hai to config.php.bak jaisi backup file milne se database credentials ya API keys jaisi sensitive info reveal ho sakti hai. Isi tarah, purani ya unused script test.php milne se aisi vulnerabilities expose ho sakti hain jinhe attackers exploit kar sakein.
Hidden files ko specific extensions ke saath search karne ke liye common file names ki wordlist ke saath ffuf use karo:
habib392@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://IP:PORT/adminarea/FUZZ -e .php,.html,.txt,.bak,.js
ffuf output dikhati hai ke isne adminarea directory ke andar do files discover ki hain:
 * admin.html: Yeh file 111 bytes size ki hai aur ismein 2 words aur 2 lines hain. Iska maqsad foran samajh na aaye, lekin mazeed investigation ke liye yeh potential point of interest hai — shayad ismein hidden content ya functionality ho.
 * index.html: Yeh file thori bari (112 bytes) hai aur ismein 6 words aur 2 lines hain. Yeh shayad adminarea directory ka default index page hai.

---

Web Architecture ki behtr understanding ky liye "Hands on Web Security" main Web Architecture main jayein.
