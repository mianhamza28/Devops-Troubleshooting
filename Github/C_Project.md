# Static Website CI/CD Guide (GitHub + Docker + Jenkins)

Is guide mein poora flow hai: **Code → GitHub → Jenkins → Docker → Website**.
Sab commands usi setup par test hui hain jo aap ne use kiya (Ubuntu server/VM `osboxes`, Jenkins `192.168.0.18:8080`, website port `8082`).

---

## 1. Overview

```
Code edit → git push → GitHub → Jenkins (Poll SCM, har 1 min) → docker build → naya container → Website update
```

| Cheez | Value |
|---|---|
| GitHub repo | `https://github.com/mianhamza28/Static_web.git` |
| Local folder | `~/project/Static` |
| Branch | `main` |
| Jenkins URL | `http://192.168.0.18:8080` |
| Jenkins job name | `static` |
| Jenkins credential ID | `github-token` |
| Website URL | `http://192.168.0.18:8082` |
| Container name | `static-web` |
| Image name | `static-web:latest` |

---

## 2. Project Structure

```
Static/
├── index.html
├── style.css
├── README.md
├── Dockerfile
├── Jenkinsfile
├── .dockerignore
└── .gitignore
```

---

## 3. Ports ka Hisaab

| Port | Kis ka hai | Note |
|---|---|---|
| `80` | Container ke andar nginx | Change na karein |
| `8082` | Host par website | Koi bhi free port chal sakta hai |
| `8080` | Jenkins | Website ke liye use **na** karein |
| `22` | SSH | Server access |

Agar cloud server ho to firewall / security group mein **8082** (website) aur **8080** (Jenkins) allow karein. Ubuntu firewall:

```bash
ufw status
ufw allow 8082/tcp
ufw allow 8080/tcp
```

---

## 4. Files ka Content

### 4.1 Dockerfile (Multistage)

```dockerfile
# ---------- Stage 1: Build (minify) ----------
FROM node:20-alpine AS build
WORKDIR /app

RUN npm install -g html-minifier-terser clean-css-cli

COPY index.html style.css ./

RUN mkdir dist \
 && html-minifier-terser \
      --collapse-whitespace --remove-comments \
      --minify-css true --minify-js true \
      -o dist/index.html index.html \
 && cleancss -o dist/style.css style.css

# ---------- Stage 2: Production ----------
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -q --spider http://localhost/ || exit 1
```

**Multistage ka fayda:** Stage 1 mein Node se HTML/CSS minify hoti hai. Final image mein sirf nginx + minified files jati hain (Node ka kuch nahi).

> Agar baad mein images/JS add karein, to Stage 1 mein unhein bhi `COPY` karna hoga aur `dist/` mein copy karna hoga, warna final image mein nahi jayengi.

