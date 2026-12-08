Script started on 2026-12-08 02:48:42+00:00 [TERM="xterm" TTY="/dev/pts/0" COLUMNS="105" LINES="45"]
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mcat START-HERE.md[27m
[7mcat final-exam.md[27m
[7msha256sum MHS-F26-N4Y8D5T2.zip[27m[A[Aek15-final$ cat START-HERE.md
cat final-exam.md
sha256sum MHS-F26-N4Y8D5T2.zip
[?2004l# Maplewood SOC Analyst Final Examination
Exam ID: MHS-F26-N4Y8D5T2

Use CyLab Webshell to inspect the supplied synthetic evidence only. Do not execute ELF samples or memory bytes. No external targets. Use your assigned package only. Submit final-exam.md and terminal-evidence.md in final-exam/ in your private GitHub portfolio. No prose, reports or screenshots. Record actual commands and output. Do not include credentials.

Extract the ZIP in your webshell using an instructor-approved transfer method. Run commands from the extracted folder. If available, start `script -q terminal-evidence.md` before working and type `exit` when finished; otherwise copy commands and raw output into terminal-evidence.md.

## Week 08 Web traffic
Inspect evidence/http.txt using grep or other shell text tools.

- `08.status`: Status code of the response containing Set-Cookie
- `08.cookie`: Cookie name
- `08.token`: Cookie value
- `08.redirect`: Location header value
- `08.missing`: Missing cookie attribute from Secure, HttpOnly, SameSite

## Week 09 SQL evidence
Inspect evidence/access.log; decode URL parameters using Python urllib.parse.

- `09.event`: Event ID containing UNION injection
- `09.input`: Decoded last_name value for that event
- `09.source`: Source IP of that event
- `09.tautology`: Event ID containing a tautology
- `09.normal`: Event ID containing ordinary input

## Week 10 Binary inspection
Inspect evidence/monitor.elf using file, readelf, strings, xxd and sha256sum. Static only.

- `10.magic`: First four bytes in lowercase hex without spaces
- `10.entry`: ELF entry point in hexadecimal as printed by readelf
- `10.machine`: Machine field exactly as printed by readelf
- `10.marker`: Printable string beginning MHS-BIN-
- `10.hash`: First eight lowercase characters of SHA-256

## Week 11 Memory evidence
Inspect evidence/memory-layout.txt and evidence/memory.hex using Python bytes and struct.

- `11.boundary`: First offset outside buffer in decimal
- `11.return`: Saved return address decoded as lowercase hex with 0x prefix
- `11.nops`: Number of consecutive 0x90 bytes starting at buffer offset zero
- `11.outside`: Number of captured bytes outside buffer
- `11.marker`: ASCII marker in final eight bytes

## Week 12 Reverse engineering
Inspect evidence/pharma.elf using strings, xxd, base64 and sha256sum. Static only.

- `12.magic`: First four bytes in lowercase hex without spaces
- `12.network`: Embedded HTTPS URL
- `12.path`: Embedded /tmp/ path
- `12.decoded`: Decoded base64 content following ENC:
- `12.hash`: First eight lowercase characters of SHA-256

## Week 13 Ledger evidence
Inspect evidence/wallet_history.csv and evidence/ledger-tip.txt using shell or Python CSV tools. Ledger is synthetic.

- `13.hash`: First eight lowercase characters of ledger SHA-256
- `13.total`: Total incoming amount in satoshis
- `13.unmatched`: Receipt ID with no onward transfer referencing it
- `13.confirmations`: Confirmations for unmatched receipt at supplied tip
- `13.fee`: Fee in satoshis of the first onward transfer

# Final exam

Exam ID: MHS-F26-N4Y8D5T2

## 08 Web traffic
08.status:
08.cookie:
08.token:
08.redirect:
08.missing:

## 09 SQL evidence
09.event:
09.input:
09.source:
09.tautology:
09.normal:

## 10 Binary inspection
10.magic:
10.entry:
10.machine:
10.marker:
10.hash:

## 11 Memory evidence
11.boundary:
11.return:
11.nops:
11.outside:
11.marker:

## 12 Reverse engineering
12.magic:
12.network:
12.path:
12.decoded:
12.hash:

## 13 Ledger evidence
13.hash:
13.total:
13.unmatched:
13.confirmations:
13.fee:
05ac4eff742349ea546a2235eddb1489a2cd7dead3091986d1a65cb4c1e7a473  MHS-F26-N4Y8D5T2.zip
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mcat evidence/http.txt[27mcat evidence/http.txt
[?2004lGET /portal HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 200 OK
Content-Type: text/html

POST /login HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 302 Found
Location: /portal/n4y8d5t2
Set-Cookie: MHS_N4Y8=86a0d9daa2a01f8f1363ce70; HttpOnly; SameSite=Lax
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mcat evidence/access.log[27mcat evidence/access.log
[?2004l399684 192.0.2.139 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C4200%2CNULL%20-- HTTP/1.1
970039 192.0.2.76 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
256414 192.0.2.253 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
194307 192.0.2.21 GET /appointments?last_name=Smith HTTP/1.1
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mcat evidence/access.log[27mcat evidence/access.log
[?2004l399684 192.0.2.139 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C4200%2CNULL%20-- HTTP/1.1
970039 192.0.2.76 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
256414 192.0.2.253 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
194307 192.0.2.21 GET /appointments?last_name=Smith HTTP/1.1
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ ^C[?2004l[?2004h[?2004l
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mpython3 - <<'PY'[27m
[7mfrom urllib.parse import urlparse, parse_qs[27m

[7mwith open("evidence/access.log") as f:[27m
[7m    for line in f:[27m
[7m        parts = line.split()[27m
[7m        event = parts[0][27m
[7m        source = parts[1][27m
[7m        url = parts[3][27m
[7m        value = parse_qs(urlparse(url).query)["last_name"][0][27m
[7m        print(f"Event: {event} | Source: {source} | Input: {value}")[27m
[7mPY[27m[A[A[A[A[A[A[A[A[A[A[Aarker3-academy@webshell:~/week15-final$ python3 - <<'PY'
from urllib.parse import urlparse, parse_qs

with open("evidence/access.log") as f:
    for line in f:
        parts = line.split()
        event = parts[0]
        source = parts[1]
        url = parts[3]
        value = parse_qs(urlparse(url).query)["last_name"][0]
        print(f"Event: {event} | Source: {source} | Input: {value}")
PY
[?2004lEvent: 399684 | Source: 192.0.2.139 | Input: ' UNION SELECT NULL,4200,NULL --
Event: 970039 | Source: 192.0.2.76 | Input: Jones' --
Event: 256414 | Source: 192.0.2.253 | Input: ' OR '1'='1
Event: 194307 | Source: 192.0.2.21 | Input: Smith
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mfile evidence/monitor.elf[27m
[7mreadelf -h evidence/monitor.elf[27m
[7mstrings evidence/monitor.elf | grep 'MHS-BIN-'[27m
[7mxxd -p -l 4 evidence/monitor.elf[27m
[7msha256sum evidence/monitor.elf[27m[A[A[A[Aek15-final$ file evidence/monitor.elf
readelf -h evidence/monitor.elf
strings evidence/monitor.elf | grep 'MHS-BIN-'
xxd -p -l 4 evidence/monitor.elf
sha256sum evidence/monitor.elf
[?2004levidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=5ecd23f3784926cc7140c64800b7e58516a883ab, for GNU/Linux 3.2.0, not stripped
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[01;31m[KMHS-BIN-[m[Kc9e1a819f2eacd18
7f454c46
aba72de890696d43c059cbee33147b27a5cba505c623ce998ae2dc503e846900  evidence/monitor.elf
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mcat evidence/memory-layout.txt[27mcat evidence/memory-layout.txt
[?2004lBuffer starts at offset 0, capacity 80 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mcat evidence/memory.hex[27mcat evidence/memory.hex
[?2004l90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 0b 6b 2c 1e 31 34 34 35 32 30 39 62
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mpython3 - <<'PY'[27m
[7mimport struct[27m

[7mwith open("evidence/memory.hex") as f:[27m
[7m    data = bytes.fromhex(f.read())[27m

[7mboundary = 80[27m
[7mreturn_address = struct.unpack_from("<I", data, 84)[0][27m

[7mnops = 0[27m
[7mfor byte in data:[27m
[7m    if byte != 0x90:[27m
[7m        break[27m
[7m    nops += 1[27m

[7mprint("11.boundary:", boundary)[27m
[7mprint("11.return:", hex(return_address))[27m
[7mprint("11.nops:", nops)[27m
[7mprint("11.outside:", len(data) - boundary)[27m
[7mprint("11.marker:", data[-8:].decode("ascii"))[27m
[7mPY[27m[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[Aarker3-academy@webshell:~/week15-final$ python3 - <<'PY'
import struct

with open("evidence/memory.hex") as f:
    data = bytes.fromhex(f.read())

boundary = 80
return_address = struct.unpack_from("<I", data, 84)[0]

nops = 0
for byte in data:
    if byte != 0x90:
        break
    nops += 1

print("11.boundary:", boundary)
print("11.return:", hex(return_address))
print("11.nops:", nops)
print("11.outside:", len(data) - boundary)
print("11.marker:", data[-8:].decode("ascii"))
PY
[?2004l11.boundary: 80
11.return: 0x1e2c6b0b
11.nops: 15
11.outside: 16
11.marker: 1445209b
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mxxd -p -l 4 evidence/pharma.elf[27m
[7mstrings evidence/pharma.elf | grep 'https://'[27m
[7mstrings evidence/pharma.elf | grep '/tmp/'[27m
[7mstrings evidence/pharma.elf | grep 'ENC:'[27m
[7msha256sum evidence/pharma.elf[27m[A[A[A[Aeek15-final$ xxd -p -l 4 evidence/pharma.elf
strings evidence/pharma.elf | grep 'https://'
strings evidence/pharma.elf | grep '/tmp/'
strings evidence/pharma.elf | grep 'ENC:'
sha256sum evidence/pharma.elf
[?2004l7f454c46
[01;31m[Khttps://[m[Knode-n4y8d5t2.example.invalid/update
[01;31m[K/tmp/[m[K.n4y8d5t2.pid
[01;31m[KENC:[m[KTUhTLVJFVi1kMzJmMGRkYzk5OGEzYjY1
905cf2894eab1a2ca9ce9a8e3b6ae851b4649ee40a7b560b563197ea8a06df4d  evidence/pharma.elf
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mstrings evidence/pharma.elf | grep '^ENC:' | cut -d ':' -f 2- |[27m[7m [27m[7m base64 -d[27m
[7mecho[27m[A[Aker3-academy@webshell:~/week15-final$ strings evidence/pharma.elf | grep '^ENC:' | cut -d ':' -f 2- | base64 -d
echo
[?2004lMHS-REV-d32f0ddc998a3b65
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mcat evidence/wallet_history.csv[27m
[7mcat evidence/ledger-tip.txt[27m
[7msha256sum evidence/wallet_history.csv[27m[A[Anal$ cat evidence/wallet_history.csv
cat evidence/ledger-tip.txt
sha256sum evidence/wallet_history.csv
[?2004lid,type,amount_sats,height,receipt_ref,fee_sats
RN4Y81,receipt,66425,900890,,0
RN4Y82,receipt,39014,900891,,0
RN4Y83,receipt,44548,900892,,0
TN4Y81,transfer,65983,900895,RN4Y81,442
TN4Y82,transfer,38814,900896,RN4Y82,200
900900
95d29afc264c97daea65e4eba239ecd6132f0bb2b4fea6217495534717dafb25  evidence/wallet_history.csv
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mpython3 - <<'PY'[27m
[7mimport csv[27m
[7mimport hashlib[27m

[7mwith open("evidence/wallet_history.csv") as f:[27m
[7m    rows = list(csv.DictReader(f))[27m

[7mreceipts = [r for r in rows if r["type"] == "receipt"][27m
[7mtransfers = [r for r in rows if r["type"] == "transfer"][27m

[7mtotal = sum(int(r["amount_sats"]) for r in receipts)[27m
[7mreferences = {r["receipt_ref"] for r in transfers}[27m
[7munmatched = next(r for r in receipts if r["id"] not in references)[27m

[7mwith open("evidence/ledger-tip.txt") as f:[27m
[7m    tip = int(f.read().strip())[27m

[7mwith open("evidence/wallet_history.csv", "rb") as f:[27m
[7m    ledger_hash = hashlib.sha256(f.read()).hexdigest()[:8][27m

[7mprint("13.hash:", ledger_hash)[27m
[7mprint("13.total:", total)[27m
[7mprint("13.unmatched:", unmatched["id"])[27m
[7mprint("13.confirmations:", tip - int(unmatched["height"]) + 1)[27m
[7mprint("13.fee:", transfers[0]["fee_sats"])[27m
[7mPY[27m[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[Aarker3-academy@webshell:~/week15-final$ python3 - <<'PY'
import csv
import hashlib

with open("evidence/wallet_history.csv") as f:
    rows = list(csv.DictReader(f))

receipts = [r for r in rows if r["type"] == "receipt"]
transfers = [r for r in rows if r["type"] == "transfer"]

total = sum(int(r["amount_sats"]) for r in receipts)
references = {r["receipt_ref"] for r in transfers}
unmatched = next(r for r in receipts if r["id"] not in references)

with open("evidence/ledger-tip.txt") as f:
    tip = int(f.read().strip())

with open("evidence/wallet_history.csv", "rb") as f:
    ledger_hash = hashlib.sha256(f.read()).hexdigest()[:8]

print("13.hash:", ledger_hash)
print("13.total:", total)
print("13.unmatched:", unmatched["id"])
print("13.confirmations:", tip - int(unmatched["height"]) + 1)
print("13.fee:", transfers[0]["fee_sats"])
PY
[?2004l13.hash: 95d29afc
13.total: 149987
13.unmatched: RN4Y83
13.confirmations: 9
13.fee: 442
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[H[2J]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ cat > final-exam.md <<'EOF'
# Final exam

[7mExam ID: MHS-F26-N4Y8D5T2[27m

[7m## 08 Web traffic[27m
[7m08.status: 302[27m
[7m08.cookie: MHS_N4Y8[27m
[7m08.token: 86a0d9daa2a01f8f1363ce70[27m
[7m08.redirect: /portal/n4y8d5t2[27m
[7m08.missing: Secure[27m

[7m## 09 SQL evidence[27m
[7m09.event: 399684[27m
[7m09.input: ' UNION SELECT NULL,4200,NULL --[27m
[7m09.source: 192.0.2.139[27m
[7m09.tautology: 256414[27m
[7m09.normal: 194307[27m

[7m## 10 Binary inspection[27m
[7m10.magic: 7f454c46[27m
[7m10.entry: 0x401020[27m
[7m10.machine: Advanced Micro Devices X86-64[27m
[7m10.marker: MHS-BIN-c9e1a819f2eacd18[27m
[7m10.hash: aba72de8[27m

[7m## 11 Memory evidence[27m
[7m11.boundary: 80[27m
[7m11.return: 0x1e2c6b0b[27m
[7m11.nops: 15[27m
[7m11.outside: 16[27m
[7m11.marker: 1445209b[27m

[7m## 12 Reverse engineering[27m
[7m12.magic: 7f454c46[27m
[7m12.network: https://node-n4y8d5t2.example.invalid/update[27m
[7m12.path: /tmp/.n4y8d5t2.pid[27m
[7m12.decoded: MHS-REV-d32f0ddc998a3b65[27m
[7m12.hash: 905cf289[27m

[7m## 13 Ledger evidence[27m
[7m13.hash: 95d29afc[27m
[7m13.total: 149987[27m
[7m13.unmatched: RN4Y83[27m
[7m13.confirmations: 9[27m
[7m13.fee: 442[27m
[7mEOF[27m[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[A[AExam ID: MHS-F26-N4Y8D5T2

## 08 Web traffic
08.status: 302
08.cookie: MHS_N4Y8
08.token: 86a0d9daa2a01f8f1363ce70
08.redirect: /portal/n4y8d5t2
08.missing: Secure

## 09 SQL evidence
09.event: 399684
09.input: ' UNION SELECT NULL,4200,NULL --
09.source: 192.0.2.139
09.tautology: 256414
09.normal: 194307

## 10 Binary inspection
10.magic: 7f454c46
10.entry: 0x401020
10.machine: Advanced Micro Devices X86-64
10.marker: MHS-BIN-c9e1a819f2eacd18
10.hash: aba72de8

## 11 Memory evidence
11.boundary: 80
11.return: 0x1e2c6b0b
11.nops: 15
11.outside: 16
11.marker: 1445209b

## 12 Reverse engineering
12.magic: 7f454c46
12.network: https://node-n4y8d5t2.example.invalid/update
12.path: /tmp/.n4y8d5t2.pid
12.decoded: MHS-REV-d32f0ddc998a3b65
12.hash: 905cf289

## 13 Ledger evidence
13.hash: 95d29afc
13.total: 149987
13.unmatched: RN4Y83
13.confirmations: 9
13.fee: 442
EOF
[?2004l[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [K[7mcat final-exam.md[27mcat final-exam.md
[?2004l# Final exam

Exam ID: MHS-F26-N4Y8D5T2

## 08 Web traffic
08.status: 302
08.cookie: MHS_N4Y8
08.token: 86a0d9daa2a01f8f1363ce70
08.redirect: /portal/n4y8d5t2
08.missing: Secure

## 09 SQL evidence
09.event: 399684
09.input: ' UNION SELECT NULL,4200,NULL --
09.source: 192.0.2.139
09.tautology: 256414
09.normal: 194307

## 10 Binary inspection
10.magic: 7f454c46
10.entry: 0x401020
10.machine: Advanced Micro Devices X86-64
10.marker: MHS-BIN-c9e1a819f2eacd18
10.hash: aba72de8

## 11 Memory evidence
11.boundary: 80
11.return: 0x1e2c6b0b
11.nops: 15
11.outside: 16
11.marker: 1445209b

## 12 Reverse engineering
12.magic: 7f454c46
12.network: https://node-n4y8d5t2.example.invalid/update
12.path: /tmp/.n4y8d5t2.pid
12.decoded: MHS-REV-d32f0ddc998a3b65
12.hash: 905cf289

## 13 Ledger evidence
13.hash: 95d29afc
13.total: 149987
13.unmatched: RN4Y83
13.confirmations: 9
13.fee: 442
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mgrep -cE '^[0-9]{2}\.[a-z]+: .+' final-exam.md[27mgrep -cE '^[0-9]{2}\.[a-z]+: .+' final-exam.md
[?2004l30
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ ^C[?2004l[?2004h[?2004l
[?2004h]0;pparker3-academy@webshell: ~/week15-finalpparker3-academy@webshell:~/week15-final$ [7mexit[27mexit
[?2004lexit

Script done on 2026-12-08 03:03:18+00:00 [COMMAND_EXIT_CODE="130"]
