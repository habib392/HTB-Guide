
### Tooling
Is module mein hum web application reconnaissance aur vulnerability assessment ke liye char zabardast tools istemal karein ge. Setup ko aasan banane ke liye hum in sab ko shuru mein hi install kar lein ge.
#### Installing Go, Python and PIPX
In tools ke liye tumhe Go aur Python install chahiye hon ge. Agar pehle se install nahi hain to is tarah install karo:
pipx ek command-line tool hai jo Python applications ki installation aur management ko aasan banata hai. Yeh har application ke liye alag virtual environment banata hai, taake dependencies aapas mein takrayein (conflict) nahi. Iska matlab hai ke tum compatibility issues ki fikar kiye baghair multiple Python applications install aur run kar sakte ho. pipx applications ko upgrade ya uninstall karna bhi aasan banata hai, aur system ko organized aur saaf rakhta hai.
Agar tum Debian-based system (jaise Ubuntu) use kar rahe ho, to APT package manager se Go, Python, aur PIPX install kar sakte ho:
 1. Terminal kholo aur package lists update karo taake newest versions aur dependencies ki latest info mile:
   sudo apt update
 2. Go install karne ke liye yeh command chalao:
   sudo apt install -y golang
 3. Python install karne ke liye yeh command chalao:
   sudo apt install -y python3 python3-pip
 4. pipx install aur configure karne ke liye yeh commands chalao:
   sudo apt install pipx
   pipx ensurepath
   sudo pipx ensurepath --global
 5. Confirm karne ke liye ke Go aur Python sahi install hue hain, unke versions check karo:
   go version
   python3 --version
Agar installation kamyab rahi, to dono Go aur Python ki version info nazar aani chahiye.
#### FFUF
**FFUF** (Fuzz Faster U Fool) Go mein likha gaya ek tez web fuzzer hai. Yeh web applications ke andar directories, files, aur parameters ko jaldi enumerate karne mein bohat acha hai. Iski flexibility, speed, aur aasan istemal isay security professionals aur enthusiasts ka favorite banate hain.
Tum FFUF is command se install kar sakte ho:
go install [github.com/ffuf/ffuf/v2@latest](https://github.com/ffuf/ffuf/v2@latest)
**Use Cases**
 * **Directory and File Enumeration:** Web server par chupi hui directories aur files jaldi pehchanna.
 * **Parameter Discovery:** Web applications ke andar parameters dhoondna aur test karna.
 * **Brute-Force Attack:** Login credentials ya doosri sensitive info dhoondne ke liye brute-force attacks karna.
#### Gobuster
**Gobuster** bhi ek mashhoor web directory aur file fuzzer hai. Yeh apni speed aur sadgi ki wajah se jaana jata hai, is liye beginners aur experienced users dono ke liye acha choice hai.
Tum Gobuster is command se install kar sakte ho:
go install [github.com/OJ/gobuster/v3@latest](https://github.com/OJ/gobuster/v3@latest)
**Use Cases**
 * **Content Discovery:** Hidden web content jaise directories, files, aur virtual hosts jaldi scan aur find karna.
 * **DNS Subdomain Enumeration:** Target domain ke subdomains pehchanna.
 * **WordPress Content Detection:** Khas wordlists se WordPress se juda content dhoondna.
#### FeroxBuster
**FeroxBuster** Rust mein likha gaya ek tez, recursive content discovery tool hai. Isko web applications mein unlinked content ki brute-force discovery ke liye banaya gaya hai, jo hidden directories aur files pehchanne mein bohat kaam aata hai. Yeh ffuf jaise fuzzer se zyada ek "forced browsing" tool hai.
FeroxBuster install karne ke liye yeh command use kar sakte ho:
curl -sL [https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh](https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh) | sudo bash -s $HOME/.local/bin
**Use Cases**
 * **Recursive Scanning:** Nested directories aur files dhoondne ke liye recursive scans karna.
 * **Unlinked Content Discovery:** Aisa content pehchanna jo web application ke andar link nahi hai.
 * **High-Performance Scans:** High-speed content discovery ke liye Rust ki performance ka faida uthana.
#### wfuzz / wenum
**wenum** wfuzz ka ek actively maintained fork hai — jo ek highly versatile aur powerful command-line fuzzing tool hai aur apni flexibility aur customization options ke liye mashhoor hai. Yeh khas tor par parameter fuzzing ke liye acha hai, jis se tum web applications par wide range ki input values test kar sakte ho aur potential vulnerabilities nikal sakte ho.
Agar tum PwnBox ya Kali jaisi penetration testing Linux distribution use kar rahe ho, to wfuzz shayad pehle se pre-installed ho, aur zaroorat pare to foran use kar sakte ho. Lekin is waqt wfuzz install karne mein complications hain, is liye uski jagah wenum use kar sakte ho. Commands interchangeable hain aur same syntax follow karti hain, is liye zaroorat pare to wenum commands mein wfuzz replace kar sakte ho.
Yeh commands pipx (ek tool jo Python applications ko isolated environments mein install aur manage karta hai) use karke wenum install karein gi. Is se clean aur consistent environment rehta hai aur package conflicts ka khatra nahi hota:
pipx install git+[https://github.com/WebFuzzForge/wenum](https://github.com/WebFuzzForge/wenum)
pipx runpip wenum install setuptools
**Use Cases**
 * **Directory and File Enumeration:** Web server par hidden directories aur files jaldi pehchanna.
 * **Parameter Discovery:** Web applications ke andar parameters dhoondna aur test karna.
 * **Brute-Force Attack:** Login credentials ya doosri sensitive info dhoondne ke liye brute-force attacks karna.
