# ev-sahibi-veri

Ev Sahibi Asistanı uygulamasının kullandığı herkese açık veriler. Kişisel veri içermez.

## tufe/v1.json

TÜFE 12 aylık ortalama değişim oranları (kira artış üst sınırı, TBK 344).
Kaynak: TÜİK Tüketici Fiyat Endeksi haber bültenleri.

Her satır:

- `ay`: oranın ait olduğu TÜFE ayı (`YYYY-MM`). Bu oran bir sonraki ay yenilenen kiralara uygulanır.
- `oranBp`: oran, baz puan cinsinden tam sayı. %34,88 → `3488`.
- `revizyon`: düzeltme sayacı. İlk yayında `0`.
- `kaynak`: oranın okunduğu TÜİK bülteninin adresi.

Kurallar:

- Sadece TÜİK bülteninden doğrulanmış oran eklenir.
- Yanlış yayınlanmış bir oranı düzeltmek için `oranBp` düzeltilir ve `revizyon` bir artırılır.
  Uygulama, kayıttakinden büyük revizyonu görünce oranı günceller; eşit ya da küçük revizyona dokunmaz.
