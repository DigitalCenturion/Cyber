**Metasploit** არის ყველაზე ცნობილი ღია კოდის ჩარჩო (framework) შეღწევადობის ტესტირებისთვის (penetration testing). მას ავითარებს კომპანია **Rapid7**. უსაფრთხოების სპეციალისტები მას იყენებენ სისტემებში სისუსტეების საპოვნელად და შესამოწმებლად, სანამ ამას ნამდვილი თავდამსხმელი გააკეთებდა.

**რისთვის გამოიყენება:**

- **შეღწევადობის ტესტირება:** ორგანიზაციის ნებართვით მისი ქსელის, სერვერებისა და აპლიკაციების უსაფრთხოების შემოწმება.
- **სისუსტეების დადასტურება:** ამოწმებს, მართლა შეიძლება თუ არა სკანერის ნაპოვნი სისუსტის გამოყენება.
- **Red team სავარჯიშოები:** რეალური შეტევების იმიტაცია, რომ შემოწმდეს, რამდენად კარგად ამჩნევს და პასუხობს დამცველი გუნდი.
- **სწავლება:** კიბერუსაფრთხოების კურსებსა და CTF შეჯიბრებებში ფართოდ გამოიყენება.

**ძირითადი ნაწილები:**

- **Exploits:** კოდი, რომელიც კონკრეტულ სისუსტეს იყენებს მსხვერპლზე უპირატესობის მოსაპოვებლად/(სისტემაში შესაღწევად?)
- **Payloads:** კოდი რომელიც სამიზნე სისტემაზე ეშვება წარმატებული შეღწევის შემდეგ. მაგალითად, **Meterpreter** არის მოწინავე ინტერაქტიული shell.
- **Auxiliary მოდულები:** სკანერები, fuzzer-ები და ინფორმაციის შემგროვებელი ინსტრუმენტები.
- **Post-exploitation მოდულები:** შეღწევის შემდეგ შესასრულებელი მოქმედებები.
- **Encoders:** payload-ის გარდაქმნა.

**ვერსიები:**

- **Metasploit Framework** უფასო ღია კოდის ვერსიაა. ძირითადად მას `msfconsole` ბრძანების ხაზიდან იყენებენ და ის Kali Linux-ში წინასწარ დაყენებულად მოდის.
- **Metasploit Pro** ფასიანი კომერციული ვერსიაა. მას აქვს გრაფიკული ინტერფეისი, ავტომატიზაცია და ანგარიშების შექმნის საშუალება.

The Metasploit Framework is a set of tools that allow information gathering, scanning, exploitation, exploit development, post-exploitation, and more. While the primary usage of the Metasploit Framework focuses on the penetration testing domain, it is also useful for vulnerability research and exploit development.

The main components of the Metasploit Framework can be summarized as follows;

- **msfconsole**: The main command-line interface.
- **Modules**: supporting modules such as exploits, scanners, payloads, etc.
- **Tools**: Stand-alone tools that will help vulnerability research, , or penetration testing.

Metasploit-ის მტავარი კომპონენტი - კონსოლი(`msfconsole` : cmd ინტერფეისი საიდანაც ვიყენებთ დანარჩენ მოდულებს და თულებს).

**Auxiliary** - All supporting module, such as scanners, crawlers and fuzzers
	scaner
	crawler
	fuzzer
	


**Encoders** - Encoders will allow you to encode the exploit and payload in the hope that a signature-based antivirus solution may miss them.
ფუთავს ფეილოუდს ისე რომ მოატყუოს ანტივირუსი

==🟠Signature-based antivirus== and ==🟠security solutions== have a database of known threats. They detect threats by comparing suspicious files to this database and raise an alert if there is a match. Thus encoders can have a limited success rate as antivirus solutions can perform additional checks.

**evasion modules** - მათი დანიშნულებაა ფეილუიდის გამოყნება ==🟠Signature-based antivirus== and ==🟠security solutions== გვერდის ავლით, მათი თავიდან არიდება.

**Exploits**  - Exploits, neatly organized by target system. მთავრი მოწყვლადობები სამიიზნე სისტეების მიხედვით.

**NOPs** (No Operation) Metasploit-ში კიდევ ერთი მოდულების კატეგორიაა (`nop/`). როგორც ტექსტშია აღწერილი, NOP ინსტრუქცია პროცესორს ეუბნება „არაფერი გააკეთო ამ ციკლში“ — Intel x86-ზე ის `0x90` ბაიტით აღინიშნება.

**რისთვის არის საჭირო ექსპლოიტებში:**

