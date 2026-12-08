<img width="840" height="262" alt="image" src="https://github.com/user-attachments/assets/1b310c19-752e-44c3-b154-499c67dc3150" />

Ye normal warning hai. UFW har baar enable karte waqt ye poochta hai.

**Pehle confirm karein ke SSH allow hai.** Agar aapne ye command chalayi thi to `y` dabayein:

```bash
sudo ufw allow OpenSSH
```

Screenshot mein "Rules updated (v6)" nazar aa raha hai, jo isi tarah ki rule add hone ka message hai, to lagta hai rule lag chuka hai. Agar yaqeen na ho, to `n` dabayein, rule dobara chalayein, aur phir `sudo ufw enable` karein. Ye safe hai.

Agar SSH allow hai to `y` dabayein aur Enter karein. Aapki maujooda SSH connection chalti rahegi.

**Enable hone ke baad check karein:**

```bash
sudo ufw status verbose
```

Is mein `22/tcp` (ya OpenSSH) ALLOW likha hona chahiye. Aapke Nginx ke liye `80` aur `443` bhi allow hone chahiye (`Nginx Full`).

Agar app2 ke liye koi port (jaise 3001) bahar se kholna ho to alag se allow karna parega, lekin agar Nginx reverse proxy use ho raha hai to sirf 80/443 kaafi hain aur app port ko bahar kholne ki zaroorat nahi.

<img width="652" height="214" alt="image" src="https://github.com/user-attachments/assets/67f5e0c3-4bc0-4370-b54e-494235acee60" />

Ye bilkul theek hai. "Skipping adding existing rule" ka matlab hai ke OpenSSH ka rule pehle se maujood hai, to SSH safe hai.

Ab aap `ufw enable` chala sakte hain:

```bash
sudo ufw enable
```

Jab poochay "Proceed with operation (y|n)?" to `y` dabayein aur Enter karein. Aapki SSH connection chalti rahegi.

Phir check karein:

```bash
sudo ufw status verbose
```

Is mein ye hona chahiye:
- `OpenSSH` (22/tcp) ALLOW
- `Nginx Full` (80, 443) ALLOW, agar pehle allow nahi kiya to ye chala lein: `sudo ufw allow 'Nginx Full'`

Ek baat yaad rakhein: Azure Portal mein NSG (Networking tab) mein bhi port 80 aur 443 ka inbound rule hona chahiye, warna bahar se website nahi khulegi.
