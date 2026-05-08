
# LINUX SİSTEM YÖNETİMİ (DOSYALAR & KULLANICILAR)
## 1. Dosya Sistemi ve Navigasyon

### ls (Listeleme Komutu)
* **ls :** Listeleme komutudur
	* ls -a : Gizli dosyaları da göster
	* ls -la : Hem gizli dosyaları hem de detaylı listeyi göster
	* ls -l : Detaylı liste (boyut, sahip, izinler)
	* ls -lh : Dosya boyutlarını okunabilir yap (MB, GB gibi)
	* ls -lt : Dosyaları **son değiştirilme tarihine göre sıralar** (yeniden eskiye)
	* ls -ltr : Tarihe göre sıralar ama **eskiden yeniye** gösterir
	* ls -R : Alt dizinleri de **recursive (iç içe)** listeler.
	* ls -d \*/ : Sadece bulunduğun dizindeki **klasörleri** gösterir.
	* ls -i : Dosyaların **inode numaralarını** gösterir.
	* ls -S : Dosyaları **boyuta göre sıralar** (büyükten küçüğe)

Örnek:
`ls -l` yazdıktan sonra şöyle bir şey çıkardı.
`drwxrwxr-x 2 bob bob 4096 Mar  1 19:18 DevSecOps-Yolculugu`

***Sırasıyla Dosya Türü, Dosya İzinleri, Bağlantı (Link) Sayısı, Sahibi (User), Grup Bilgisi, Dosya Boyutu (Byte), Son Değiştirilme Tarihi, Dosya veya Klasör Adı*** şeklindedir.

> drwxrwxr-x   ne demek oluyor?
> 	d --> klasör olduğunu söyler.
> 	rwx --> Sahibi (owner)
> 	rwx --> Grup (group)
> 	r-x --> Diğer kullanıcılar (others)
> 	r --> read (okuma), w --> write (yazma), x --> execute (çalıştırma / dizine girme)
> 	Bu durumda;
> 		Owner (bob) --> okuma, yazma, çalıştırma yapabilir.
> 		Group (bob) --> okuma, yazma, çalıştırma yapabilir.
> 		Others --> okuma ve çalıştırma yapabilir, yazma yapamaz.

Bu satır, **bob kullanıcısına ait, bob grubunda olan, herkesin okuyabildiği ama sadece sahibi ve grubunun yazabildiği bir klasörü** gösteriyor.


### cd (Dizin Değiştirme Komutu) (Change Directory)
* cd : bir dizin değiştirme komutudur.
	* cd .. : Bir üst klasöre çık.
	* cd ~ :  Evine dön.
	* cd - : Bir önceki bulunduğun yere git.
	* cd ../.. : İki üst dizine çıkar.
	* cd / : En üst dizin olan Root dizinine gider.
	* cd /a/b/c : Tam olarak gidileceği yeri belirler.
	* cd ./dizin : Mevcut dizin içindeki belirtilen klasöre gider.
* Linux içerisinde boşluk problem yaratır. Bunun için:
	* cd "My Folder" şeklide veya cd My\ Folder şeklinde yazarız.

### mkdir (Make Directory) Komutu
* mkdir komutu klasör oluşturur.
* mkdir /home/bob/test (Absolute Path ile klasör oluşturma) (nerede olduğun önemli değil.)
* mkdir dir1 dir2 dir3 şeklinde birden fazla klasör oluşturabiliriz.
* İç içe klasör oluşturma:
	* mkdir dev/backend/api komutunu yazınca böyle bir yol olmadığı anlamında bir hata alırız.
	* mkdir -p dev/backend/api komutunu kullanırız.
	* -p parametresi
		* eksik dizinleri otomatik oluşturur.
		* DevOps scriptlerinde standarttır.
* mkdir /opt/test yazınca "Permission denied" hatası alırız. Sistem dizinleri root yetkisini ister. Bu yüzden:
	* sudo mkdir /opt/test yazmamız gerekir.
	* 

### touch (Dosya Oluşturma) Komutu
Boş dosya oluşturur veya zaman damgasını günceller.
* touch file.txt
* touch app.py config.yml dockerfile (birden fazla dosya oluşturabiliriz.)
* touch /home/bob/dev/den.txt (belirli dizinde dosya oluşturur.)
* Eğer dosya varsa?
	* touch dosyayı silmez sadece "last modified time" değerini günceller.

Örn: mkdir + touch komutlarını birlikte kullanarak **gerçek bir senaryo yaz.**
1. mkdir -p devsecops/project1/{src,config,logs}
	1. mkdir -p devsecops/{project1,project2}/{src,config,logs} --> bu şekilde de farklı farklı proje klasörleri oluşturulabilir.
2. touch devsecops/project1/config/app.yml
3. touch devsecops/project1/src/main.py
4. touch devsecops/project1/logs/app.log
	1. touch devsecops/{project1,project2}/logs/app.log --> bu şekilde de farklı klasörlerin içerisine aynı dosyayı oluşturabiliriz.
5. Görev burada bitti. Bir tık ilerlemek istersek:
	1. tree devsecops yazınca muhtemelen "tree not found" yazacak.
	2. sudo apt install tree yazıyoruz. İndirme işlemi bitince tree devsecops yazınca görsel olarak görebiliriz.
### En Kritik Üçlü Komut (cp, mv, rm)

* cp --> kopyala
* mv --> taşı / yeniden adlandır
* rm --> sil

Bu üç komut gerçek sistemlerde yanlış kullanıldığında **production outage** sebebi olabilir. **DevSecOps** tarafında özellikle **rm** ciddi risk taşır.
#### cp (copy) Komutu - Dosya / Dizin Kopyalama
* cp kaynak hedef
	* cp file.txt backup.txt