### 4.2 Jenkinsfile

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t static-web:latest .'
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f static-web || true
          docker run -d --name static-web -p 8082:80 static-web:latest
        '''
      }
    }
  }
}
```

### 4.3 .dockerignore (docker build se kya bahar rakhna hai)

```
.git
.gitignore
.dockerignore
Dockerfile
Jenkinsfile
README.md
node_modules
*.log
.env
.DS_Store
```

### 4.4 .gitignore (git se kya bahar rakhna hai)

```
node_modules/
dist/
*.log
.env
.DS_Store
Thumbs.db
.vscode/
.idea/
```

> **Zaroori:** `.dockerignore` aur `.gitignore` ka content **alag** hai. Agar `.gitignore` mein `Dockerfile`, `Jenkinsfile`, `.dockerignore` likha ho to git unhein push nahi karega (`The following paths are ignored` ka message aata hai). `.gitignore` mein ye naam **nahi** hone chahiye.

Files ek command se banane ke liye (misal: `.gitignore`):

```bash
cat > .gitignore << 'EOF'
node_modules/
dist/
*.log
.env
.DS_Store
Thumbs.db
.vscode/
.idea/
EOF
```

---

## 5. Docker Local Test (Jenkins se pehle)

```bash
cd ~/project/Static
docker build -t static-web:latest .
docker run -d --name static-web -p 8082:80 static-web:latest
sleep 5
curl -I http://localhost:8082
```

Expected: `HTTP/1.1 200 OK`

> Container chalate hi foran `curl` karein to `Connection reset by peer` aa sakta hai, kyunke nginx ko start hone mein chand second lagte hain. `sleep 5` ke baad dobara try karein.

Debug commands:

```bash
docker ps -a --filter name=static-web      # status (Up ... (healthy))
docker logs static-web                     # nginx logs
docker exec static-web ls -la /usr/share/nginx/html
docker exec static-web wget -qO- http://localhost/
ss -tlnp | grep 8082                       # port listen ho raha hai?
```

Test ke baad (Jenkins khud container banayega):

```bash
docker rm -f static-web
```

---

## 6. GitHub par Pehli Dafa Push

### 6.1 Git setup

```bash
cd ~/project/Static
git init
git config --global user.name "Aapka Naam"
git config --global user.email "aapki-email@example.com"
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/mianhamza28/Static_web.git
git push -u origin main
```

> Agar repo pehle se clone ki hui hai (`git clone ...`) to `git init` aur `remote add` ki zaroorat nahi.

### 6.2 Personal Access Token (PAT)

GitHub ab **password accept nahi karta**. Token banayein:

1. Browser: `https://github.com/settings/tokens`
   (Ya: profile picture → **Settings** (account wali, repo wali nahi) → sabse neeche **Developer settings** → **Personal access tokens → Tokens (classic)**)
2. **Generate new token → Generate new token (classic)**
3. Note: `jenkins` / `nginx-ci`, expiration chunein
4. **`repo`** ka checkbox tick karein (upar wala, jis se neeche ke sub-scopes khud tick ho jate hain)
5. Agar GitHub Actions workflows push karne hon to **`workflow`** bhi tick karein
6. **Generate token** → token (`ghp_...`) **foran copy** karein (dobara nahi dikhega)

Push ke waqt:

- **Username:** `mianhamza28` (spaces ke baghair)
- **Password:** token paste karein (typing nazar nahi aati, normal hai; paste ke liye right-click ya Shift+Insert)

Token baar baar na dalna ho:

```bash
git config --global credential.helper store
```

### 6.3 Common Git Errors

| Error | Wajah | Hal |
|---|---|---|
| `Password authentication is not supported` | Account password daala | Token use karein |
| `403 Write access to repository not granted` | Token mein `repo` scope nahi / purana token saved | `rm ~/.git-credentials`, naya token (`repo` tick) banayein |
| `Authentication failed` | Username mein spaces / galat token | Username dobara dhyan se likhein |
| `The following paths are ignored by one of your .gitignore` | `.gitignore` mein Dockerfile wagera likha hai | `.gitignore` ka content theek karein (Section 4.4) |
| `rejected` / `non-fast-forward` | GitHub par aisi change hai jo local mein nahi | `git pull --rebase` phir `git push` |

---

## 7. Jenkins Setup

### 7.1 Jenkins install (agar nahi hai)

```bash
systemctl status jenkins
```

"not found" aaye to:

```bash
apt update
apt install -y fontconfig openjdk-17-jre
wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" > /etc/apt/sources.list.d/jenkins.list
apt update
apt install -y jenkins
systemctl enable --now jenkins
```

> Key ka URL kabhi change ho jata hai. `wget` fail ho to Jenkins ki official Debian/Ubuntu install page se naya key URL dekh lein.

Docker bhi installed hona chahiye (`docker --version`).

### 7.2 Jenkins ko Docker ki permission

```bash
usermod -aG docker jenkins
systemctl restart jenkins
sudo -u jenkins docker ps
```

Container list (ya khali table) aaye to theek hai. `permission denied ... docker.sock` aaye to restart dobara karein.

### 7.3 Jenkins unlock

1. Browser: `http://192.168.0.18:8080`
2. Password:
   ```bash
   cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
3. **Install suggested plugins** → admin user banayein.

### 7.4 GitHub credentials (private repo ke liye zaroori)

1. **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**
2. Fill karein:
   - Kind: **Username with password**
   - Username: `mianhamza28`
   - Password: **GitHub token**
   - ID: `github-token`
   - Description: `GitHub private repo`
3. **Create**

> Public repo ho to credentials ki zaroorat nahi, magar private ke liye lazmi hain.

### 7.5 Pipeline job

1. **New Item** → naam `static` → **Pipeline** → **OK**
2. **Pipeline** section:
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: `https://github.com/mianhamza28/Static_web.git`
   - Credentials: `mianhamza28/****** (GitHub private repo)`
   - Branch Specifier: `*/main`
   - Script Path: `Jenkinsfile`
3. **Triggers** section: **Poll SCM** tick karein, Schedule:
   ```
   * * * * *
   ```
4. Page ke bilkul neeche **Save** dabayein (bina Save ke trigger active nahi hota).

### 7.6 Triggers ka farq

| Option | Kab use karein |
|---|---|
| **Poll SCM** | Jenkins khud GitHub se poochta hai "naya commit?". VM/local network ke liye **best**. Tick karein |
| **GitHub hook trigger for GITScm polling** | Webhook ke liye, Jenkins ka public IP/URL chahiye. Local VM par zaroorat nahi |
| **Build periodically** | Bina change ke sirf waqt par build. **Uncheck** rakhein |

### 7.7 Poll SCM schedule

Cron mein **seconds support nahi**, minimum 1 minute.

| Schedule | Matlab |
|---|---|
| `* * * * *` | Har 1 minute (testing ke liye, Jenkins warning dega: ye error nahi, sirf suggestion hai) |
| `H/2 * * * *` | Har 2 minute |
| `H/5 * * * *` | Har 5 minute (production ke liye behtar) |

### 7.8 Pehla build

**Build Now** → **Console Output** → aakhir mein `Finished: SUCCESS`.
Check:

```bash
docker ps --filter name=static-web
curl -I http://localhost:8082
```

---

## 8. Daily Workflow: Change karne ke baad kya karein

Jab bhi `index.html`, `style.css` ya koi bhi file badlein:

```bash
cd ~/project/Static
nano index.html          # edit karein, Ctrl+O, Enter (save), Ctrl+X (exit)
git status               # kya badla (optional)
git diff                 # exactly kya badla (optional)
git add .
git commit -m "Kya change kiya uska message"
git push
```

Ek line mein:

```bash
git add . && git commit -m "Update" && git push
```

Phir:

1. 1-2 minute ruken, Jenkins mein naya build (`#N`) khud start hoga
2. Browser mein `http://192.168.0.18:8082` kholein, **Ctrl+Shift+R** (hard refresh)

| Command | Kaam |
|---|---|
| `git add .` | Badli hui files select karta hai |
| `git commit -m "..."` | Changes save karta hai |
| `git push` | GitHub par bhejta hai |

### Zaroori rules

1. Pehle file **save** karein, warna git ko change nazar nahi aata.
2. GitHub website par seedha edit na karein, hamesha server par edit karke push karein (warna `git pull --rebase` karna parta hai).
3. Commit message khali na rakhein.
4. Text mein `!` ho to **single quotes** use karein (Section 9).

### Vim use karein to

```
vim index.html
i            (insert mode, edit karein)
Esc
:wq          (save + quit)
```

`:q!` bina save kiye nikalta hai, isse bachein. Beginners ke liye `nano` aasan hai.

---

## 9. Bash `!` ka Masla (jo aap ko aaya tha)

```bash
echo "<!-- test -->" >> index.html
# -bash: !-: event not found
```

Double quotes ke andar `!` ko bash history shortcut samajhta hai, command **chalti hi nahi**. Phir `git status` clean aata hai, `git push` mein `Everything up-to-date`, aur Jenkins ko naya commit nahi milta.

**Hal:** single quotes

```bash
echo '<!-- test -->' >> index.html
```

| Operator | Kaam |
|---|---|
| `>>` | File ke aakhir mein add (purana content safe) |
| `>` | File ka **poora content mita kar** naya likhta hai (khatarnak) |

Galti se `>` use ho jaye (aur commit na hua ho) to: `git checkout index.html`

Test comment hatana ho:

```bash
sed -i '/<!-- test -->/d' index.html
git add index.html
git commit -m "Remove test comment"
git push
```

---

## 10. Troubleshooting

### 10.1 Jenkins build #N start nahi hua

| Check | Kaise |
|---|---|
| Push hua? | `git status` (clean + `up to date` ho to koi nayi change commit hi nahi hui), `git log --oneline -3` |
| GitHub par change hai? | GitHub par file kholkar dekhein |
| Poll SCM Save hua? | Job → Configure → Save |
| Polling log | `http://192.168.0.18:8080/job/static/scmPollLog/` |
| Credentials | Job → Configure → Pipeline mein `mianhamza28` selected hai? |

Git Polling Log ka matlab:

| Log | Matlab |
|---|---|
| `No changes` | GitHub par naya commit nahi (push/commit ka masla) |
| `Changes found` | Build start hona chahiye |
| `Authentication failed` | Credentials galat |
| `already built by N` | Latest commit pehle hi build ho chuka |

Jaldi test ke liye **Build Now** dabayein.

### 10.2 `git status` mein "nothing to commit, working tree clean"

File save nahi hui, ya command chali nahi (Section 9), ya aap galat folder mein hain (`pwd` se `/root/project/Static` check karein).

### 10.3 Jenkins build errors

| Error | Wajah | Hal |
|---|---|---|
| `permission denied ... docker.sock` | Jenkins docker group mein nahi | `usermod -aG docker jenkins && systemctl restart jenkins` |
| `docker: command not found` | Docker install nahi / PATH mein nahi | `which docker` |
| `port is already allocated` | Purana container 8082 par | `docker rm -f static-web` |
| `Jenkinsfile not found` | Script Path galat / file push nahi hui | GitHub par check karein |
| `repository not found` / auth error | Private repo, credentials missing | Section 7.4 aur 7.5 |
| `npm install` fail (Build stage) | Server par internet nahi | Internet/DNS check karein |

### 10.4 Website nahi khul rahi

```bash
docker ps --filter name=static-web
docker logs static-web
ss -tlnp | grep 8082
ufw status
```

Style nazar na aaye to **Ctrl+Shift+R** karein.

---

## 11. Quick Reference (Cheat Sheet)

```bash
# Change push karna
git add . && git commit -m "Update" && git push

# Status
git status
git log --oneline -3

# Docker
docker ps -a
docker logs static-web
docker rm -f static-web
docker build -t static-web:latest .
docker run -d --name static-web -p 8082:80 static-web:latest

# Jenkins
systemctl status jenkins
systemctl restart jenkins
cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

## 12. Final Checklist (Double Check)

- [ ] `index.html`, `style.css`, `Dockerfile`, `Jenkinsfile`, `.dockerignore`, `.gitignore` repo mein hain
- [ ] `.gitignore` mein `Dockerfile` / `Jenkinsfile` ka naam **nahi** hai
- [ ] Local `docker build` + `docker run` + `curl` kaam karta hai
- [ ] GitHub token mein **`repo`** scope hai
- [ ] Jenkins mein Docker installed hai, `jenkins` user `docker` group mein hai
- [ ] Jenkins credential (`github-token`) bana hai
- [ ] Job mein URL, Credentials, `*/main`, `Jenkinsfile` set hain
- [ ] **Poll SCM** tick hai aur **Save** kiya hai
- [ ] Ports: Jenkins `8080`, website `8082`, firewall open
- [ ] Test: file badlein → `git add . && git commit -m "x" && git push` → 1-2 min mein Jenkins build → browser mein update

---

## 13. Agle Steps (Optional)

- Jenkinsfile mein **Test stage** (`curl` health check)
- Docker image **Docker Hub** par push karna
- **GitHub Webhook** (ngrok ya public IP ke saath) taake polling ke baghair foran build ho
- Poll schedule `H/5 * * * *` karna (har minute polling zyada hai)
- Token security: token kisi ko share na karein, leak ho jaye to GitHub se delete karke naya banayein
