# 🔄 PBKDF2
## Password-Based Key Derivation Function 2

---

- ***Problem:*** *Eine Hashfunction + Salt ist zu unsicher (1x HMAC)*
- ***Ansatz:*** *Loop speist jew. nächste Hashfunction mit jew. vorherigem Hash + Salt (Salted Rehashing)*
- ***Zweck:*** *Brute-Force Attacks auf unbekannte Inputs werden ineffizient*
- ***Deterministisch:*** *Besitzer kennt Input und braucht nur einen Versuch (effizient)*

---

<h3><details><summary>&nbsp;<b>💡 Einfache Analogie</b></summary><h6>

***Sinnbildliche Einführung in grundlegende Prinzipien***
```
Du hast Deinen Schlüssel für Dein Traumhaus
Aber jmd. könnte versuchen Schlüssel nachzumachen
```
```
Du willst ein komplexeres Schlüsselmuster schneiden lassen:
  - Das kostet Geld und Zeit
  - Und Du hast auch Ersatzschlüssel
```
```
Dein Schlüsselmacher hat Gerät, das aus jedem Muster:
  - Einzigartiges neues Muster berechnen & schneiden kann
  - Sodass man NUR mit Basismuster an neues Muster bekommt (Hash)
  - Ersatzschlüssel kannst Du also auch später umschneiden 
```
```
Das ist Dir noch nicht sicher genug, denn:
  - Wer den Basisschlüssel nachmacht kann ja auch zum Schlüsselmacher
  - Also willst Du den neuen Schlüssel nochmal umschneiden lassen
  - Und dann noch sehr viele weitere Male umschneiden lassen
  - Das ist dann EINMAL teuer und dauert auch länger
```
```
Wer aber dann versucht den Schlüssel nachzumachen:
  - Müsste genau so oft zum Schlüsselmacher
  - Und AUCH für ALLE FALSCHEN Schlüssel die er versucht
  - Das wäre extrem teuer und würde evtl. Jahre dauern
```
```
Aber Technologie entwickelt sich rasend schnell:
  - Evtl. hat Dieb bald eigenes effizienteres Gerät
  - So wäre Dein Schlüssel in Zukunft nicht mehr sicher
```
```
Du kannst beim Schlüsselmacher ein Passwort eingeben (Salt):
  - Passwort fließt in Berechnung des neuen Musters (HMAC)
  - Dieb bräuchte nun Basisschlüssel, Passwort & High Tech Gerät
```
</h6></details></h3>
<h3><details><summary>&nbsp;<b>📺 Videos</b></summary><h6>

