### Filtering Fuzzing Output

`gobuster`, `ffuf`, aur `wfuzz` jaise web fuzzing tools comprehensive scans karne ke liye banaye gaye hain, aur aksar bohat zyada data generate karte hain. Sab se relevant findings pehchanne ke liye is output ko chhaanna ek mushkil kaam ho sakta hai. Lekin yeh tools powerful filtering mechanisms dete hain jo tumhare analysis ko streamline karte hain aur un results par focus rakhte hain jo sab se zyada ahem hain.

---

### Gobuster

Gobuster chalaye jaane wale module ke hisaab se mukhtalif filtering options deta hai, taake tum specific responses par focus kar sako aur analysis aasan ho. Ek choti si baat yeh hai ke `-s` aur `-b` options sirf `dir` fuzzing mode mein available hain.

| Flag | Description | Example Scenario |
| --- | --- | --- |
| `-s` (include) | Sirf un responses ko shamil karta hai jinke status codes specified hon (comma-separated). | Tum redirects dhoond rahe ho, to `301,302,307` codes filter karte ho. |
| `-b` (exclude) | Un responses ko nikaal deta hai jinke status codes specified hon (comma-separated). | Server bohat saare `404` errors deta hai. `-b 404` se unhein exclude karo. |
| `--exclude-length` | Specific content lengths wale responses nikaal deta hai (comma-separated, ranges support karta hai). | Tumhe `0`-byte ya `404`-byte responses mein dilchaspi nahi, to `--exclude-length 0,404` use karo. |

In filtering options ko strategically combine karke tum Gobuster ki output ko apni zaroorat ke mutabiq dhaal sakte ho aur security assessments ke sab se relevant results par focus kar sakte ho.

```text
# Find directories with status codes 200 or 301, but exclude responses with a size of 0 (empty responses)
habib392@htb[/htb]$ gobuster dir -u http://example.com/ -w wordlist.txt -s 200,301 --exclude-length 0

```

---

### FFUF

FFUF ek highly customizable filtering system deta hai, jo displayed output par precise control deta hai. Is se tum bohat zyada data mein se aasani se chhaant sakte ho aur sab se relevant findings par focus kar sakte ho. FFUF ke filtering options multiple types mein baante gaye hain, aur har type results ko refine karne mein ek khaas maqsad poora karti hai.

| Flag | Description | Example Scenario |
| --- | --- | --- |
| `-mc` (match code) | Sirf un responses ko shamil karta hai jo specified status codes se match karein. Single code, comma-separated codes, ya hyphens se ranges de sakte ho (e.g., `200,204,301, 400-499`). Default behavior `200-299, 301, 302, 307, 401, 403, 405`, aur `500` match karna hai. | Fuzzing ke baad bohat saare `302` (Found) redirects nazar aate hain, lekin tumhe zyada tar `200` (OK) chahiye. Unhein alag karne ke liye `-mc 200` use karo. |
| `-fc` (filter code) | Un responses ko nikaal deta hai jo specified status codes se match karein (`-mc` wala format). `404 Not Found` jaise common error codes hatane ke liye kaam aata hai. | Scan bohat saare `404` errors deta hai. Output se hatane ke liye `-fc 404` use karo. |
| `-fs` (filter size) | Specific size ya sizes ki range wale responses nikaal deta hai. Single size ya hyphen range de sakte ho (e.g., `-fs 0` empty responses ke liye, `-fs 100-200` 100 se 200 bytes ke liye). | Tumhe lagta hai interesting responses 1KB se bare honge. Chote responses nikalne ke liye `-fs 0-1023` use karo. |
| `-ms` (match size) | Sirf un responses ko shamil karta hai jo specific size ya range se match karein (`-fs` wala format). | Tumhe backup file chahiye jiska size bilkul 3456 bytes hai. Dhoondne ke liye `-ms 3456` use karo. |
| `-fw` (filter out number of words in response) | Response mein specified words ki tadaad wale responses nikaal deta hai. | Kisi khaas word count ko filter out kar rahe ho. Us word count ko nikalne ke liye `-fw 219` use karo. |
| `-mw` (match word count) | Sirf un responses ko shamil karta hai jinki body mein specified words ki tadaad ho. | Chote, khaas error messages dhoond rahe ho. 5 se 10 words ke liye `-mw 5-10` use karo. |
| `-fl` (filter line) | Specific lines ki tadaad ya range wale responses nikaal deta hai. Misaal ke tor par, `-fl 5` 5 lines wale responses nikaal dega. | 10-line error messages ka pattern nazar aata hai. Hatane ke liye `-fl 10` use karo. |
| `-ml` (match line count) | Sirf un responses ko shamil karta hai jinki body mein specified lines ki tadaad ho. | Specific format (e.g., 20 lines) wale responses chahiye. Alag karne ke liye `-ml 20` use karo. |
| `-mt` (match time) | Sirf un responses ko shamil karta hai jo specific time-to-first-byte (TTFB) condition poori karein. Unusually slow ya fast responses pehchanne ke liye kaam aata hai. | Specific inputs par app slow respond karti hai. 500ms se zyada TTFB ke liye `-mt >500` use karo. |

