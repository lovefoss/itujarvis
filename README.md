# itujarvis
---

Google arka ucu barındırmayan **HIZLI**, **KULLANICI DOSTU** ve açık kaynaklı, herkes için İTÜ Mobil alternatifi bir kampüs istemcisi. 

---

Uygulama kotlin ile tamamen android için yazıldı. iOS'u ileride düşüneceğim. Mustafa Polat'ın "github.com/pltmustafa/ITU-Superapp" reposundaki uygulamasından esinlenilmiştir. Yapımında maalesef yapay zeka kullanıldı. 

--- 

**GİZLİLİK**

ITU Jarvis kullanıcı verisini sadece kullanıcının cihazında tutar. Mahrem verileri ise cihazda şifreleyip tutar, kişilerin verileri üçüncü parti hiçbir yere verilmez, satılmaz, reklam ve pazarlama amaçlı kullanılmaz, hatta bu uygulamanın yazılma amacı buna tamamen terstir. Özellikle İTÜ'nün sonra tüm Türk üniversitelerinin kapalı kaynak, Google'ın ve Apple'ın özel mülkiyet arka uçlarını kullanan, eski görünüşlü ve hantal kampüs asistan uygulamalarından kurtulmak için yazıldı. 

Bu uygulama özgürdür, kullanıcıların özgürlüğüne ve veri mahremiyetine saygı duyar. 

İTÜ sunucuları hariç iki tane üçüncü parti sunuculardan veri çeker, bu verileri çekerken bu sunuculara hiçbir kişisel bilgi gönderilmez: 

- ITU Helper bunlardan biridir. 

- Not arama kısımlarında ise veriler Mustafa Polat'ın ("github.com/pltmustafa/ITU-Superapp-data") kendi uygulaması için oluşturduğu ve düzenli olarak güncellediği reposundan çeker, yani github'dan. 

---

**GÜVENLİK**

ITU-Superapp'ten farklı olarak düz HTTP bağlantıları reddedilir, mail bağlantısında TLS doğrulaması kullanılır.

Kişilerin kullanıcı adı ve şifresi kendi cihazında saklanırken Android Keystore'un anahtarıyla saklanır (AES-GCM şifrelemesi). Olası güvenlik açıklarını engellemek için şifrelenir. 

--- 