**NOP sled (NOP-ების „ციგა“)**  
ეს მათი მთავარი კლასიკური დანიშნულებაა. ბუფერის გადავსების (buffer overflow) შეტევისას თავდამსხმელი ცდილობს პროცესორის მართვა თავის payload-ზე გადაიტანოს. პრობლემა ის არის, რომ ზუსტი მისამართის გამოცნობა, საიდანაც payload იწყება, ყოველთვის რთულია. ამიტომ payload-ის წინ ათავსებენ ბევრ NOP ინსტრუქციას ზედიზედ. თუ პროცესორი ამ „ციგის“ რომელიმე წერტილში მოხვდა, ის უბრალოდ „ჩამოცურდება“ NOP-ებზე (არაფერს აკეთებს, მხოლოდ შემდეგ ინსტრუქციაზე გადადის), სანამ ბოლოს payload-ის დასაწყისამდე მიაღწევს. ეს ზრდის წარმატების შანსს, რადგან ზუსტი მისამართის მაგივრად საკმარისია დაახლოებით მოხვედრა.

**payload-ის ზომის გასწორება (padding)**  
როგორც შენს ტექსტშია — NOP-ებს იყენებენ „შემავსებლად“, რომ payload-მა ყოველთვის ერთი და იგივე, მოსალოდნელი ზომა მიიღოს. ზოგ ექსპლოიტს სჭირდება ბუფერი ზუსტად განსაზღვრული სიგრძის იყოს.

**რატომ არ არის ყოველთვის უბრალოდ `0x90`:**  
აქ არის საინტერესო ნაწილი. თუ NOP sled მთლიანად `\x90\x90\x90...`-ისგან შედგება, ეს ძალიან ადვილად ამოსაცნობი ნიმუშია — ანტივირუსები და IDS/IPS სისტემები სწორედ ასეთ გრძელ ერთგვაროვან მიმდევრობას ეძებენ. ამიტომ Metasploit-ს აქვს ჭკვიანი NOP გენერატორები (მაგ. **`opty2`**), რომლებიც `0x90`-ის ნაცვლად იყენებენ სხვა ინსტრუქციებს, რომლებსაც **იგივე ეფექტი** აქვთ — ანუ პრაქტიკულად არაფერს აკეთებენ და პროცესორის მდგომარეობას არ აფუჭებენ — მაგრამ ბაიტების დონეზე ყოველ ჯერზე განსხვავებულად გამოიყურებიან. ამ ხერხს **polymorphic NOP sled** ჰქვია და ის დეტექციის გაძნელებას ემსახურება.

**Payloads** Metasploit-ის ერთ-ერთი ყველაზე მნიშვნელოვანი ნაწილია. როგორც ტექსტშია — exploit არის ის, რაც სისუსტეს იყენებს „კარის გასაღებად“, ხოლო payload არის ის, რასაც შენ რეალურად აკეთებ ამ გაღებული კარის მიღმა. exploit შესვლის საშუალებას გაძლევს, payload კი განსაზღვრავს, თუ რა მოხდება შემდეგ.
	**Adapters (ადაპტერები) — 
	ადაპტერი არ არის თავისთავადი payload. ის უფრო „შესაფუთი ფენაა“ — იღებს არსებულ single payload-ს და მას **სხვა ფორმატში ახვევს**, ისე რომ payload-ის ფაქტობრივი შიგთავსი უცვლელი რჩება, მაგრამ მისი მიწოდების/გაშვების გზა იცვლება.
	**Singles**(თვითკმარი) -
	ეს არის სრული, თვითკმარი payload. ის მთლიანად შეიცავს ყველაფერს, რაც დავალების შესასრულებლად სჭირდება — მაგალითად, მომხმარებლის დამატება ან ერთი კონკრეტული ბრძანების გაშვება. უპირატესობა: სტაბილურია და დამატებით კავშირს არ საჭიროებს. ნაკლი: ზომით დიდია.
	**Staged (ეტაპობრივი)**  - ეს ორ ნაწილად იყოფა:
- **Stager** — პატარა, მინიმალური კოდი, რომელიც პირველად იგზავნება. მისი ერთადერთი დავალებაა კავშირის დამყარება თავდამსხმელის მანქანასთან.
- **Stage** — ნამდვილი, დიდი payload, რომელსაც stager ამ კავშირით ჩამოტვირთავს და მეხსიერებაში უშვებს.


**როგორ გაიგო სახელით, რომელია:**  
Metasploit-ს აქვს სახელების ლოგიკური სისტემა. `/` ნიშნავს staged-ს, `_` კი single-ს:

- `windows/shell_reverse_tcp` → **single** (ერთიანი)
- `windows/shell/reverse_tcp` → **staged** (ეტაპობრივი)

**მოდულების ნახვა კატეგორიებად**