Tum multiple filters combine kar sakte ho. Misaal ke tor par:

```text
# Find directories with status code 200, based on the amount of words, and a response size greater than 500 bytes
habib392@htb[/htb]$ ffuf -u http://example.com/FUZZ -w wordlist.txt -mc 200 -fw 427 -ms >500

# Filter out responses with status codes 404, 401, and 302
habib392@htb[/htb]$ ffuf -u http://example.com/FUZZ -w wordlist.txt -fc 404,401,302

# Find backup files with the .bak extension and size between 10KB and 100KB
habib392@htb[/htb]$ ffuf -u http://example.com/FUZZ.bak -w wordlist.txt -fs 0-10239 -ms 10240-102400

# Discover endpoints that take longer than 500ms to respond
habib392@htb[/htb]$ ffuf -u http://example.com/FUZZ -w wordlist.txt -mt >500

```

---

### wenum

`wenum` ek robust filtering system deta hai jo fuzzing ke dauran banne wale bohat zyada data ko manage aur refine karne mein madad karta hai. Tum status codes, response size/character count, word count, line count, aur regular expressions ki buniyad par filter kar sakte ho.

| Flag | Description | Example Scenario |
| --- | --- | --- |
| `--hc` (hide code) | Specified status codes se match hone wale responses nikaal deta hai. | Server ne bohat saare `400 Bad Request` errors diye. Unhein chhupane ke liye `--hc 400` use karo. |
| `--sc` (show code) | Sirf un responses ko shamil karta hai jo specified status codes se match karein. | Sirf `200 OK` chahiye. `--sc 200` use karo. |
| `--hl` (hide length) | Specified content length (lines mein) wale responses nikaal deta hai. | Verbose error messages bohat lines ke saath aate hain. Chhupane ke liye `--hl` aur high value use karo. |
| `--sl` (show length) | Sirf un responses ko shamil karta hai jinki content length (lines mein) specified ho. | Kisi khaas line count ka vulnerability se talluq lagta hai. `--sl` se pinpoint karo. |
| `--hw` (hide word) | Specified words ki tadaad wale responses nikaal deta hai. | Common phrases bohat responses mein aate hain. `--hw` se unhein hatao. |
| `--sw` (show word) | Sirf un responses ko shamil karta hai jinki specified words ki tadaad ho. | Chote error messages dhoond rahe ho. `--sw` aur low value use karo. |
| `--hs` (hide size) | Specified response size (bytes ya characters mein) wale responses nikaal deta hai. | Valid requests par bare files aate hain. `--hs` se chhupa kar chote responses par focus karo. |
| `--ss` (show size) | Sirf un responses ko shamil karta hai jo specific response size se match karein. | Specific file size chahiye. `--ss` se dhoondo. |
| `--hr` (hide regex) | Un responses ko nikaal deta hai jinki body specified regular expression se match kare. | `"Internal Server Error"` wale responses hatane ke liye `--hr "Internal Server Error"` use karo. |
| `--sr` (show regex) | Un responses ko shamil karta hai jinki body specified regular expression se match kare. | `"admin"` string ke liye `--sr "admin"` use karo. |
| `--filter`/`--hard-filter` | General-purpose filter jo regex se responses show/hide karta hai ya post-processing rokta hai. | `--filter "Login"` sirf `"Login"` wale dikhayega, jabke `--hard-filter "Login"` unhein chhupa kar plugins ko process karne se rokega. |

Tum multiple filters combine kar sakte ho. Misaal ke tor par:

