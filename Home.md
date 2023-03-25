# Welcome to the tipsen2 wiki!

## Otomasi Absen Sipadung dengan menggunakan [node-cron](https://nodecron.com/node-cron/) dan [puppeeter](https://pptr.dev/)

## Cara Kerja
1. Puppeeter berfungsi sebagai headless browser yang berjalan di server
2. node-cron berguna untuk melakukan cron job
3. Puppeeter akan berjalan 9 menit sebelum sesi dimulai (trigger dengan cron job)

## Report

|          | rate | avg time (detik) |        |
|:--------:|------|----------|---------|
| week 2 | 4/4  | 23       |        |
| week 3 | 5/5  | 25.6     |        |
| week 4 |   | | server sipadung error |
| week 5 | 8/8  | 23.1     |        |
| week 6 | 5/7  | 16.3         | 2x ganti selector |
| week 7 | 5/7  | 41           | idk |

## Instalasi
1. Fork
2. Deploy di [railway](https://railway.app/)   (dapat berjalan selama 21 hari perbulannya)
3. Isi Environment
   ```
   SITE="website perkuliahan"
   NIM="your_nim"
   PASSWORD="your_password"
   ```
