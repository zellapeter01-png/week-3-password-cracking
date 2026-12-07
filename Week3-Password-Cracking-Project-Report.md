# Week 3 – Project Module 2
## Password Cracking and PDF Hash Calculator

**Project type:** Cybersecurity practical lab  
**Tools:** Networkwalks Hash Calculator and Networkwalks Password Cracker  
**Status:** Practical exercise completed

---

## 1. Project Overview

This practical exercise explored how password-protected PDF documents can be assessed using a PDF hash extraction tool and a password-cracking tool. The workflow involved extracting the password-verification hash from an authorised lab PDF, submitting that hash to a password-cracking tool, and using a dictionary attack to identify the matching password.

The exercise demonstrates why weak and commonly used passwords can put protected files at risk.

## 2. Objectives

The objectives of this exercise were to:

- Understand the purpose of a hash calculator in a password-security assessment.
- Extract the PDF hash from a password-protected lab document.
- Understand the role of a password-cracking tool.
- Observe how a dictionary attack tests candidate passwords.
- Evaluate the security risk of weak or commonly used passwords.
- Document the process and results as part of a cybersecurity learning portfolio.

## 3. Tools and Materials

| Tool or material | Purpose |
|---|---|
| Networkwalks Hash Calculator | Used to process the encrypted PDF and produce its PDF hash. |
| Networkwalks Password Cracker | Used to test candidate passwords against the extracted hash. |
| Password-protected PDF supplied for the lab | The authorised sample file used in the exercise. |
| Web browser | Used to access the online tools. |

*Only files supplied for the lab or files for which permission has been granted should be tested.*

## 4. Background: Hashing and Password Cracking

### 4.1 PDF hash extraction

A password-protected PDF uses cryptographic mechanisms to control access to its contents. A hash-extraction utility can obtain a representation of the PDF's password-verification data in a format that a compatible password-auditing tool can process.

The extracted value is not the original password. It is data used by the cracking tool to test password guesses.

### 4.2 Dictionary attack

A dictionary attack is a password-auditing technique in which a tool tests candidate passwords from a wordlist. The tool processes each candidate using the relevant verification method and checks whether it matches the extracted hash.

Dictionary attacks are more likely to succeed when a password is short, common, reused, or predictable. A successful result does not mean that every password can be recovered this way.

## 5. Practical Methodology

### Step 1 – Prepare the lab file

I used the password-protected PDF provided for the practical exercise. The file was treated as an authorised lab sample.

**Evidence to add:** Screenshot showing the lab PDF file, with any personal or sensitive information hidden.

### Step 2 – Extract the PDF hash

I opened the Networkwalks Hash Calculator in a web browser and supplied the protected PDF to the tool. The calculator processed the file and returned a PDF hash in a format beginning with `$pdf$`.

**Purpose:** The hash provides the input required by a compatible password-cracking tool. It is not the recovered password itself.

**Evidence to add:** Screenshot of the Hash Calculator result. Blur or redact the complete hash before publishing the repository publicly.

### Step 3 – Submit the hash to the password-cracking tool

I opened the Networkwalks Password Cracker and entered the extracted hash into the appropriate field.

**Purpose:** This allowed the cracking tool to test candidate passwords against the PDF's password-verification data.

**Evidence to add:** Screenshot of the tool with the input hash redacted.

### Step 4 – Run the dictionary attack

I started the dictionary-based password test. The tool checked candidate passwords from its available wordlist against the supplied hash.

**Purpose:** This demonstrated how a wordlist can be used to identify weak or commonly used passwords.

**Evidence to add:** Screenshot showing the attack process or result, with the recovered password concealed.

### Step 5 – Verify the result

The practical exercise produced a password-recovery result. The recovered password was then used to verify access to the protected lab PDF.

**Evidence to add:** Screenshot showing that the PDF opened successfully. Do not display the password in a public screenshot.

## 6. Results and Observations

The exercise demonstrated the complete workflow:

1. The protected PDF was processed by the Hash Calculator.
2. A PDF hash was generated.
3. The extracted hash was submitted to the Password Cracker.
4. A dictionary attack was performed.
5. A password-recovery result was obtained and used to verify access to the lab document.

**Outcome:** The password-recovery exercise was completed successfully in the lab.

The recovered password is intentionally not reproduced in this public report. The extracted hash and plaintext password should also be kept out of a public repository because they could expose the protected file to unauthorised access.

## 7. Key Learning Outcomes

Through this practical exercise, I developed an understanding of:

- The role of hash extraction in PDF password auditing.
- The difference between a password and its stored or derived verification data.
- How dictionary attacks test password candidates.
- Why common and predictable passwords are vulnerable.
- The importance of handling hashes, wordlists, and recovered passwords responsibly.
- The value of documenting practical cybersecurity work clearly and securely.

## 8. Security Recommendations

Based on the exercise, the following practices help reduce password-related risks:

- Use long, unique passwords or passphrases.
- Avoid common words, predictable patterns, and personal information.
- Do not reuse passwords across different accounts or files.
- Store passwords in a reputable password manager.
- Protect sensitive files and share passwords through a separate, secure channel.
- Perform password audits only with explicit authorisation.
- Do not publish recovered passwords, usable hashes, or confidential lab files in a public repository.

## 9. Evidence and Screenshots

Add your own screenshots to an `Evidence-Screenshots/` folder and use the following names:

| Suggested filename | Evidence |
|---|---|
| `01-lab-pdf.png` | The authorised password-protected lab PDF. |
| `02-hash-calculator.png` | Hash Calculator result, with the hash redacted. |
| `03-password-cracker.png` | Password Cracker input, with the hash redacted. |
| `04-dictionary-attack-result.png` | Attack result, with the recovered password concealed. |
| `05-pdf-verification.png` | The PDF opened successfully, without exposing the password. |

Replace this list with the actual evidence you captured. Do not add screenshots that you did not take.

## 10. Conclusion

This practical project provided hands-on exposure to PDF hash extraction and dictionary-based password auditing using Networkwalks tools. I followed the process of obtaining a PDF hash, submitting it to a password-cracking tool, running a dictionary attack, and verifying the recovery result against the lab document.

The exercise reinforced the importance of strong, unique passwords and responsible security testing. It also helped me understand how password-auditing tools can be used in authorised cybersecurity assessments to identify weak password practices.

---

**Project:** Week 3 – Project Module 2  
**Topic:** Password Cracking with Networkwalks Tools  
**Portfolio note:** Screenshots and other evidence should be added only after removing passwords, usable hashes, and any confidential information.
