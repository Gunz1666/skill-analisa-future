---
name: semua-skills-trading
description: Indeks master semua skill trading pengguna di VM, aturan memilih skill per tugas, batas read-only vs eksekusi/wallet, dan aturan mencatat setiap WIN terverifikasi terus-menerus ke JURNAL-WIN.md (lokal, tidak ikut diunggah). Pakai sebelum tugas trading apa pun.
---

# Semua Skills Trading — Master Indeks (pengguna)

Dibuat 26 Des 2026 19:34 WIB atas perintah pengguna: "Install dulu semua skills treding nya simpan yang win terus".
Lokasi VM saja, bukan HP. Skill ini indeks + aturan jurnal, bukan izin trading/order/wallet.

## Aturan keras
- pengguna trading sendiri. asisten analisa + pantau saja, kecuali izin eksekusi terpisah yang eksplisit per tugas.
- Skill eksekusi/wallet TIDAK boleh dijalankan tanpa izin terpisah yang menyebut aksi, akun/platform, dan batas risiko. Tidak ada wallet/key/deposit/order dari skill ini.
- HyperGrok read-only saja: tanpa API wallet, tanpa key, tanpa order, tanpa deposit.
- TimesFM hanya baca pola, BUKAN sinyal trading/TP.
- Repo yang gagal cek risiko eksekusi tetap dokumentasi saja: dibaca teksnya, tidak diinstall/dijalankan ulang. Skill blocked tetap blocked.
- Pantauan TradingView yang sedang berjalan tidak ditutup/diganggu oleh pekerjaan skill.
- Satu kali klik izin saja: langkah yang memicu kartu izin beruntun tidak dimulai.

## Inventaris terverifikasi 26 Des 2026
Total 28 file SKILL.md terbaca: 11 skill utama + 17 subskill HyperGrok.
Duplikat nama ditemukan: `technical-analysis` dipakai Bitget dan TraderSpy. Keduanya sumber berbeda, jangan digabung/dihapus; sebut sumbernya saat memakai.

### Analisa / read-only (boleh dipakai untuk analisa)
| Skill | Path | Pakai untuk |
|---|---|---|
| Crypto Pro Trading | `../crypto-pro-trading/SKILL.md` | Kerangka utama baca market: struktur, order book, taker flow vs reaksi harga, positioning, funding/OI, likuidasi, dislokasi |
| Futures Trading | `../futures-trading/SKILL.md` | Aturan futures pengguna, pantauan per menit, pencatatan entry/limit/SL/TP, pelajaran squeeze/pump/STRK |
| Bitget Technical Analysis | `../github-futures/bitget-technical-analysis/SKILL.md` | 23 indikator teknikal. Dokumentasi/analisa saja, jangan jalankan script/MCP tanpa cek risiko + izin |
| TraderSpy Technical Analysis | `../github-futures/traderspy-technical-analysis/SKILL.md` | 19 indikator + funding/OI/positioning. Dokumentasi/analisa saja, hemat kuota, jangan jalankan tool tanpa izin |
| HyperGrok (wrapper) | `../hypergrok/SKILL.md` | Meja trading Hyperliquid read-only, 7 role, tiket + risk review, post-trade review |
| Report Prediction Market Trades | `../report_prediction_market_trades/SKILL.md` | Laporan fill/settlement prediction market: requested vs filled, expiry, rekonsiliasi saldo |
| TimesFM | `../timesfm/SKILL.md` | Ramalan pola deret angka saja, bukan sinyal |
| Zayro | `../zayro/SKILL.md` | Pengetahuan perpetual testnet GIWA Sepolia, read-only; connect wallet/deposit = izin terpisah |
| Brave Browser | `../brave-browser/SKILL.md` | Pengetahuan browser DApp + wallet; import wallet/seed hanya pengguna sendiri, jangan pernah minta seed/key |

### Subskill HyperGrok (17, semua di bawah aturan read-only wrapper)
Di `../hypergrok/skills/<nama>/SKILL.md`:
desk-execution-protocol, desk-incident-response, desk-monitoring, desk-operating-model,
desk-post-trade-review, desk-risk-limits, desk-strategy-lab, desk-trade-lifecycle,
hypergrok-bootstrap, hyperliquid-account, hyperliquid-advanced, hyperliquid-api-reference,
hyperliquid-market-data, hyperliquid-orders, hyperliquid-positions, hyperliquid-setup,
hyperliquid-websocket.
Catatan: subskill yang namanya soal order/posisi/akun/setup tetap TIDAK dijalankan untuk aksi nyata; hanya dibaca sebagai pola tiket/risk/review selama mode read-only.

### Eksekusi / wallet (DILARANG jalan tanpa izin terpisah)
| Skill | Path | Kenapa dikunci |
|---|---|---|
| Execute Short Horizon Prediction Trades | `../execute_short_horizon_prediction_trades/SKILL.md` | Eksekusi trade prediction market; hanya bila pengguna memerintahkan eksekusi itu secara eksplisit per tugas |
| Binance Agentic Wallet | `../binance-agentic-wallet/SKILL.md` | Wallet/sign/swap/order/transfer/approval; jangan sign-in, jangan jalankan CLI, tanpa izin terpisah |

