# CSE 472 · Information Systems Security

Bilgisayar Mühendisliği, 4. sınıf. [HW2](assignments/hw2/web-crawler/README.md) bu çalışma dizisinin kaynağıdır. Depoda haftalık ders planı, öğretim üyesi, değerlendirme bilgisi, kitap, slayt veya sınav belgesi bulunmuyor.

## Önerilen çalışma sırası

1. Ortam değişkenlerinden hangi bilgilerin okunduğunu belirleyin (credentials).
2. Salt okunur istemcinin yetki sınırını çizin (read-only access).
3. Gönderi alanlarını kullanım amacına göre seçin (data minimization).
4. SQL komutu ile değerleri ayırın (parameter binding).
5. Tekrarlı kayıtları ve kısmi yazmayı inceleyin (transaction).
6. Gönderi puanlarını ve duygu etiketlerini yorumlayın (polarity).

## Yerel inceleme

`assignments/hw2/web-crawler/` içinde `sqlite3 -readonly reddit.db` ile örneği açın. Aşağıdaki sorgu satır sayısını, farklı bağlantıları ve boş gövdeleri sayar.

```sql
SELECT COUNT(*), COUNT(DISTINCT permalink), SUM(selftext = '')
FROM RedditSubmissions;
```

Örnekte sonuç 50, 50 ve 7. Bu inceleme için Reddit hesabı veya ağ bağlantısı gerekmez.
