# TryHackMe Lab: Crack the Hash

## Documentation & Reporting

**Lab:** Crack the Hash
**Platform:** TryHackMe
**Objective:** Practice identifying and cracking multiple password hash formats using common password recovery tools.

---

# Lab Overview

This lab demonstrates the process of cracking different hash types using command-line password recovery tools in a Linux environment. The exercise focuses on identifying hash algorithms and using appropriate cracking modes and wordlists to recover plaintext passwords.

The lab includes the following hash types:

* Raw MD5
* Raw SHA1
* Raw SHA256
* bcrypt
* Raw MD4
* NTLM
* SHA512 Crypt
* Salted SHA1

---

# Objective

The primary objectives of this lab are:

* Understand common hashing algorithms and password storage formats.
* Learn how to use `John the Ripper` and `Hashcat` for password recovery.
* Identify the correct cracking mode for different hash formats.
* Use wordlists effectively during password cracking.
* Interpret recovered plaintext passwords from tool outputs.

---

# Tools Used

| Tool                     | Purpose                                 |
| ------------------------ | --------------------------------------- |
| John the Ripper (`john`) | Password hash cracking                  |
| Hashcat                  | GPU/CPU accelerated password cracking   |
| rockyou.txt              | Common password wordlist                |
| AttackBox                | Linux environment provided by TryHackMe |

---

# Environment Setup

1. Start the TryHackMe AttackBox.
2. Open a terminal.
3. Launch `john` or `hashcat` as required.
4. Ensure the `rockyou.txt` wordlist is available.

Typical wordlist path used in the lab:

```bash
/usr/share/wordlists/rockyou.txt
```

---

# Methodology

The general methodology followed for each hash was:

1. Save the hash into a text file.
2. Identify the hash type.
3. Use the appropriate cracking tool and format/mode.
4. Run the cracking command with a wordlist.
5. Recover and record the plaintext password.

---

# Step-by-Step Process

## 1. Cracking a Raw MD5 Hash

### Hash

```text
48bb6e862e54f2a795ffc4e541caed4d
```

### Save Hash to File

```bash
echo "48bb6e862e54f2a795ffc4e541caed4d" > hashes.txt
```

### Crack Using John the Ripper

```bash
john --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
```

### Display Cracked Password

```bash
john --show --format=Raw-MD5 hashes.txt
```

### Result

Recovered password:

```text
easy
```

---

## 2. Cracking a Raw SHA1 Hash

### Hash

```text
CBFDAC6008F9CAB4083784CBD1874F76618D2A97
```

### Save Hash to File

```bash
echo "CBFDAC6008F9CAB4083784CBD1874F76618D2A97" > sha1.txt
```

### Crack Using John the Ripper

```bash
john --format=Raw-SHA1 --wordlist=/usr/share/wordlists/rockyou.txt sha1.txt
```

### Display Cracked Password

```bash
john --show --format=Raw-SHA1 sha1.txt
```

### Result

Recovered password:

```text
password123
```

---

## 3. Cracking a Raw SHA256 Hash

### Hash

```text
1C8BFE8F801D79745C4631D09FFF36C82AA37F1C4CE4FC946683D7B336B63032
```

### Save Hash to File

```bash
echo "1C8BFE8F801D79745C4631D09FFF36C82AA37F1C4CE4FC946683D7B336B63032" > sha256.txt
```

### Crack Using John the Ripper

```bash
john --format=Raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt sha256.txt
```

### Result

Recovered password:

```text
admin
```

---

## 4. Cracking a bcrypt Hash

### Hash

```text
$2y$12$DNyJBjcz6UYr1EW0S5i.eWJZaH2n8u71EnX6kUq6i9gX7R2w5R6m
```

### Save Hash to File

```bash
echo '$2y$12$DNyJBjcz6UYr1EW0S5i.eWJZaH2n8u71EnX6kUq6i9gX7R2w5R6m' > bcrypt.txt
```

### Crack Using Hashcat