```text
# Show only successful requests and redirects:
habib392@htb[/htb]$ wenum -w wordlist.txt --sc 200,301,302 -u https://example.com/FUZZ

# Hide responses with common error codes:
habib392@htb[/htb]$ wenum -w wordlist.txt --hc 404,400,500 -u https://example.com/FUZZ

# Show only short error messages (responses with 5-10 words):
habib392@htb[/htb]$ wenum -w wordlist.txt --sw 5-10 -u https://example.com/FUZZ

# Hide large files and focus on smaller responses:
habib392@htb[/htb]$ wenum -w wordlist.txt --hs 10000 -u https://example.com/FUZZ

# Filter for responses containing specific information:
habib392@htb[/htb]$ wenum -w wordlist.txt --sr "admin\|password" -u https://example.com/FUZZ

```

*(Note: Original text mein second command mein typo `wenu` likha tha, yahan `wenum` darust kar diya hai.)*

---

### Feroxbuster

Feroxbuster ka filtering system powerful aur flexible banaya gaya hai, taake scan ke dauran milne wale results ko fine-tune kiya ja sake. Ismein request aur response dono levels par kaam karne wale filters hain.

| Flag | Description | Example Scenario |
| --- | --- | --- |
| `--dont-scan` (Request) | Specific URLs ya patterns ko scan hone se rokta hai (recursion ke links mein milein tab bhi). | `/uploads` mein sirf images hain, to `--dont-scan /uploads` se exclude karo. |
| `-S`, `--filter-size` | Size (bytes mein) ki buniyad par responses nikaal deta hai. Single size ya comma-separated ranges de sakte ho. | Bohat saare 1KB error pages hain. `-S 1024` use karo. |
| `-X`, `--filter-regex` | Un responses ko nikaal deta hai jinki body ya headers regex se match karein. | `"Access Denied"` hatane ke liye `-X "Access Denied"` use karo. |
| `-W`, `--filter-words` | Specific word count ya range wale responses nikaal deta hai. | Bohat kam words (e.g., error messages) hatane ke liye `-W 0-10` use karo. |
| `-N`, `--filter-lines` | Specific line count ya range wale responses nikaal deta hai. | Lambe, verbose pages hatane ke liye `-N 50-` use karo. |
| `-C`, `--filter-status` | Specific HTTP status codes wale responses nikaal deta hai (denylist ki tarah). | `404` aur `500` dabane ke liye `-C 404,500` use karo. |
| `--filter-similar-to` | Kisi diye gaye webpage se milte-julte responses nikaal deta hai. | Reference page ke mutabiq duplicate pages hatane ke liye `--filter-similar-to error.html` use karo. |
| `-s`, `--status-codes` | Sirf specified status codes wale responses shamil karta hai (allowlist, default: all). | Successful responses ke liye `-s 200,204,301,302` use karo. |

Tum multiple filters combine kar sakte ho. Misaal ke tor par:

```text
# Find directories with status code 200, excluding responses larger than 10KB or containing the word "error"
habib392@htb[/htb]$ feroxbuster --url http://example.com -w wordlist.txt -s 200 -S 10240 -X "error"

```

---

### A Quick Demonstration

Follow karne ke liye page ke neeche question section se target system start karo. Apne spawned instance ke IP address se `IP` replace karke specified vhost apne `hosts` file mein add karo. In fuzzing tasks ke liye hum `/usr/share/seclists/Discovery/Web-Content/common.txt` wordlists use karein ge.

Ab tak module mein tumne dekha hoga ke kuch commands result filtering use kar rahi hain, ya khud fuzzers koi na koi filtering apply kar rahe hain. Misaal ke tor par, `ffuf` se POST fuzzing mein agar hum match code filter hata dein, to `ffuf` default tor par doosre filters ki ek series par chala jayega.

```text
habib392@htb[/htb]$ ffuf -u http://IP:PORT/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -v

```

Upar wali output mein line `:: Matcher : Response status: 200-299,301,302,307,401,403,405,500` batati hai ke by default `ffuf` sirf inhi status codes ko match karta hai. Yeh jaan-boojh kar ki gayi filtering `404 NOT FOUND` responses ke noise ko kam karti hai, taake kaam ke results saaf nazar aayein.

Filter na karne ka nuqsan dikhane ke liye `-mc all` flag se wahi scan chalate hain:

```text
habib392@htb[/htb]$ ffuf -u http://IP:PORT/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt -v -mc all

```

Is ke baad output mein `404` responses (`.cache`, `.bash_history`, `.cvs`, `.git-rewrite`, `.cvsignore`, `.git/HEAD`, waghera) bhar jaate hain, jis se koi kaam ki cheez pehchanna bohat mushkil ho jata hai. Is se saaf pata chalta hai ke fuzzing process ko optimize karne aur meaningful results ko priority dene ke liye sahi filtering techniques kitni zaroori hain.
