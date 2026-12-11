# Patang Baazi 🪁

Rooftop kite-fight game (video jaisa): PLAY NOW -> kite + manja select -> COMO JOGAR -> gameplay.

## Controls
- **Tap** = patang us taraf jaata hai (camera bhi pan hota hai)
- **Swipe Down** = Pull Line (patang paas aata hai, dor kaatne ki power badhti hai)
- **Swipe Up** = Send Line (patang door jaata hai)
- **ZOOM** (left neeche) = zoom in / out
- Keyboard (PC): A/D ya Left/Right = move, W/Up = send, S/Down/Space = pull

## GitHub se APK banana (0 error wala tarika)
1. GitHub par naya repo banao (Public ya Private, dono chalte hain).
2. Is zip ke **andar ki saari files aur folders** (`.github`, `app`, `build.gradle`, `settings.gradle`, `gradle.properties`, ...) repo me upload/push karo. Folder `patang-baazi` ko khud nahi, uske andar ka content repo ke root par hona chahiye.
   - Dhyan rakho: `.github` folder hidden hota hai, usse bhi upload karna hai.
3. Branch ka naam `main` ya `master` rakho. Push hote hi **Actions** tab me "Build APK" apne aap chalega (ya Actions -> Build APK -> Run workflow).
4. 3-5 minute baad us run me neeche **Artifacts -> PatangBaazi-debug-apk** download karo.
5. Zip kholo, andar `app-debug.apk` hai. Phone me install karo ("Install unknown apps" allow karna padega).

## Web par chalana
`app/src/main/assets/index.html` ko browser me khol do, ya GitHub Pages par daal do.
