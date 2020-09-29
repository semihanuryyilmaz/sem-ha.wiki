1)Tablolar arasi iliskiyi bir ornek ile aciklar misin?

Cevap: Bu model, bir veya daha fazla veri düzenler tablo (ya da "bağıntılar") arasında sütunlar ve satırlar her satır tanımlayan bir anahtar ile,. Sıralar da denir kayıtlar veya tuplelar . Sütunlar da özellikleri denir. Genel olarak, her tablo / ilişkisi, bir (örneğin, müşteri ya da bir ürün olarak) "varlık türü" temsil eder. Satır ve (örneğin adres veya fiyat gibi) o örneğe atfedilen değerleri temsil eden sütunlar (örneğin, "Lee" veya "sandalye" gibi) varlığın bu tür örneklerini temsil etmektedir.

 KAYNAK : https://tr.qwe.wiki/wiki/Relational_database

2) SQL nedir? PL/SQL nedir? arasindaki farklar nelerdir?

Cevap : İkisi arasındaki temel fark, değişkenleri, saklı prosedürleri ve fonksiyonları nasıl ele aldıklarıdır. PL/SQL daha karmaşık ve daha güçlü olduğu söylenebilir.

SQL NEDİR? SQL, verileri yönetmek ve tasarlamak için kullanılan bir dildir. SQL, kendisi bir programlama dili olmamasına rağmen birçok kişi tarafından programlama dili olarak bilinir. SQL herhangi bir veri tabanı ortamında kullanılan bir alt dildir

PL/SQL NEDİR? PL/SQL, Oracle tarafından geliştirilen Oracle veritabanı sistemlerine özel dildir. Oracle veri tabanı sistemlerinde tetikleyici ve Saklı yordam yazmak üzere geliştirilmiş temel sql komutlarının yanında 

3)Veritabaninda normalizasyon nedir? 1, 2 ve 3 tip normalizasyon nedir ornekle aciklar misin?

Cevap: Tablo ve Bileşenleridir

Tablo : Konuya ait verilerin tutulduğu satır ve sütunlardan oluşan ve İlişkili bilgilerin mantıksal olarak gruplanıp tutulduğu yapıdır.

Kayıt: Tablodaki satırlara denir.

Birinci anahtar: Tablodaki benzersiz kayıtlar elde etmemizi sağlayan sütuna denir.

Yabancı anahtar: Bir tabloda benzersiz kayıt oluşturmayı sağlayan sütunun diğer tabloda bir sütun olarak bulunma haline denir.

1NF: Tekrarlanan sütun gruplarını ortadan kaldırmak

Kompozit olarak birincil anahtar oluşturmak

2NF: Anahtar özelliğine sahip olmayan tüm sütunlar birincil anahtara tam bağımlı olmalı

Buna göre tablolar bölünmeli

3NF: Kısmi bağımlılık tamamen ortadan kaldırılmalı.
 
KAYNAKÇA :https://www.yazilimkodlama.com/sql-server-2/normalizasyon-kurallari/
