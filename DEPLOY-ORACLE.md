# פריסת הבוט על Oracle Cloud (Always Free)

מדריך להרצת "בוקר טוב להורים" על שרת חינמי 24/7.

---

## שלב 1: הרשמה ויצירת VM ב-Oracle Cloud

1. היכנס ל־**https://www.oracle.com/cloud/free/** ולחץ **Start for free**.
2. הירשם (דוא"ל, מדינה, וכו'). נדרש כרטיס אשראי לאימות – **לא גובים** בתוכנית Always Free.
3. אחרי הכניסה: **Menu** (≡) → **Compute** → **Instances** → **Create instance**.
4. הגדרות מומלצות:
   - **Name:** `whatsapp-bot`
   - **Image:** **Ubuntu 22.04**
   - **Shape:** **VM.Standard.E2.1.Micro** (זה ה־Always Free – 1 GB RAM).
   - **SSH keys:** בחר **Generate a key pair for me** – תורד קובץ `.key`. שמור אותו (צריך לחיבור).
   - **VCN:** השאר ברירת מחדל (תיווצר רשת אוטומטית).
5. לחץ **Create**. חכה כמה דקות עד ש־**State** = **Running**.
6. רשם את **Public IP address** של ה־instance (למשל `132.145.xxx.xxx`).

---

## שלב 2: פתיחת פורט SSH (אם לא נפתח אוטומטית)

1. **Menu** → **Networking** → **Virtual cloud networks** → בחר את ה־VCN.
2. **Security Lists** → **Default Security List** → **Add Ingress Rules**.
3. **Source:** `0.0.0.0/0`, **Destination port:** `22` (SSH). **Add**.

---

## שלב 3: חיבור ל־VM

ב־Windows (PowerShell) או ב־Git Bash:

```bash
ssh -i "C:\path\to\your-downloaded.key" ubuntu@132.145.xxx.xxx
```

(החלף את הנתיב לקובץ ה־`.key` ואת ה־IP שלך.)

בפעם הראשונה ייתכן שיופיע "Are you sure?" – הקלד `yes`.

---

## שלב 4: התקנת Node.js על השרת

ב־SSH על ה־VM:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
```

אמור להציג גרסת Node (למשל v20.x).

---

## שלב 5: העלאת הפרויקט והסשן מהמחשב שלך

### 5.1 יצירת סשן פעם אחת במחשב הביתי

במחשב שלך (בתיקיית הפרויקט):

```powershell
cd "c:\Users\User\.vscode\my mods\stransport_pro\whatsapp_morning"
npm start
```

סרוק את ה־QR עם וואטסאפ, חכה עד שיופיע **"מחובר ל-WhatsApp"**, ואז עצור עם **Ctrl+C**.

אחרי שעצרת – בתיקייה נוצרה **`.wwebjs_auth`**. נעתיק אותה לשרת.

### 5.2 העלאת הקבצים לשרת

**אם הפרויקט ב-GitHub:** על ה־VM:

```bash
cd ~
git clone https://github.com/YOUR_USER/whatsapp-morning-parents.git
cd whatsapp-morning-parents
```

**אם לא:** מהמחשב שלך (PowerShell), מהתיקייה של הפרויקט:

```powershell
# ארכוב הסשן
Compress-Archive -Path ".wwebjs_auth" -DestinationPath "wwebjs_auth.zip"

# העלאה לשרת (החלף IP ונתיב ל-.key)
scp -i "C:\path\to\your.key" -r index.js package.json .env.example README.md wwebjs_auth.zip ubuntu@132.145.xxx.xxx:~/
```

על השרת:

```bash
mkdir -p ~/whatsapp-morning && cd ~/whatsapp-morning
# אם העלית קבצים בודדים:
# (העבר אליה את index.js, package.json וכו' – או clone מ-git)
unzip ~/wwebjs_auth.zip
mv .wwebjs_auth ~/whatsapp-morning/   # אם unpack יצר תיקייה כאן
```

**אם עשית clone מ-git:** על השרת אחרי `git clone`:

```bash
cd ~/whatsapp-morning-parents   # או איך שקראת ל-repo
unzip ~/wwebjs_auth.zip
# אם ה-zip יצר .wwebjs_auth כאן – מושלם. אחרת mv כמו למעלה.
```

---

## שלב 6: יצירת .env על השרת

על ה־VM:

```bash
cd ~/whatsapp-morning-parents   # או ~/whatsapp-morning
nano .env
```

הוסף (עם המספרים האמיתיים):

```
PARENTS_WHATSAPP_NUMBER_MOM=972XXXXXXXXX
PARENTS_WHATSAPP_NUMBER_DAD=972XXXXXXXXX
```

שמירה: **Ctrl+O**, **Enter**, **Ctrl+X**.

---

## שלב 7: התקנה והרצה עם PM2

על ה־VM:

```bash
cd ~/whatsapp-morning-parents
npm install
sudo npm install -g pm2
pm2 start index.js --name whatsapp-morning
pm2 save
pm2 startup
```

בסוף `pm2 startup` יופיע שורת פקודה עם `sudo` – **הרץ אותה** כמו שמופיע (כדי שהבוט יעלה אחרי אתחול השרת).

בדיקה:

```bash
pm2 status
pm2 logs whatsapp-morning
```

אמור לראות "מחובר ל-WhatsApp" (הסשן שהועלה עובד).

---

## שלב 8: שעון ישראל

כדי שההודעה תישלח ב־07:00 לפי שעון ישראל:

```bash
sudo timedatectl set-timezone Asia/Jerusalem
```

---

## פקודות שימושיות

```bash
pm2 logs whatsapp-morning   # צפייה בלוגים
pm2 restart whatsapp-morning
pm2 stop whatsapp-morning
```

---

## בעיות נפוצות

- **"Cannot find module"** – הרץ `npm install` בתיקיית הפרויקט על השרת.
- **הבוט מתנתק / דורש QR שוב** – וודא ש־`.wwebjs_auth` נמצאת **בתוך** תיקיית הפרויקט (אותו תיקייה שבה `index.js`).
- **שעה לא נכונה** – `sudo timedatectl set-timezone Asia/Jerusalem`.
- **זיכרון (1 GB)** – ה־Micro מתאים; אם יהיו קריסות נסה להקטין עם `NODE_OPTIONS=--max-old-space-size=512 pm2 start ...`.