კონსოლის შიგნით ჩაწერე `show` და კატეგორია:

```
show exploits
show payloads
show auxiliary
show encoders
show nops
show evasion
show post
```

---

**ძებნა — ყველაზე სასარგებლო ხერხი**

`search type:{type_of_module} {`
`search` საშუალებას გაძლევს გაფილტრო:

```
search type:exploit smb
search type:payload meterpreter
search type:encoder x86
search type:nop
search platform:windows type:evasion
```


`search` - შეფვიძლია გამოვიყენოთ შემდეგი პარამეტრებითაც:  CVE numbers, exploit names (eternalblue, heartbleed, etc.), or target system.

```shell-session
msf6 > search ms17-010
msf6 > search etrnalblue
```



---


**გამოსაყენებლად მოდულის არჩევა** 

`use` {module_path}/{number_front_of_module_in_search_result}

255  exploit/windows/smb/timbuktu_plughntcommand_bof

## show options

`show options` გიჩვენებს **იმ პარამეტრების სიას, რომლებიც არჩეულ მოდულს მუშაობისთვის სჭირდება** — ანუ რა უნდა დააყენო, სანამ მას გაუშვებ.

როცა მოდულს ირჩევ (`use ...`), თითქმის ყველა მათგანს აქვს თავისი „პარამეტრები“ (options) — მაგალითად, სამიზნის მისამართი, პორტი, payload-ის დეტალები და ა.შ. `show options` სწორედ ამ ველების ცხრილს გამოიტანს.

**ცხრილის სვეტები:**

- **Name** — პარამეტრის სახელი (მაგ. `RHOSTS`, `RPORT`, `LHOST`).
- **Current Setting** — ამჟამინდელი მნიშვნელობა (ზოგს წინასწარ დაყენებული ნაგულისხმევი აქვს, ზოგი ცარიელია).
- **Required** — `yes` ან `no`. თუ `yes` წერია და ველი ცარიელია, მოდული არ გაეშვება, სანამ არ შეავსებ.
- **Description** — მოკლე ახსნა, რას ნიშნავს ეს პარამეტრი.

**ყველაზე გავრცელებული პარამეტრები:**

- **RHOSTS** — _remote host_, ანუ **სამიზნის** IP მისამართი (ან რამდენიმე მისამართი).
- **RPORT** — _remote port_, სამიზნის პორტი (ხშირად ნაგულისხმევად შევსებული, მაგ. 445 ან 80).
- **LHOST** — _local host_, ანუ **შენი** მანქანის მისამართი, სადაც reverse კავშირი უნდა დაბრუნდეს.
- **LPORT** — _local port_, შენი მოსასმენი პორტი.

(სიმარტივისთვის: `R` = remote/სამიზნე, `L` = local/შენ.)

**როგორ ივსება:**

პარამეტრის დასაყენებლად `set` ბრძანებას იყენებ:

```
set RHOSTS 10.10.10.5
set LHOST 10.8.1.2
```

შემდეგ ისევ `show options` გაუშვებ და ნახავ, რომ „Current Setting“ განახლდა.

**სასარგებლო დამატება:**

`show options` აჩვენებს არა მხოლოდ exploit-ის, არამედ არჩეული **payload-ის** პარამეტრებსაც ერთ სიაში (ცალკე სათაურით „Payload options“). ასევე არსებობს:

```
show advanced
```

რომელიც უფრო დეტალურ, იშვიათად შესაცვლელ პარამეტრებს გიჩვენებს.

პრაქტიკული ლოგshow options გიჩვენებს იმ პარამეტრების სიას, რომლებიც არჩეულ მოდულს მუშაობისთვის სჭირდება — ანუ რა უნდა დააყენო, სანამ მას გაუშვებ.

როცა მოდულს ირჩევ (use ...), თითქმის ყველა მათგანს აქვს თავისი „პარამეტრები“ (options) — მაგალითად, სამიზნის მისამართი, პორტი, payload-ის დეტალები და ა.შ. show options სწორედ ამ ველების ცხრილს გამოიტანს.

ცხრილის სვეტები:

Name — პარამეტრის სახელი (მაგ. RHOSTS, RPORT, LHOST).
Current Setting — ამჟამინდელი მნიშვნელობა (ზოგს წინასწარ დაყენებული ნაგულისხმევი აქვს, ზოგი ცარიელია).
Required — yes ან no. თუ yes წერია და ველი ცარიელია, მოდული არ გაეშვება, სანამ არ შეავსებ.
Description — მოკლე ახსნა, რას ნიშნავს ეს პარამეტრი.

ყველაზე გავრცელებული პარამეტრები:

