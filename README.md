<img width="1536" height="1024" alt="ChatGPT Image Sep 20, 2025, 05_57_06 PM" src="https://github.com/user-attachments/assets/8f171496-0345-4638-93f7-51b211bebe01" />

# 🔐 Hands-On Encryption Simulation on Ubuntu

## 1. Objective

The objective of this project was to **gain practical, hands-on experience with encryption in a Linux environment**. The focus was on understanding how files and messages can be protected against unauthorized access, tampering, and interception.

Specifically, I:

* Installed **OpenSSL** and **GnuPG (GPG)**.
* Performed **symmetric encryption and decryption** using AES with OpenSSL.
* Encrypted, signed, decrypted, and verified messages using GPG.
* Verified **file integrity** using hashing.
* Documented **common challenges** and how I solved them.

This work demonstrates both low-level (OpenSSL) and high-level (GPG) encryption workflows, preparing me to handle real-world secure file and communication scenarios.

---

## 2. Test Environment

I conducted the experiments under the following setup:

* **Operating System:** Ubuntu Linux
* **Shell:** Bash
* **Tools Installed:** OpenSSL, GnuPG

---

## 3. Tool Installation

To prepare, I first updated my package lists and installed the required tools:

```bash
sudo apt update
sudo apt install -y openssl gpg
```

Verification of successful installation:

```bash
openssl version
gpg --version
```
<img width="1260" height="404" alt="version" src="https://github.com/user-attachments/assets/83aecc46-be4b-4e64-ba27-d0f0eceb8b2c" />

---

## 4. OpenSSL — Symmetric Encryption with AES (Password-Based)

### 4.1 Preparing a Sample File

I created a test file to work with:

```bash
echo "This is a confidential lab file Not to be seen by anyone" > secret.txt
cat secret.txt
```
<img width="924" height="559" alt="secret" src="https://github.com/user-attachments/assets/148c9f0b-f0ed-499e-a93c-fd12f47b2e98" />

### 4.2 Encrypting the File with AES-256-CBC

I encrypted the file with OpenSSL using **AES-256-CBC** and **PBKDF2 key derivation**:

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -iter 200000 -md sha256 \
  -in secret.txt -out secret.txt.enc
```
<img width="1204" height="94" alt="encrypt" src="https://github.com/user-attachments/assets/5538565d-966d-4e88-9729-30a607b6f139" />

* **AES-256-CBC** → strong symmetric encryption.
* **PBKDF2 with SHA-256** → secure password-based key derivation.
* **200,000 iterations** → slows brute-force attacks significantly.

During execution, OpenSSL prompted me for a passphrase, which I kept securely.

<img width="764" height="386" alt="enc file" src="https://github.com/user-attachments/assets/4fe318cd-1e61-4fa9-8661-21227129cfe2" />

### 4.3 Decryption and Verification

To decrypt and recover the file:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -md sha256 \
  -in secret.txt.enc -out secret.txt.dec
```
<img width="1199" height="79" alt="decrypt" src="https://github.com/user-attachments/assets/5d518740-8a1d-4e6a-850f-14c50a5969a0" />
</br>
<img width="1204" height="94" alt="encrypt" src="https://github.com/user-attachments/assets/5538565d-966d-4e88-9729-30a607b6f139" />

Verification that original and decrypted files matched:

```bash
diff -u secret.txt secret.txt.dec || true
```
<img width="1191" height="60" alt="compare" src="https://github.com/user-attachments/assets/54460653-8354-4254-8ad9-f98765206755" />

* No output meant the files were identical → ✅ successful decryption.

⚠️ **Limitation observed:** AES-CBC provides confidentiality but not integrity → if the ciphertext is modified, OpenSSL won’t detect tampering.

---

## 5. GPG — Encrypting, Signing, Decrypting & Verifying

Unlike OpenSSL, GPG manages both **confidentiality and authenticity** by combining encryption with digital signatures.

### 5.1 Generating a GPG Keypair

I created my own **RSA-4096 keypair**:

```bash
gpg --full-generate-key
```
<img width="1195" height="729" alt="gpg1" src="https://github.com/user-attachments/assets/d9db1095-9039-4dba-9f5b-3dae7926319f" />
<img width="1206" height="509" alt="gpg2" src="https://github.com/user-attachments/assets/fb79f811-bc32-47f4-a4c2-cb0d23fe19a8" />

Steps taken:

* Chose **RSA and RSA (4096-bit)**.
* Added an expiration period.
* Secured the private key with a strong passphrase.

Listing keys to confirm:

```bash
gpg --list-keys
```
<img width="1199" height="233" alt="gpg3" src="https://github.com/user-attachments/assets/d2b79c83-660b-4290-a5c9-1a2bbc7bd1b7" />

### 5.2 Creating a Message to Protect

```bash
cat > message.txt <<'EOF'
Dear Audit Team,

This is a signed & encrypted test message for the project's chapter 4 demo.

Regards,
<Your Name>
EOF
```
<img width="963" height="418" alt="message" src="https://github.com/user-attachments/assets/1a3e8a9f-d0d8-49df-9e01-5a47a43a1935" />


### 5.3 Encrypting and Signing the Message

```bash
gpg --armor --encrypt --sign \
  -r "Your Name or Email" \
  message.txt
```
<img width="774" height="327" alt="message asc" src="https://github.com/user-attachments/assets/06383fcf-436f-47ff-a2b7-317f81d8a77d" />

* Produced `message.txt.asc` containing ciphertext + my digital signature.

### 5.4 Decryption and Signature Verification

Decrypting and verifying the signature:

```bash
gpg --decrypt message.txt.asc
```
<img width="1197" height="268" alt="decrypted gpg" src="https://github.com/user-attachments/assets/821c19fc-70df-4d31-ae36-8ec65e80942b" />

Storing decrypted output into a file:

```bash
gpg --output message.decrypted.txt --decrypt message.txt.asc
```
<img width="1191" height="142" alt="save output gpg" src="https://github.com/user-attachments/assets/b8086086-8ced-4950-b84a-c18f8d4a40c5" />

✅ The message decrypted only with the correct private key.
✅ The signature confirmed authenticity (that I created it).

---

## 6. Integrity Checks

I verified file integrity using **SHA-256 hashes**:

```bash
sha256sum secret.txt secret.txt.dec
sha256sum message.txt message.decrypted.txt
```
<img width="1209" height="132" alt="verify" src="https://github.com/user-attachments/assets/ab936ffe-4640-433e-923b-fb86ca204af8" />

Matching hashes → confirmed that the encryption and decryption processes did not alter the content.

---

## 7. Common Challenges and Solutions

* **Remembering Passphrases** → Solution: securely recorded them using a password manager.
* **GPG Recipient Confusion** → Solution: used `gpg --list-keys` to find the correct identifier.
* **File Overwrites** → Solution: adopted clear naming (`.enc`, `.dec`, `.asc`).

---

## 8. Conclusion

Through this project, I successfully demonstrated:

* **OpenSSL (low-level):** strong symmetric AES encryption, while learning its limitations (lack of integrity protection in CBC mode).
* **GPG (high-level):** full encryption + signing workflow with key management.
* **Integrity verification:** using hashing and signatures.

📌 This hands-on work gave me real-world insights into how Linux-based encryption tools can secure files and communications. It also highlighted trade-offs between simplicity, security, and usability when working with cryptography.
