# itujarvis
---

Google arka ucu barındırmayan **HIZLI**, **KULLANICI DOSTU** ve açık kaynaklı, herkes için İTÜ Mobil alternatifi bir kampüs istemcisi. 

---

Uygulama kotlin ile tamamen android için yazıldı. iOS'u ileride düşüneceğim. Mustafa Polat'ın "https://github.com/pltmustafa/ITU-Superapp" reposundaki uygulamasından esinlenilmiştir. Yapımında maalesef yapay zeka kullanıldı. 

--- 

### GİZLİLİK VE GÜVENLİK

Bu uygulama gizlilik ve güvenliğe önem verir. 

**GİZLİLİK**

ITU Jarvis kullanıcı verisini sadece kullanıcının cihazında tutar. Mahrem verileri ise cihazda şifreleyip tutar, kişilerin verileri üçüncü parti hiçbir yere verilmez, satılmaz, reklam ve pazarlama amaçlı kullanılmaz, hatta bu uygulamanın yazılma amacı buna tamamen terstir.

Özellikle İTÜ'nün sonra tüm Türk Üniversiteleri'nin kapalı kaynak, eski görünüşlü ve hantal kampüs asistan uygulamalarından kurtulmak için yazıldı. 

Aynı zamanda Google Play Store kullanmak istemeyip F-Droid gibi alternatif özgür mağazalar kullanmak isteyenler için de güzel bir seçenek. İleride F-Droid'de yayınlayacağım.

Bu uygulama özgürdür, kullanıcıların özgürlüğüne ve veri mahremiyetine saygı duyar. 

İTÜ sunucuları hariç iki tane üçüncü parti sunuculardan veri çeker, bu verileri çekerken bu sunuculara hiçbir kişisel bilgi gönderilmez: 

- ITU Helper bunlardan biridir. 

- Not arama kısımlarında ise veriler Mustafa Polat'ın ("https://github.com/pltmustafa/ITU-Superapp-data") kendi uygulaması için oluşturduğu ve düzenli olarak güncellediği reposundan çeker, yani github'dan.

---

ITU-Superapp'ten farklı olarak:

- Google Maps yerine MapLibre kullanılır ve uygulama içine entegredir, ring haritası içinse de WebView kullanılmaz.

- Konum ve diğer uygulamaların üzerinde gösterme gibi gereksiz izinler istemez.

- Bildirim için firebase veya google kullanılmaz. Kullanıcının değiştirebileceği şekilde periyodik sorgulamalarla yenilikler arar ve bildirim gerekirse gösterir.

---

**GÜVENLİK**

ITU-Superapp'ten farklı olarak:

- Düz HTTP bağlantıları reddedilir,

- Mail bağlantılarında TLS doğrulaması kullanılır, Javascript kapalıdır ve engellidir. Mail için JS'ye gerek yok. 

- Kişilerin kullanıcı adı ve şifresi kendi cihazında saklanırken Android Keystore'un anahtarıyla saklanır (AES-GCM şifrelemesi). Olası güvenlik açıklarını engellemek için şifrelenir.

- Kart kaydetme kısmında CVV kaydedilmez.

- Uygulamadan çıkış yapınca (kapatınca değil, çıkış yap'a basınca) bütün kişisel veriler, kart bilgileri vs. cihazdan silinir.

- Telefon yedeklemesinde uygulama verileri yedeklere girebiliyordu, artık yok. 

--- 




