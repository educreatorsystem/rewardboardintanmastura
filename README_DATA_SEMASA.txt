REWARD BOARD – TREASURE ISLAND + SOUND + LIVE GOOGLE SHEET

SUMBER NAMA/KELAS
CSV: https://docs.google.com/spreadsheets/d/e/2PACX-1vTQ1ShTAryjeSx6fBYRd1pFL6xbj-rKQvV6f0x4uuL20NfqpOrrIzlvtT028zvGID8lGWZhJnPoImvl/pub?gid=0&single=true&output=csv
Susunan kolum: KELAS, NAMA MURID

BACKEND GOOGLE SHEET
Sheet ID: 1KNIocQY5cS6Vm4egq9Iv9h1YINmzhWLZtaiLsyVe3FA
Apps Script: https://script.google.com/macros/s/AKfycbybdRsbOvaS_dJfKVW4CqudBdA3tOnHIW9giqOsW7-DwTBRc8Du7_1t_zb8xmHeSxCUYA/exec

ALIRAN DATA
1. Nama murid dan kelas dibaca terus dari CSV published.
2. Skor/kumpulan dibaca semula dari Google Sheet melalui Apps Script getState.
3. Perubahan ganjaran dihantar ke Apps Script dan disimpan ke Google Sheet.
4. Paparan diselaraskan secara berkala dengan data semasa backend.

DEPLOY
- GitHub: ganti index.html, app.js dan styles.css.
- Apps Script: ganti Code.gs, kemudian Deploy > Manage deployments > Edit > New version > Deploy.
- Execute as: Me. Who has access: Anyone.
