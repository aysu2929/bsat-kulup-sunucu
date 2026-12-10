# Bilişim Kulübü Duyuru Sunucusu

Bu proje, Ubuntu üzerinde Nginx web sunucusu, Linux kullanıcı/grup izin yönetimi, Bash betik programlama ve `cron` zamanlanmış görevleri kullanılarak oluşturulmuş otomatik duyuru yayınlama sistemidir.

## Sistem ve Sunucu Yapılandırması

- **Web Sunucusu:** Nginx (`8028` portu üzerinden yayın yapar)
- **Web Kök Dizini:** `/srv/kulup`
- **Grup ve İzinler:** `kulup` grubu oluşturulmuş, dizin sahipliği `user:kulup` ve izinleri `775` (`drwxrwxr-x`) olarak ayarlanmıştır.
- **Güvenlik Duvarı (`ufw`):** Etkinleştirilmiş; SSH (`22/tcp`) ve web sunucusu (`8028/tcp`) bağlantıları dışındaki gelen trafik engellenmiştir.

## Otomasyon İşleyişi

- **`duyurular.txt`:** Kulüp duyurularının her satırda bir duyuru olacak şekilde tutulduğu metin dosyasıdır.
- **`duyuru.sh`:** `duyurular.txt` dosyasındaki satır sayısını ve güncel sistem tarih/saatini alarak `/srv/kulup/index.html` sayfasını otomatik üreten çalıştırılabilir Bash betiğidir.
- **`cron` Görevi:** `* * * * *` zamanlaması ile `duyuru.sh` betiğini her dakika otomatik çalıştırır. `duyurular.txt` dosyasına yeni bir satır eklendiğinde `http://localhost:8028` adresi müdahale gerekmeden güncellenir.

## Depo ve Kanıt Dosyaları

- `duyurular.txt` ve `duyuru.sh`: Duyuru kaynağı ve HTML üretim betiği
- `kanitlar/1-makine.txt`: Sistem ve donanım bilgileri
- `kanitlar/2-klasor.txt`: `/srv/kulup` dizin izinleri ve `kulup` grup bilgisi
- `kanitlar/3-nginx.txt` & `kanitlar/3-nginx-ayar.txt`: Nginx servis durumu ve `8028` port yapılandırması
- `kanitlar/4-cron.txt`: `crontab` kaydı ve otomatik üretilen HTML çıktısı
- `kanitlar/5-ag.txt`: Dinlenen port (`8028`) ve aktif `ufw` kuralları
