# 📱 Shopify PWA — Setup Guide (Hindi)

## Aapka PWA Ready Hai! 3 Files Hain:
- `index.html` — Main app
- `manifest.json` — App identity (naam, icon, color)
- `sw.js` — Offline support

---

## 🚀 Step 1: Free Hosting Setup (GitHub Pages)

### A) GitHub Account Banao
1. https://github.com jaayein
2. "Sign Up" karein (free)

### B) New Repository Banao
1. Green "New" button dabao
2. Repository naam: `my-fashion-store` likhein
3. "Public" select karein
4. "Create repository" dabao

### C) Files Upload Karein
1. "uploading an existing file" link dabao
2. Teeno files drag & drop karein:
   - index.html
   - manifest.json
   - sw.js
3. "Commit changes" dabao

### D) GitHub Pages On Karein
1. Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: "main" select karein
4. Save dabao
5. 2-3 minute mein aapka URL milega:
   `https://aapka-username.github.io/my-fashion-store/`

---

## ✏️ Step 2: Store Ka Naam Change Karein

`index.html` file mein yeh 3 jagah apna asli naam likhein:
- Line mein `My Fashion Store` → Apna store naam
- `manifest.json` mein bhi naam badlein

---

## 🖼️ Step 3: App Icon Banao (Important!)

1. https://favicon.io/favicon-generator/ jaayein
2. Apna store naam likhein, color #1a56db set karein
3. Download karein
4. `icons` folder banao apni files mein
5. 192x192 aur 512x512 PNG icons upload karein

---

## 📱 Step 4: Phone Pe Install Test Karein

### Android (Chrome):
1. Apna GitHub Pages URL Chrome mein kholein
2. 3 dots menu → "Add to Home Screen"
3. "Install" dabao
4. ✅ App aapke phone pe install ho gayi!

### iPhone (Safari):
1. Safari mein URL kholein
2. Share button (box with arrow) dabao
3. "Add to Home Screen" dabao
4. ✅ Done!

---

## 🔧 Customization Tips

### Store URL Change Karna:
`index.html` mein line dhundhein:
```
const STORE_URL = 'https://3dbf40-02.myshopify.com';
```
Yahan apna actual Shopify URL daalein.

### Color Change Karna:
`index.html` mein `:root` section mein:
```css
--primary: #1a56db;  /* Main blue color */
```
Apna pasandida color hex code daalein.

### Store Naam:
"My Fashion Store" ko apne asli store naam se replace karein.

---

## ❓ Common Issues

**Q: Install prompt nahi aa raha?**
A: HTTPS zaroori hai. GitHub Pages automatically HTTPS deta hai.

**Q: Shopify store open nahi ho raha?**
A: Shopify ke security settings mein "Allow iframe embedding" on karein.
Settings → Online Store → Preferences

**Q: App icon nahi dikh rahi?**
A: `icons/icon-192.png` aur `icons/icon-512.png` files upload karein.

---

## 📞 Need Help?
Is guide ko Claude ko dikhao aur poochho — main aur help karunga!
