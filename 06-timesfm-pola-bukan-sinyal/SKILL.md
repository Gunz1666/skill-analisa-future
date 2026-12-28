# TimesFM 2.5 — Forecasting Deret Angka (Google Research)

Terinstall dan terverifikasi jalan di VM pengguna, 14 Des 2026.

## Apa ini
TimesFM = model AI Google Research untuk meramal angka berikutnya dari deret
angka lama (penjualan harian, views, harga, dll). Zero-shot: tidak perlu
training, kasih deret lama, langsung dapat ramalan + rentang quantile.

## Lisensi (PENTING)
- Kode repo github.com/google-research/timesfm: Apache-2.0.
- Weights sampai versi 2.5: Apache-2.0, bebas dipakai termasuk komersial.
- Weights 3.0: lisensi non-komersial, JANGAN dipakai untuk usaha pengguna.
- Karena itu kita pin paket `timesfm==2.0.2` dan checkpoint
  `google/timesfm-2.5-200m-pytorch` saja.

## Install (sudah terpasang)
- venv: `~/workspace/timesfm/venv` (Python 3.12, jangan cemari python sistem)
- torch CPU-only dari index pytorch.org/whl/cpu (hindari CUDA raksasa)
- `pip install "timesfm[torch]==2.0.2"`
- Ukuran: venv 1,1 GB, model 925 MB di cache HuggingFace
  (`~/.cache/huggingface/hub/models--google--timesfm-2.5-200m-pytorch`)
- RAM saat jalan: peak RSS ~1,6-2,0 GB. VM 7,8 GB total, cukup, tapi jangan
  jalankan barengan proses berat lain.
- Load model (sudah terunduh): ~7,5 detik. Inferensi 1 deret: ~1 detik CPU.

## Cara pakai (kode minimal)
```python
import numpy as np
import timesfm

model = timesfm.TimesFM_2p5_200M_torch.from_pretrained(
    "google/timesfm-2.5-200m-pytorch")
model.compile(timesfm.ForecastConfig(
    max_context=512, max_horizon=64,
    normalize_inputs=True,
    use_continuous_quantile_head=True,
    force_flip_invariance=True,
    infer_is_positive=True,
    fix_quantile_crossing=True,
))

deret = np.array([...], dtype=np.float32)  # angka lama, urut waktu
point, quantiles = model.forecast(horizon=7, inputs=[deret])
# point[0] = 7 angka ramalan; quantiles[0] shape (7,10):
# kolom 1=q10, 5=q50 (=point), 9=q90
```
Jalankan dengan: `~/workspace/timesfm/venv/bin/python script.py`
Contoh tes: `~/workspace/timesfm/test_forecast.py`

## Bukti tes 14 Des 2026
Input sintetis penjualan 30 hari (tren naik + lonjakan akhir pekan),
7 hari terakhir: 145,4 / 146,3 / 148,6 / 189,1 / 190,5 / 157,7 / 159,7.
Forecast 7 hari: 157,9 / 160,9 / 162,7 / 189,6 / 194,8 / 165,1 / 165,3.
Pola akhir pekan terbaca benar (lonjakan di hari ke-4 dan ke-5 ramalan).
q10-q90 tersedia sebagai rentang ketidakpastian.

## Kegunaan buat pengguna
- Ramal tren views/engagement konten IG/FB Pro per hari.
- Ramal penjualan/klik affiliate per hari buat stok dan jadwal posting.
- Baca pola harga sebagai alat bantu analisa tambahan.

## Batasan jujur
- Bukan jaminan: ramalan pola masa lalu, bukan kepastian masa depan.
- Untuk trading BUKAN sinyal beli/jual; harga crypto/saham jauh lebih acak
  dari penjualan toko. Jangan jadikan dasar order sendirian.
- Makin panjang dan bersih deret masukannya, makin masuk akal ramalannya.
  Deret sangat pendek (< belasan titik) hasilnya kasar.
- Interval data harus teratur (harian ya harian semua, jangan campur).