- &nbsp; [(02:56) Quick Dive - explained by AI (EN)](https://www.youtube.com/watch?v=RnWM1xtfb7M)
- &nbsp; [(03:58) Warum PBKDF funktioniert - explained by AI (EN)](https://www.youtube.com/watch?v=diyKJe9zuLQ)
- &nbsp; [(04:29) Quick Dive: Brute Force, Rainbow Tables, Salt & Pepper (EN)](https://www.youtube.com/watch?v=--tnZMuoK3E)
- &nbsp; [(10:53) Mehr Details & Grafiken (EN)](https://www.youtube.com/watch?v=425_1-eFel4)
- &nbsp; [(11:09) Brute Force, Rainbow Tables & Beispiele](https://www.youtube.com/watch?v=qQAhprPM5lw)
- &nbsp; [(12:05) Brute Forcing & Rainbow Table in Python](https://www.youtube.com/watch?v=owqQocdQEgU)
- &nbsp; [(12:50) Argon2 in Python (Backend Perspective)](https://www.youtube.com/watch?v=0l0ygSCT_q8)
- &nbsp; [(01:23:38) Very Deep Dive, Architektur & Code (C/C++)](https://www.youtube.com/watch?v=nF8VCg_odhk)
  
</h6></details></h3>
<h3><details><summary>&nbsp;<b>📒 Weitere Quellen</b></summary><h6>

- [PBKDF in Bitcoin](https://learnmeabitcoin.com/technical/cryptography/hash-function/#pbkdf2)
- [NIST Quelle (Seite 11)](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-132.pdf#page=11)
- [Wikipedia](https://de.wikipedia.org/wiki/PBKDF2)
  
</h6></details></h3>

---

> **Merksatz:** PBKDF2 macht aus einem schwachen Passwort einen starken Schlüssel <br>
> indem es die Arbeit ihn zu erzeugen absichtlich erschwert. 

---

<img width="1280" height="720" alt="PBKDF2_simple" src="assets/068dde88-f185-4611-bd54-cd6e56fc26df.png"/>

---

<h3><details><summary>&nbsp;<b>📋 Use Cases</b></summary><h6>

| Anwendung         | Zweck                                          |
|-------------------|------------------------------------------------|
| BIP39 (Wallets)   | Mnemonic → 512-Bit Seed für BIP32              |
| Passwort-Manager  | Master-Passwort → Verschlüsselungsschlüssel    |
| WLAN (WPA2)       | WLAN-Passwort → Netzwerkschlüssel              |
| iOS / Android     | Geräte-PIN → Speicherverschlüsselung           |
| Datenbanken       | Passwort-Hashing (statt reinem SHA256)         |


</h6></details></h3>
<h3><details><summary>&nbsp;<b>⚙️ Eingabe & Ausgabe</b></summary><h6>

  ```
┌─────────────────────────────────────────────────────────┐
│                    PBKDF2 – Parameter                   │
├──────────────────┬──────────────────────────────────────┤
│ Daten (P)        │ Das Geheimnis des Nutzers:           │
│                  │ z.B. der Seed Phrase                 │
├──────────────────┼──────────────────────────────────────┤
│ Salt (S)         │ Zufällige Bytes (mind. 128 Bit):     │
│                  │ Verhindert, dass gleiche Passwörter  │
│                  │ gleiche Hashes erzeugen              │
├──────────────────┼──────────────────────────────────────┤
│ Iterationen (c)  │ Wie oft die Funktion läuft:          │
│                  │ in Bitcoin 2048 Durchläufe           │
├──────────────────┼──────────────────────────────────────┤
│ Hash-Funktion    │ Die "Musterschneide-Maschine"        │
│                  │ In Bitcoin HMAC-SHA512               │
├──────────────────┼──────────────────────────────────────┤
│ Ziellänge        │ Gewünschte Länge des Ergebnisses     │
│                  │ In Bitcoin 64 Bytes (=512 Bit)       │
└──────────────────┴──────────────────────────────────────┘
   │
   ▼
Derived Key (DK) -> Langer, starker Schlüssel, z.B:
D122D2A917B3EC896214F87CAEC0FBF914D0092423EBFCEBED72ABF82C945AE1
Ist noch kein Private Key (2 weitere Sicherheitstufen nötig)

```

</h6></details></h3>

---

<h3><details><summary>&nbsp;<b>🔄 Was passiert in Bitcoin?</b></summary><h6>

> PBKDF2 ist das Bindeglied zwischen dem menschenlesbaren Seed Phrase
> und dem kryptografischen Schlüsselbaum (BIP32)

```
(vereinfacht)
---------------------------------------------------------
THREAD T1 (64 Bytes Ziel): ThreadIndex="1": 
---------------------------------------------------------
Runde[0]:  HMAC( Passwort, Salt  + "1"  )  →  Ergebnis[0]   ... in erstem Schritt: Salt + ThreadIndex
Runde[1]:  HMAC( Passwort, Ergebnis[0]  )  →  Ergebnis[1]
Runde[2]:  HMAC( Passwort, Ergebnis[1]  )  →  Ergebnis[2]
  …                                       
Runde[N]:  HMAC( Passwort, Ergebnis[N-1])  →  ERGEBNIS[N]   ... 2048te Iteration
--------------------------------------------------- │ ---
                XOR aller Ergebnisse   ────────────►│ = 64 Bytes
--------------------------------------------------- │ ---         
                                                    ▼    ...   ??   ...   ??
                                                    T1    +   (T2)   +   (T3)  +  ...
---------------------------------------------------------
Sind mehr als 64 Bytes Ziellänge eingestellt (nicht in Bitcoin), dann:
  → Wird für jeden 64 Bytes Block ein eigener Thread gefahren
  → Die Ergebnisse der Threads werden dann am Ende konkateniert, z.B.
  → 2 Threads für Ziellänge 128 -> T1 + T2
  → 3 Threads für Ziellänge 129 -> T1 + T2 + T3[:1]  -->> T3 = 1 Byte (63 Bytes cut)
```

> **XOR:** Jede Runde wird mit allen vorherigen "verrechnet". <br>
> Kein einzelner Schritt reicht aus. <br>
> Man muss alle N Runden durchlaufen. Abkürzen ist nicht möglich. <br>

</h6></details></h3>
<h3><details><summary>&nbsp;<b>🧂 Warum der Salt?</b></summary><h6>

| Ohne Salt:                  | Mit Salt:                          |
|-----------------------------|------------------------------------|
| "hund123"  →  a3f9b2c1      |  "hund123" + Salt₁  →  9f3a1b2c    |
| "hund123"  →  a3f9b2c1      |  "hund123" + Salt₂  →  c7e92f41    |
| "hund123"  →  a3f9b2c1      |  "hund123" + Salt₃  →  11a3dc88    |
| Angreifer kann eine Tabelle<br>aller Passwörter vorberechnen<br>Rainbow Table Attack  | Jeder Hash ist einzigartig<br>Zu viele Möglichkeiten<br>Rainbow Table Attack zu schwierig |

</h6></details></h3>

---

<h3><details><summary>&nbsp;<b>⏱️ Das Entscheidende</b></summary><h6>

```
Iterationen     Zeit pro Versuch    Angriffe/Sekunde (GPU)
──────────────  ──────────────────  ───────────────────────
       1.000    ~0,001 ms           ~1.000.000 / Sek  ← gefährlich schnell
      10.000    ~0,01  ms           ~  100.000 / Sek
     100.000    ~0,1   ms           ~   10.000 / Sek
     600.000    ~0,6   ms           ~    1.700 / Sek  ← OWASP-Empfehlung 2024
   1.200.000    ~1,2   ms           ~      850 / Sek  ← Python cryptography lib
──────────────  ──────────────────  ───────────────────────
→ Für echte Nutzer: kaum spürbar (<1 Sek beim Login)
→ Für Angreifer: Milliarden von Versuchen werden zur Ewigkeit
```

</h6></details></h3>
<h3><details><summary>&nbsp;<b>⚖️ Stärken vs. Schwächen</b></summary><h6>

```
✅ Stärken                              ⚠️ Schwächen
──────────────────────────────          ──────────────────────────────────────────
Iterationen frei einstellbar            Effizient auf GPUs & ASICs (Brute-Force)
Weit verbreitet & gut getestet          Kein Speicher-Hardening
Salt verhindert Rainbow Tables          Alternativen wie bcrypt, scrypt
Ausgabelänge flexibel                   Argon2 ist resistenter
Einfach zu implementieren               2048 Runden sind heutzutage wenig
```

</h6></details></h3>

---