* cp file.txt /home/bob/dev
* Dizin içeriğiyle birlikte koplayamak için:
	* cp -r project1 backup şeklinde kullanabiliriz.
	* cp -r /home/bob/dev/backup /home/bob  --> şeklinde de kullanabiliriz.
* Metadata koruyarak kopyalama (Profesyonel Kullanım)
	* cp -p config.yml backup.yml
	* Metadata da korunan bilgiler:
		* timestamp
		* permission
		* ownership
		* DevSecOps için önemlidir.
* Verbose mod (ne yaptığını gösterir)
	* CI/CD scriptlerinde debugging için kullanılır.
	* cp -v file.txt backup.txt
#### mv Komutu 
İki işi yapar:
1. Dosya yeniden adlandırma
	* mv old.txt new.txt
2. Dosya taşıma
	* mv file.txt /home/bob/dev
3. Dizin taşıma
	* mv api /home/bob
4. Overwrite riski:
	1. mv file.txt existing.txt yazıldığında existing.txt dosyası üzerine yazılır. Önüne geçmek içinse:
	2. mv -i file.txt existing.txt

#### rm (remove - silme) Komutu
Linux'da Recycle Bin yok, Undo yok, Recovery çoğu zaman yoktur.
1. Dosya silme
	* rm file.txt
	* rm file1 file2 file3
2. Dizin silme
	* rm -r project
	* Zorla silme
	* rm -rf project
	* rm -rf /   --> En tehlikeli komuttur. Root filesystem tamamen silinmeye çalışılır. DevSecOps'ta yanlış path = servis kesintisi
3. Güvenli Profesyonel Alışkanlıklar
	1. Silmeden önce kontrol: `ls target_directory`
	2. Sonra `rm -r target_directory`
	3. İnteractive silme: `rm -ri project` her dosya için sorar.
4. Alias kullanımı (ileri seviye)
	1. `alias rm='rm -i'` yanlış silmeleri azaltır.
	   Buradaki alias etiketlerin olduğu yer. rm yazdığımızda silerken kontrollü bir şekilde silmek için kullanırız. Terminal kapatılınca alias gider. 



### find komutu

```bash
find <search_path> <condition> <action>
# temel kullanım mantığı

find .
# bu klasör altındaki tüm dosya ve dizinleri recursive olarak listeler.

find . -name "deneme.txt"
# Bulunduğu klasörler içerisinde deneme.txt dosyasını arar.

find /var/log -name "syslog"

find . -iname "config.yml"
# küçük büyük harfe duyarsız

find . -type f
# file dosya tipine göre arama yapar

find . -type d
# directory yapısına göre arama yapar.
# /devsecops_lab/log_service/src

find . -name "*.log"
# Bulunduğu klasörün altındaki bütün klasörlerde .log uzantılı dosyaları gösterir.

find / -perm -4000 -type f
# SUID (Set User ID) bit'li dosyalar (güvenlik)

find /var/log -name "*.log" -exec grep -l "ERROR" {} \;
# "ERROR" stringi içeren log kayıtlarının sadece dosya adını yazar

find / -perm -4000 2>/dev/null
# / altındaki tüm filesystem'i tarar. SUID (Set User ID) bit'i set edilmiş dosyaları bulur. Permission hatalarını bastırır.

find / -writable -type d 2>/dev/null
# Herkesin yazabildiği dizinler.
```

### Karışık Örnekler
1. Basit Görev — Çalışma Alanı Oluşturma
	- Home dizinine git.
	- `devsecops_lab` adlı klasörü oluştur.
	- Bu klasörün içine gir.
	- Bulunduğun dizini doğrula.
2. BASİT GÖREV 2 — Proje İskeleti
   Aşağıdaki dizin yapısını **tek komutla** oluştur:
   devsecops_lab/
	 └── log_service/
      ├── config/
      ├── src/
      └── logs/
	Sonra:
	- `config` içine → `service.yml`
	- `src` içine → `collector.py`
	- `logs` içine → `app.log`
	  dosyalarını oluştur.
3. ORTA GÖREV 1 — Backup Mekanizması
	- `log_service` altında `backup` klasörü oluştur.
	- `service.yml` dosyasını backup klasörüne kopyala.
	- Backup içindeki dosyanın adı şu olsun:  service.yml.bak
	- Orijinal dosyanın hala yerinde olduğunu doğrula.
4. ORTA GÖREV 2 — Deployment Simülasyonu
	- `collector.py` dosyasının adını `log_collector.py` yap.
	- Bu dosyayı yeni oluşturacağın `runtime` klasörüne taşı.
	- `src` klasörünün artık boş olduğunu doğrula.
5. ZOR GÖREV — Production Cleanup (Riskli Operasyon)
   Sistem çalışırken şu problemler oluşuyor:
	- test amaçlı klasörler kalmış
	- eski loglar yanlış yerde
	- gereksiz dizinler silinmeli
	
	Aşağıdaki durumu elde etmen gerekiyor:
```Plain text
	log_service/
	 ├── config/
	 ├── runtime/
	 ├── logs/
	 └── backup/
```
	
 Yapılacaklar
1. `logs` içine **en az 3 sahte log dosyası oluştur**.
2. Yanlışlıkla oluşturulmuş `temp_logs` adlı klasör yarat.
3. İçine birkaç dosya koy.
4. Sadece `temp_logs` klasörünü tamamen kaldır.
5. `logs` klasöründeki `.log` dosyalarından **sadece birini sil**.
6. Sistem yapısını tekrar kontrol et.
⚠️ Amaç:
- yanlış dizini silmemek
- recursive silme farkındalığı
- wildcard kullanımı riski