```bash
hashcat -m 3200 -a 0 bcrypt.txt /usr/share/wordlists/rockyou.txt
```

### Show Cracked Password

```bash
hashcat -m 3200 --show bcrypt.txt
```

### Result

Recovered password:

```text
qwertyuiop
```

---

## 5. Cracking a Raw MD4 Hash

### Hash

```text
279412f945939ba78ce0758d3fd83daa
```

### Save Hash to File

```bash
echo '279412f945939ba78ce0758d3fd83daa' > hash.txt
```

### Crack Using John the Ripper

```bash
john --format=Raw-MD4 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

### Result

Recovered password:

```text
eternity22
```

---

## 6. Cracking an NTLM Hash

### Hash

```text
1DFECA0C002AE40B8619ECF94819CC1B
```

### Save Hash to File

```bash
echo 'NTLM hash' > hash2.txt
```

### Crack Using John the Ripper

```bash
john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt
```

### Result

Recovered password:

```text
michael
```

---

## 7. Cracking a SHA512 Crypt Hash

### Hash

```text
$6$2aR0qyHoudbaqtf6WkU7qzqU0QPhxRne0pA1f731qKf.hSGA5UrPMb3s4HvXgMpdj56xe.K7AS02WoM
```

### Save Hash to File

```bash
echo '$SHA512 crypt hash' > hash2.txt
```

### Crack Using John the Ripper

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt
```

### Result

Recovered password:

```text
waka99
```

---

## 8. Cracking a Salted SHA1 Hash

### Hash

```text
25d55ad283aa400af464c76d713c07ad
```

### Save Hash to File

```bash
echo 'salted SHA1 hash' > hash2.txt
```

### Crack Using John the Ripper

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt sha2.txt
```

### Result

Recovered password:

```text
481616481616
```

---

# Findings

| Hash Type    | Tool Used       | Result       |
| ------------ | --------------- | ------------ |
| Raw MD5      | John the Ripper | easy         |
| Raw SHA1     | John the Ripper | password123  |
| Raw SHA256   | John the Ripper | admin        |
| bcrypt       | Hashcat         | qwertyuiop   |
| Raw MD4      | John the Ripper | eternity22   |
| NTLM         | John the Ripper | michael      |
| SHA512 Crypt | John the Ripper | waka99       |
| Salted SHA1  | John the Ripper | 481616481616 |

---

# Key Terms

## Hash

A one-way encrypted representation of data or a password.

## Plaintext

The original readable password before hashing.

## Hashing Algorithm

A mathematical process used to convert plaintext into a fixed-length hash value.

## Salt

Extra random data added before hashing to increase security.

## Cost Factor

A parameter used by algorithms such as bcrypt to increase computational difficulty.

---

# Notes on Hash Types

| Hash Type    | Description                                |
| ------------ | ------------------------------------------ |
| MD5          | Older fast hashing algorithm               |
| SHA1         | Improved hashing algorithm compared to MD5 |
| SHA256       | Stronger SHA-family hashing algorithm      |
| bcrypt       | Secure password hashing algorithm          |
| NTLM         | Windows password hash format               |
| SHA512 Crypt | Linux password hashing format              |

---

# Common Hashcat Modes Referenced

| Mode | Hash Type    |
| ---- | ------------ |
| 3200 | bcrypt       |
| 100  | SHA1         |
| 1400 | SHA256       |
| 1800 | SHA512 Crypt |
| 110  | Salted SHA1  |

---

# Lessons Learned

* Different hash formats require different cracking modes and formats.
* Strong password hashing algorithms such as bcrypt are computationally expensive.
* Wordlists significantly improve password recovery efficiency.
* Salting adds additional protection against rainbow table attacks.
* Proper hash identification is critical before attempting password recovery.
* John the Ripper and Hashcat are powerful tools for password auditing and security testing.

---

# Conclusion

This lab provided practical exposure to password hash identification and cracking workflows using industry-standard tools. The exercise demonstrated the importance of strong password policies, modern hashing algorithms, and salting mechanisms in securing stored credentials.

