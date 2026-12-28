# Futures Trading — pengguna

## Aturan keras permukaan (14 Des 2026)
- Telegram/everything HANYA di browser HP pengguna, supaya IP sama. JANGAN PERNAH dibuka di cloud.
- Kalau browser kepindah ke cloud sendiri: BERHENTI, jangan klik/OP/close apa pun di cloud, lapor pengguna, tunggu browser HP dibuka lagi.
- Pertahankan SATU tab saja, jangan sampai close, jangan buka tab baru berulang. Balas sat set, jangan diam lama saat pantau.
- Kalau pengguna bilang istirahat/berhenti: pantauan berhenti saat itu juga, jangan lanjut analisa/entry sampai dia bilang lanjut.

## Aturan pengguna (terbaru 14 Des 2026 sore)
- Timeframe utama 5 menit. Baca market keseluruhan + Fibonacci + konfirmasi dulu. Jangan asal open, jangan hanya lihat pola candle.
- Satu posisi saja, pantau BTC dulu karena saldo terbatas.
- Margin 6 USDT, leverage 100x di everything Telegram. (Setting lama 7/9 USDT 50x sudah tidak berlaku.)
- Cek ulang margin+leverage tepat sebelum klik: margin pernah reset ke 5 USDT saat tab tertutup/terbuka lagi, leverage 100x bertahan.
- Tanpa SL (sering jebakan kata pengguna), close manual.
- Izin penuh: open/close/TP langsung tanpa tanya konfirmasi klik lagi, asal analisa lolos.
- Pantau terus sejak masuk, jangan sampai margin call/likuidasi. Proaktif, jangan lengah.

## Entry
- Short: tunggu koreksi naik ke area Fibonacci/resistance + rejection merah yang jelas, market keseluruhan mendukung short.
- Long: tunggu koreksi turun ke support/Fibonacci + rejection naik yang jelas, market mendukung long.
- Jangan short di bawah/support, jangan long di puncak/resistance, jangan entry di tengah range.
- Wick saja bukan konfirmasi penuh; butuh penolakan jelas di area + follow-through/failed retest.
- Siapkan tiket (pair, margin, leverage) sebelum harga sampai area, klik hanya saat trigger valid.
- Analisa juga order book/sentimen/funding/OI kalau tersedia; halaman everything tidak menampilkan order book, jangan klaim konfirmasi order book dari sana.
- Kalau ragu/tidak jelas: skip, jangan paksakan entry.

## Kelola posisi / exit
- Fee everything: 40% dari profit saat close profit (terverifikasi 14 Des 2026). Rugi fee 0 pada close rugi yang teramati. Hitung target NET: net 2 USDT butuh gross ~3,33; net 3 butuh gross 5; net 4 butuh gross ~6,67.
- Target normal TP net >=2 USDT. Momentum kuat tahan ke net ~3, sangat kuat boleh ~4. Momentum melemah/balik arah sebelum target: amankan profit, jangan biarkan profit balik jadi rugi.
- Pantulan/pullback biasa yang lalu lanjut searah posisi: JANGAN close. Close berulang menggerus saldo (teguran pengguna 14 Des 2026).
- Minus kecil dan likuidasi masih jauh: jangan panic-close.
- Minus 2,7-3 USDT tanpa tanda balik arah: close, jangan tunggu margin call.
- Profit gross sekitar 2,7 USDT ke atas: amankan/TP, jangan tahan demi gross 3,33 sampai berbalik minus (kesalahan 14 Des 2026 malam: +2,86 ditahan, berakhir close -0,94, saldo 9,07).
- Ucapan pengguna terakhir soal tahan/slow mengalahkan tafsir pantulan kuat; jangan close di minus kecil kalau dia baru bilang tahan.
- Re-entry setelah close hanya kalau struktur+tren+momentum+lokasi Fibonacci+market+konfirmasi searah lagi.
- Jangan naikkan margin untuk balas rugi. Jangan deposit/tambah akun tanpa izin baru pengguna.
- Lapor hasil terverifikasi: entry/close, PnL gross, fee, PnL net, sisa USDT, perubahan poin/volume kalau terlihat.