RHOSTS — remote host, ანუ სამიზნის IP მისამართი (ან რამდენიმე მისამართი).
RPORT — remote port, სამიზნის პორტი (ხშირად ნაგულისხმევად შევსებული, მაგ. 445 ან 80).
LHOST — local host, ანუ შენი მანქანის მისამართი, სადაც reverse კავშირი უნდა დაბრუნდეს.
LPORT — local port, შენი მოსასმენი პორტი სადაც რევერს კავშირს მოვუსმენთ
**SESSION:** Each connection established to the target system using Metasploit will have a session ID. You will use this with post-exploitation modules that will connect to the target system using an existing connection.

(სიმარტივისთვის: R = remote/სამიზნე, L = local/შენ.)

როგორ ივსება:
 
`set {PARAMETER_NAME} {VALUE}`

პარამეტრის დასაყენებლად set ბრძანებას იყენებ:

set RHOSTS 10.10.10.5
set LHOST 10.8.1.2

შემდეგ ისევ show options გაუშვებ და ნახავ, რომ „Current Setting“ განახლდა.

სასარგებლო დამატება:

show options აჩვენებს არა მხოლოდ exploit-ის, არამედ არჩეული payload-ის პარამეტრებსაც ერთ სიაში (ცალკე სათაურით „Payload options“). ასევე არსებობს:

show advanced

რომელიც უფრო დეტალურ, იშვიათად შესაცვლელ პარამეტრებს გიჩვენებს.

პრაქტიკული ლოგიკა ასეთია: use → show options → set (საჭირო ველები) → ისევ show options (შესამოწმებლად) → run ან exploit.იკა ასეთია: `use` → `show options` → `set` (საჭირო ველები) → ისევ `show options` (შესამოწმებლად) → `run` ან `exploit`.

Msfconsole-ის მართვა კონტექსტზეა დამოკიდებული; ეს ნიშნავს, რომ თუ პარამეტრები გლობალურ ცვლადებად არ არის განსაზღვრული, მათი მნიშვნელობები დაიკარგება, როგორც კი შეცვლით მოდულს, რომლის გამოყენებასაც აპირებდით.

RHOST-ში შეგვიძლია მივუთითოთ როგორც ერთი კონკრეტული ip, ისე ip-ების სია  ან ქსელის მისამართით აიპების დიაპაზონი

`unset all` - წაუშლის მნიშვნელობებს ყველა შვენს მიერ დაყენებულს პარამეტრებს.
`unset {parameter_name}` კონკრეტულ პარამეტრისთვის.

`setg`(set global) აყენებს პარამეტრის მნიშვნელობას ყველა მოდულისთვის და როცა მოდულს შევცვლით იქ ამ პარამეტრს იგივე მნიშვნელობა ექნება სანამ 
The `setg` command sets a global value that will be used until you exit Metasploit or clear it using the `unsetg` command.

## info



`info` - ინფორმაცია არჩეულ მოდულზე(მოც კონტექტზე).

Further information on any module can be obtained by typing the `info` command within its context.

The info command

           `msf6 exploit(windows/smb/ms17_010_eternalblue) > info`

you can use the `info` command followed by the module’s path from the msfconsole prompt (e.g. `info exploit/windows/smb/ms17_010_eternalblue`). Info is not a help menu; it will display detailed information on the module such as its author, relevant sources, etc.


![[Pasted image 20261214121911.png]]

Ranking-ით შეგვიძლია განვსაზღვროთ რა დროს რომელი exploit გამოგვადგება

## მოდულის გაშვება

`exploit` ბრძანება გამოიყენება მოდულის გასაშვებად. შეგვიძლია გავუშვათ პარამეტრების გარეშე.

`exploit -z`  - ხსნის სესიას და გადაყავს ბექგრაუნდში გახსნისტანავე.

`check` - ზოგიერთი მოდული მხარს უჭერს შემოწმების check ოფციას. ეს საშუალებას იძლევა, შემოწმდეს, არის თუ არა სამიზნე სისტემა მოწყვლადი, თავად სისტემის ექსპლოიტის გამოყენების გარეშე.


## სესია

მოწყვლადობის წარმატებით გამოყენების შემდეგ იქმნება სესია. ეს არის საკომუნიკაციო არხი, რომელიც მყარდება სამიზნე სისტემასა და Metasploit-ს შორის.

``background`` გადაყავს სესის პრომპტი ბექრაუნდში(იგივეს აკეთებს `ctrl+z`).

`sessions` - ვიყენებთ ნებისმიერ კონტექსტში და msfconsole-ში და გვაჩვენებს მიმდინარე სესიებს.

`sessions -i {session_number}` - სასურველ სესიაზე ზემოქმედება

```shell-session
msf6 > sessions -i 2
[*] Starting interaction with 2...
```

