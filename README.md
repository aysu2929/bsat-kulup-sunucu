# Bilişim Kulübü Duyuru Sunucusu

- **Hazırlayan:** Aysu Tarım
- **Yayın Portu:** 8028

## Yapılan Adımlar

- **Adım 1 (Makine Bilgileri):** `free`, `df`, `nproc` ve `ip` komutları kullanılarak sistemin bellek miktarı, disk doluluk oranı, işlemci çekirdek sayısı ve ağ arayüzü IP bilgileri incelendi.
- **Adım 2 (Kulüp Klasörü ve İzinler):** `kulup` grubu oluşturularak kullanıcı bu gruba eklendi; `/srv/kulup` dizininin sahipliği `user:kulup` ve izinleri `775` (`drwxrwxr-x`) olarak ayarlandı.
- **Adım 3 (Web Sunucusu):** Nginx kuruldu, varsayılan site yapılandırması `8028` portundan ve `/srv/kulup` dizininden yayın yapacak şekilde düzenlenip servis etkinleştirildi.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasındaki satırları okuyup tarih ve duyuru sayısıyla `/srv/kulup/index.html` dosyasını üreten `duyuru.sh` betiği yazıldı ve `cron` ile 5 dakikada bir çalışacak şekilde zamanlandı.
- **Adım 5 (Ağ Kontrolü):** `ss` komutu ile `8028` portunun dinlendiği doğrulandı, `curl -I` ve web tarayıcısı üzerinden sayfanın `200 OK` yanıtıyla sunulduğu test edildi.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis günlükleri ve `/var/log/nginx/access.log` üzerinden HTTP erişim kayıtları incelendi.
- **Adım 7 (Yedekleme):** `~/yedek` dizini oluşturularak `/srv/kulup` klasörü `tar` komutuyla tarihli `.tar.gz` arşivi biçiminde yedeklendi ve içeriği doğrulandı.

## Yapay Zekâ Kullanımı

Adımlardaki komut sözdizimlerini doğrulamak, WSL ortamında karşılaşılan servis ve paket eksikliklerini gidermek ve oluşturulan kanıt dosyalarının ödev yönergesiyle uyumluluğunu kontrol etmek amacıyla yapay zekâ desteğinden yararlanıldı.
