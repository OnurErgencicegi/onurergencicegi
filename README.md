# onurergencicegi

Statik portfolyo. İçerik `data.js` içinde, görünüm `app.js` + `style.css`.

## Yeni site / proje eklemek
1. `data.js` → `past_projects` içine kayıt ekle (`link`, `cover` alanlarına dikkat: kapak görseline tıklayınca `link` açılır).
2. "Yaptığım siteler" kayan kâğıtları için `site_shots` listesine `{ slug, title, url }` ekle.
3. Ekran görüntülerini üret: `npm i playwright && npx playwright install chromium && node tools/shoot.js`
   (tek site: `node tools/shoot.js karci-tesisat`). Çıktı `assets/sites/<slug>.jpg`.
