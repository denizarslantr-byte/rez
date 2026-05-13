# Piano Deri V5.9 — Operasyon + Personel + İptal Sistemi

Bu sürümde istenen son düzenlemeler yapıldı.

## Eklenenler

### Merkez Ana Ekran
- Her rezervasyonda:
  - Kaydet
  - Düzelt
  - İptal
  tuşları var.
- Program iptal edilince STATUS = CANCELLED olur.
- İptal bilgisi otel panelindeki Rezervasyonlarım ekranında da görünür.
- Rezervasyonda Tezgahtar 1 / 2 / 3 / 4 seçimi ana ekrana eklendi.
- Tezgahtar atanıp Kaydet basılınca personel boşta listesinden düşer.
- Programda olan personeller ayrı listede görünür.
- İzinli personeller ayrı listede görünür.

### İzinli Personel
- Günlük izin girişi için ayrı ekran var.
- Tarih seçilir.
- Personel seçilir.
- İzinli yap / izni kaldır işlemi yapılır.
- İzinli personel o gün atama listesinde görünmez.

### Otel Paneli
- Otel kullanıcısı kendi rezervasyonlarını görür.
- Merkez iptal ederse otel tarafında CANCELLED görünür.
- Otel tarafında iptal edilen kayıt silinmez, durum değişir.

## Sheet Başlıkları

### Reservations
ID | DATE | TIME | HOTEL | PAX_ADULT | PAX_CHILD | NATION | NOTES | STATUS | KART | AYAK | TEZGAHTAR_1 | TEZGAHTAR_2 | TEZGAHTAR_3 | TEZGAHTAR_4 | GIRDI | CIKTI | CREATED_AT | UPDATED_AT
