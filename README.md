# 📱 android-browser

GitHub Actions par **Android phone/tablet chalao, aur use kisi bhi browser me kholo** — bina koi app install kiye, bina RDP ke.

Windows wali repo ([windows-browser](https://github.com/Jitujoshi71/windows-browser)) ki tarah hi kaam karta hai: GitHub ka cloud computer Android emulator chalata hai, uski screen noVNC se browser me dikhti hai, aur Cloudflare Tunnel se ek public link milta hai.

## Kaise chalaye

1. **Pehle ek baar:** Repo ke **Settings → Secrets and variables → Actions** me `VNC_PASSWORD` naam ka secret banao — **6–8 characters, sirf letters aur digits**. Yehi password browser me phone kholte waqt maanga jayega.
2. **Actions tab** → **Android Phone in Browser** → **Run workflow**.
3. **Phone / tablet model chuno** (dropdown):
   - `pixel_8` — Pixel 8
   - `pixel_8_pro` — Pixel 8 Pro
   - `pixel_9` — Pixel 9
   - `pixel_9_pro` — Pixel 9 Pro
   - `pixel_9_pro_xl` — Pixel 9 Pro XL
   - `pixel_9_pro_fold` — Pixel 9 Pro Fold
   - `pixel_tablet` — Pixel Tablet
4. **Android version chuno:** `35` = Android 15 (default), `34` = Android 14.
5. **Kitne ghante** chalana hai chuno (max 6) → **Run workflow** dabao.
6. Kuch der me run ke **summary** aur **logs** me ek link milega — `https://....trycloudflare.com`.
7. Link kholo → **Connect** → VNC password daalo → phone ki screen dikhegi.
8. **Play Store** kholo aur **apne Google account se sign in karo** — apps install karo, use karo.

## Kya milta hai

- **Android 15** (API 35) emulator, **Play Store ke saath** (`google_apis_playstore` image).
- Chune hue model ka look — emulator usi model ki skin (frame) ke saath khulta hai.
- Poora Android: Settings, Chrome, Play Store, apps install kar sakte ho.
- Link kisi bhi device/browser se khulta hai — phone, tablet, laptop.

## Sachchai — pehle padh lo

- **Slow chalega.** GitHub ke runners par KVM (hardware acceleration) nahi milta, isliye emulator software mode me chalta hai. Boot me **5–15 minute** lag sakte hain aur phone thoda laggy hoga. Real phone jaisa smooth nahi hoga.
- **Free minutes:** Linux runner 1x rate leta hai — 6 ghante ka run = **360 free minutes** (mahine ke 2,000 free minutes me se).
- **Sab kuch temporary hai.** Run khatam hote hi machine delete ho jati hai — installed apps, Play Store sign-in aur saara data khatam. Har run par **naya link** milta hai.
- **Play Store sign-in tumhe khud karna hai** — apne Google account se, browser me hi.
- Emulator kabhi-kabhi "uncertified device" keh sakta hai — zyada tar apps phir bhi install ho jati hain.
- **Samsung models nahi hain** — emulator me sirf Google ke official device definitions (Pixel) milte hain, isliye Samsung Galaxy ka exact frame/skin nahi diya ja sakta. Pixel models + Pixel Tablet available hain.

## Kaise kaam karta hai

```
Android Emulator (API 35, Play Store image, model skin)
        ↓  screen X display par
Xvfb :99  →  x11vnc :5900 (VNC password protected)
        ↓
websockify + noVNC :6080
        ↓
Cloudflare Tunnel (trycloudflare) → public https link
```

- `VNC_PASSWORD` secret check (6–8 chars) → packages install (JDK 17, Xvfb, x11vnc, noVNC, websockify, cloudflared) → Android SDK cmdline-tools → system image + emulator install → AVD banta hai (chuna hua model) → emulator boot (SwiftShader software GPU) → lock screen unlock + animations off → VNC/noVNC → tunnel link logs + summary me → keep-alive loop (chune hue ghante tak).

## Band karna

Run ko **Actions tab se cancel** kar do — machine turant delete ho jayegi aur link band ho jayega.
