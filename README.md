# Bilişim Kulübü Sunucusu — BSAT Dönem Ödevi

**Öğrenci:** Başar Erdal
**Port:** 8004 → sayfa adresi `http://localhost:8004`
**Ortam:** Windows 11 üzerinde WSL 2, Ubuntu

## Adımlar

**Adım 0 — Depo.** GitHub'da herkese açık `bsat-kulup-sunucu` deposunu README'siz açtım. Ubuntu'da bir SSH anahtarı üretip GitHub hesabıma ekledim, depoyu `~/kulup-sunucu` klasörüne `git clone` ile indirdim ve `kanitlar/` klasörünü oluşturdum.

**Adım 1 — Makine.** `free -h`, `df -h /`, `nproc` ve `ip -br addr` ile makinenin belleğine, kök diskin doluluğuna, çekirdek sayısına ve ağ arayüzlerinin IP adreslerine baktım. Çıktılar `kanitlar/1-makine.txt` dosyasında.

**Adım 2 — Kulüp klasörü.** `kulup` grubunu oluşturdum ve kullanıcımı bu gruba ekledim. `/srv/kulup` klasörünün sahibini ben, grubunu `kulup` yaptım. İzinleri `775` (`drwxrwxr-x`) olarak ayarladım: ben ve grup okuyup yazabiliyoruz, diğerleri yalnızca okuyup girebiliyor.

**Adım 3 — Nginx.** Nginx'i `apt` ile kurdum. `sites-available/default` dosyasında dinlenen portu 80'den 8004'e, sayfa klasörünü (`root`) `/srv/kulup` olarak değiştirdim. `nginx -t` ile ayarı denetledim, servisi `systemctl` ile yeniden başlattım ve açılışta kendiliğinden başlayacak şekilde ayarladım (`enable`).

**Adım 4 — Duyuru betiği.** `duyuru.sh`, `duyurular.txt` dosyasındaki her satırı bir liste maddesine çevirip `/srv/kulup/index.html` sayfasını üretiyor. Eksik iki satırı tamamladım: duyuru sayısı `cat | wc -l` ile, güncelleme zamanı `date` ile hesaplanıyor. Betiğe çalıştırma izni verip elle çalıştırdım. Ardından cron'a her 5 dakikada bir tam yoluyla çalışacak şekilde ekledim. Dosyaya yeni bir duyuru ekleyip cron'un sayfayı kendiliğinden güncellediğini gördüm.

**Adım 5 — Ağ kontrolü.** `ss -tln | grep 8004` ile Nginx'in 8004 portunu dinlediğini, `curl -I` ile sunucunun `200 OK` yanıtı verdiğini doğruladım. Windows tarayıcısında `http://localhost:8004` adresinde sayfa açıldı.

**Adım 6 — Günlükler.** `journalctl -u nginx` ile servisin systemd günlüğünün, `tail` ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını aldım. Erişim günlüğünde her satır isteği yapan IP'yi, zamanı, istenen sayfayı ve yanıt kodunu gösteriyor.

**Adım 7 — Yedek.** `/srv/kulup` klasörünü `tar -czf` ile `~/yedek/kulup-YYYY-AA-GG.tar.gz` adında tarihli bir arşive yedekledim ve `tar -tzf` ile arşivi açmadan içeriğini listeledim.

**Adım 8 — README ve GitHub.** Her adımın sonunda kanıt dosyalarını ayrı bir kayıt (commit) olarak GitHub'a gönderdim.

## Yapay zekâ kullanımı

Bu ödevde Claude (Anthropic) yapay zekâ asistanını kullandım. Claude ödev PDF'ini okudu, GitHub deposunu açtı ve SSH anahtarımı GitHub'a ekledi. Adımlardaki komutları da Claude bir betikte topladı; ben bu betiği kendi Ubuntu terminalimde çalıştırdım. README metnini Claude yazdı. Ben çıktıları ve kanıt dosyalarını okuyup kontrol ettim.