## Memilih skill per tugas
- Analisa futures Binance / pantauan posisi pengguna: futures-trading + crypto-pro-trading dulu. Indikator tambahan: Bitget/TraderSpy sebagai dokumentasi pola, sebut sumber.
- Kesimpulan arah/jebol/koreksi: crypto-pro-trading (flow vs reaksi harga penentu, positioning = bahan bakar, funding ekstrem = skip).
- Hyperliquid / tiket / risk / review: hypergrok, mulai desk-operating-model, lalu desk-risk-limits + desk-post-trade-review.
- Prediction market laporan hasil: report_prediction_market_trades. Eksekusi: execute_short_horizon_prediction_trades hanya dengan perintah eksekusi eksplisit.
- Pola deret angka: timesfm, selalu label bukan sinyal.
- Zayro/Brave: pengetahuan saja sampai pengguna sendiri yang connect/approve di browsernya.
- Wallet Binance: binance-agentic-wallet terkunci, jangan dibuka untuk aksi tanpa izin terpisah.

## Aturan "simpan yang win terus"
Jurnal: `JURNAL-WIN.md (lokal, tidak ikut diunggah)` di folder ini. Setiap WIN terverifikasi wajib dicatat terus-menerus, di turn yang sama saat buktinya masuk. Loss juga dicatat sebagai pelajaran supaya pola win tidak bias.

Yang boleh masuk "win terverifikasi" hanya bila ada bukti salah satu:
- ucapan jelas pengguna bahwa TP/profit kena, dengan angka yang ia sebut, atau
- screenshot posisi/history yang menunjukkan exit/PnL, atau
- settlement/fill record platform.

Bukan win, jangan dicatat sebagai win:
- limit belum fill, limit baru tersentuh di data publik,
- TP tersentuh wick di chart publik tapi eksekusi akun belum terkonfirmasi,
- harga melewati TP rencana padahal posisi/limit belum terkonfirmasi terisi,
- profit dari entry yang masih rencana.

TP disebut pengguna tapi exit/jumlah belum lengkap: masuk bagian "TP disebut, data belum lengkap", jangan dikarang jumlahnya. Naik ke "win terverifikasi" hanya setelah bukti lengkap masuk.

Format tiap catatan:
- Tanggal/jam WIB:
- Simbol/platform:
- Arah: long/short/up/down
- Entry:
- SL:
- TP:
- Exit:
- PnL terverifikasi:
- Setup/skill yang dipakai:
- Bukti: ucapan pengguna / screenshot / settlement (sebut jamnya)
- Pelajaran yang diulang: pola apa yang membuat win, syarat apa yang harus ada lagi sebelum pola dipakai ulang

Aturan pakai ulang pola win:
- Pola win hanya diulang bila syaratnya muncul lagi lengkap: struktur + level berhenti + flow vs reaksi harga + positioning/funding tidak melawan. Satu syarat hilang = skip.
- Jangan menaikkan size/margin untuk mengejar atau membalas. Win dicatat untuk mengulang proses, bukan untuk memperbesar risiko.
- Proses dan hasil dinilai terpisah: win dari proses buruk tetap dicatat proses buruknya; loss dari proses benar tidak mengubah aturan sendirian.

## Pola yang terbukti membantu (dari futures-trading + crypto-pro-trading)
- Short hanya di retest area jebol/tembok ask yang benar menahan, setelah ditolak; TP bertahap di bid wall berikutnya (contoh STRK 25 Des 2026).
- Buyer agresif dominan tapi harga diam/turun = buyer diserap, distribusi, mendukung short. Seller agresif dominan tapi harga diam/naik = absorption, mendukung long. Reaksi harga penentu, bukan flow sendirian.
- Entry di level harga benar berhenti/tembok nahan/retest ditolak, bukan di tengah range, bukan di low untuk short, bukan di puncak untuk long.
- Close candle/hold yang mengkonfirmasi jebol atau reclaim, wick saja bukan konfirmasi.
- Amankan profit saat momentum melemah, jangan biarkan profit balik jadi rugi. TP di tembok/likuidasi lawan.
- Catat entry/limit/SL/TP persis saat disebut, sebut balik angkanya, angka terbaru menggantikan lama.

## Pola kalah yang dilarang diulang
- Short ke funding sangat negatif + short ramai + top trader long: squeeze, limit di bawah high sebelumnya dilindas (AT 26 Des 2026, BIRB 25 Des 2026, FRAX 22 Des 2026).
- Long pullback di tengah pump vertikal + funding ekstrem negatif + seller agresif dominan + dislokasi perp/spot: distribusi, skip dua arah (LAYER 22 Des 2026, lose $20).
- Limit long buta di tengah koreksi koin baru naik besar hanya karena buyer sesaat menang + tembok bid; tembok bisa dicabut/dimakan (STRK 25 Des 2026).
- Geser limit mengejar harga supaya cepat fill (DIA lesson), add/average/margin untuk balas rugi, revenge entry setelah loss/likuidasi.
- Menahan profit besar sampai berbalik minus; panic-close minus kecil saat likuidasi jauh dan struktur belum batal.
- Klaim profit dari limit belum fill atau TP tersentuh data publik saja.
