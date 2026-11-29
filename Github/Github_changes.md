Jab bhi `index.html`, `style.css` ya koi bhi file mein change karein, ye **3 commands** chalani hain (hamesha yehi):

```bash
cd ~/project/Static
git add .
git commit -m "Kya change kiya uska message"
git push
```

## Har command ka kaam

| Command | Kaam |
|---|---|
| `git add .` | Jo bhi files badli hain, sab ko commit ke liye select karta hai |
| `git commit -m "..."` | Changes ko save karta hai (message mein likhein kya badla) |
| `git push` | Changes ko GitHub par bhej deta hai |

## Example

CSS mein colour badla:

```bash
nano style.css
git add .
git commit -m "Change header colour"
git push
```

## Push ke baad kya hota hai (automatic)

```
git push → GitHub update → Jenkins (1 min mein poll) → Docker build → website update
```

Phir browser mein `http://192.168.0.18:8082` par **Ctrl+Shift+R** karein.

## Check karne ke liye (optional)

Push se pehle dekhna ho ke kya badla hai:

```bash
git status      # kaun si files badli hain
git diff        # exactly kya badla hai
```

## Zaroori baatein

1. **Pehle file save karein** (nano mein `Ctrl+O`, Enter, `Ctrl+X`). Bina save kiye git ko change nazar nahi aata.
2. Commit message **khali na rakhein**, aur `!` ho to **single quotes** use karein.
3. Agar `git push` ke waqt `rejected` ya `non-fast-forward` aaye (jab GitHub website par bhi koi edit kiya ho), to pehle ye chalayein:
   ```bash
   git pull --rebase
   git push
   ```
4. GitHub ki website par seedha edit na karein, warna local aur GitHub alag ho jate hain. Hamesha server par edit karke push karein.

## Chhota shortcut (ek line mein)

```bash
git add . && git commit -m "Update" && git push
```