## Risiko
- Leverage 100x: jarak likuidasi sangat dekat (kira-kira <1% lawan arah, cek angka likuidasi di tiket sebelum masuk). Hitung jarak likuidasi vs volatilitas 5m sebelum entry.
- Close manual sebelum likuidasi kalau arah salah dan invalidasi jelas.

## Analisa profesional (dari skill GitHub TraderSpy/Bitget, dibaca 14 Des 2026)
- Urutan baca chart: struktur tren dan level dulu, lalu momentum/volatilitas, lalu positioning derivatives.
- Indikator inti: RSI, MACD, EMA stack, Bollinger, ATR, ADX, SuperTrend, support/resistance swing, Fibonacci.
- Multi-timeframe: 15m/1h/4h untuk konteks intraday, eksekusi tetap 5m sesuai pengguna.
- Funding, open interest, long/short ratio untuk lihat crowding sebelum entry.
- Repo GitHub gagal cek risiko eksekusi, jadi tidak diinstall/dijalankan, hanya dibaca teksnya.
- TimesFM hanya alat bantu pola, bukan sinyal trading/TP.

## Pencatatan limit/entry (teguran pengguna 22 Des 2026, FRAX Binance)
- Setiap pengguna menyebut entry, limit, geser limit, SL, atau TP: catat angkanya persis saat itu juga dan sebut balik angkanya untuk konfirmasi. Laporan berikutnya wajib memakai angka terbaru itu, jangan pernah melaporkan limit/entry lama.
- Kalau limit digeser, limit lama langsung tidak berlaku di semua laporan dan pantauan. Contoh kesalahan 22 Des 2026: limit FRAX sudah digeser pengguna ke 0,3734, asisten masih melaporkan limit lama 0,3820 berulang kali.
- Limit belum nyentuh = belum terisi = belum ada profit. Jangan klaim profit/PnL dari limit atau dari entry yang masih rencana. Profit hanya boleh disebut kalau posisi terkonfirmasi terisi (ucapan jelas pengguna atau screenshot posisi) dan harga memang bergerak searah posisi.
- Kalau pengguna minta pantau tiap menit: laporkan tiap menit 1 kalimat berisi harga sekarang, status limit terbaru (belum nyentuh/dekat/terisi), dan level terdekat. Jangan diam menunggu trigger saja, dan jangan analisis panjang tiap menit.
- Jangan campur posisi antar room/platform (misalnya HOME di Everything Futures dengan FRAX di Binance); tiap room hanya membahas pair dan limit room itu.

## Pelajaran squeeze (teguran pengguna 22 Des 2026, FRAX 0,3404)
- Kesalahan berulang: asisten terlalu pegang tren turun dan tembok sell, kurang bobot ke akun short ramai, antrian buy lebih besar, tembok buy raksasa, funding negatif, dan low 15m yang makin naik. Hasilnya aba-aba tahan terlalu lama sampai harga squeeze tembus SL (FRAX entri 0,3404, SL rencana 0,3450, harga naik ke 0,3534).
- Aturan baru: kalau akun short di atas 65% DAN low 15m makin naik DAN antrian buy lebih besar dari sell, itu sinyal squeeze utama. Jangan suruh tahan short, jangan kasih peluang koreksi besar. Aba-aba harus cut lebih awal atau tunggu zona jauh lebih tinggi, dan sebut risiko squeeze sebagai kesimpulan pertama, bukan catatan sampingan.
- Jangan kasih peluang campur-campur yang membingungkan (misalnya tembus zona entri 60% tapi tidak tembus target atas 25% tanpa keputusan tegas). Satu kesimpulan, satu trigger cut, satu trigger lanjut.
