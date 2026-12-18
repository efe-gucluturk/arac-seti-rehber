# Tüm araçlar (otomatik dizin)

Bu liste her aracın README'sindeki ilk açıklama cümlesinden üretildi. Hepsi yalnızca Python standart kütüphanesi kullanır, salt okunurdur, testlidir ve **hiçbiri push edilmemiştir**.

Toplam: 338 araç.

| Araç | Ne yapar |
|---|---|
| .claude |  |
| ag-analiz | Klasik .pcap dosyasından trafik özeti çıkarır ve basit şüpheli davranışları işaretler. |
| alarm-ozet | SIEM alarm CSV'sinde en çok tetiklenen kuralları, gürültü payını, kapanış sürelerini ve kapanmamış kritik alarmları ö... |
| ale-hesap | Nicel risk hesabı: SLE, ALE (= SLE x ARO) ve önlemin maliyet-fayda dengesini CSV'den hesaplar. |
| allowlist-bak | İzin listesinde her şeye izin veren, aşırı geniş CIDR/joker/yol ve içerik paylaşım alanı girdilerini bulur. |
| ansible-bak | Ansible playbook'unda no_log eksikliği, shell/command kullanımı, http indirme, validate_certs=false ve gömülü parolal... |
| applocker-bak | AppLocker politika XML'inde zorlanmayan koleksiyonları ve yazılabilir yollara izin veren kuralları arar. |
| ascii-tablo | ASCII tablosu ve karakter bakışı; kaynak/metin dosyasında görünmez, çift yönlü (Trojan Source) ve homoglif karakterle... |
| at-jobs-bak | atq listesinde bekleyen at işlerini ve at -c iş içeriğindeki indir-çalıştır / ters kabuk kalıplarını arar. |
| auditd-bak | audit.rules dosyasında passwd/shadow/sudoers izleme, execve, modül yükleme ve değişmez mod (-e 2) eksiklerini arar. |
| authlog-ozet-bak | auth.log / secure içinde yeni kullanıcı, sudo/wheel grubuna ekleme, sudoers düzenleme, parola değişikliği, root giriş... |
| authwatch | SSH auth.log dosyasında kaba kuvvet (brute force), parola püskürtme (spray) ve en önemlisi |
| autoruns-csv-bak | Autoruns CSV dışa aktarımında imzasız, yazılabilir dizindeki veya şüpheli komutlu kalıcılık girdilerini arar. |
| aws-credentials-bak | ~/.aws/credentials dosyasında düz metin uzun ömürlü anahtarları ve eski anahtar yaşını bulur (değerler maskeli). |
| ayrilan-hesap-bak | Ayrılan çalışanların hesaplarının kapatılıp kapatılmadığını ve ayrılıştan sonra giriş olup olmadığını kontrol eder. |
| azure-nsg-bak | Azure NSG JSON'unda her kaynaktan (Any/*/Internet) gelen RDP/SSH ve geniş port izinlerini bulur. |
| azure-rbac-bak | Azure rol ataması JSON'unda kök/abonelik düzeyinde Owner/Contributor/User Access Administrator atamalarını bulur. |
| azure-signin-bak | Entra sign-in günlüğünde riskli giriş, eski kimlik doğrulama, ülke atlama ve parola püskürtme. |
| bagimlilikbak | requirements.txt dosyasını yerel bir zafiyet listesiyle (JSON) karşılaştırır. |
| banka-oltalama-bak | Banka, e-Devlet, vergi dairesi ve SGK taklidi yapan oltalama mesajlarını (hesap askıya, iade, SMS kodu isteği, taklit... |
| base-ailesi-lab | Base32/58/62/85 kodlama-çözme ve bilinmeyen dizge için taban tahmini. |
| base64-blob-bak | Dosyadaki uzun base64 bloklarını bulur, bellekte çözer ve türünü söyler (PE, ZIP, PDF, GZIP, OLE2, UTF-16 komut metni... |
| bash-bak | Kabuk betiklerinde curl/sh, chmod 777, rm -rf $VAR, sabit /tmp, set -e eksikliğini arar; betik çalıştırmaz Salt okunu... |
| bash-history-bak | Toplanmış .bash_history dosyasında indir-çalıştır, ters kabuk, /tmp'den çalıştırma, authorized_keys ekleme ve iz silm... |
| baslangic-listesi | Windows'ta açılışta çalışan programları (kalıcılık noktaları) salt-okunur listeler ve şüphelileri |
| baslikbak | Kaydedilmiş bir HTTP yanıtında (ör. |
| baz-donustur | CyberChef-lite: hex, base64, base32, url, binary ve ASCII ondalık kodla/çöz; iç içe kodlanmış metni otomatik katman k... |
| beaconing-bak | Bağlantı kayıtlarındaki zaman damgalarından kaynak-hedef çiftlerinin periyodikliğini ölçer (aralık sapma katsayısı); ... |
| bec-bak | İş e-postası ele geçirme (BEC) dilini Türkçe ve İngilizce kalıplarla arar: IBAN/hesap değişikliği, acil havale, gizli... |
| binary-metin | Metni ikili/sekizlik/onluk/hex bayt dizisine ve geri çevirir. |
| binary-ops | İkili işlem öğretici: AND/OR/XOR/kaydırma/döndürme işlemlerini bit bit gösterir; güvenli (eval'siz) ifade hesaplayıcı... |
| bind-named-bak | BIND named.conf dosyasında herkese açık allow-transfer/allow-recursion/allow-update, açık rndc denetimi ve DNSSEC doğ... |
| bitlocker-bak | manage-bde -status çıktısında şifrelenmemiş/korumasız sürücüleri ve zayıf yapılandırmayı arar. |
| blocklist-cakisma-bak | Alan adı bloklistesinde popüler/meşru alan adları, alt alanları ve tüm-TLD engellemelerini bulur (gömülü küçük top-al... |
| btc-adres-bak | Metinde geçen Bitcoin adreslerini (base58check ve bech32/bech32m) bulur ve biçim/sağlama toplamı doğrulaması yapar; f... |
| butunluk | Klasör bütünlük izleyici (basit File Integrity Monitor). |
| calisma-takip | Terminalden çalışma süresi takibi. |
| carve-bak | Ham veride (disk imajı parçası, bellek dökümü, eklenmiş dosya) başka dosya türlerinin gömülü imzalarını arar: PE, ELF... |
| cef-ayristir | CEF (ArcSight Common Event Format) satırlarını ayrıştırır; kaçış karakterlerini çözer, yüksek önemli olayları ve en s... |
| cert-pem-bak | PEM sertifikayı (süre, SAN, kendinden imzalı, geçerlilik uzunluğu, özel anahtar sızıntısı) denetler; Python ssl modül... |
| checklist-uret | SANS PICERL (Hazırlık, Tespit, Sınırlama, Ortadan Kaldırma, Kurtarma, Dersler) tabanlı olay müdahale kontrol listesin... |
| chmod-hesap | chmod hesaplayıcı: sekizlik ile sembolik gösterimi çevirir, ls -l satırlarını çözüp riskli izinleri (777, setuid root... |
| cidr-birlestir | CIDR listesi aracı: komşu ağları birleştirir, çakışmaları bulur, bir ağdan alt ağları çıkarır, IP'nin listede olup ol... |
| cis-lite-linux | Kullanıcının yapıştırdığı komut çıktılarını (sshd_config, sysctl, ufw status, ls -l, passwd) ~20 CIS tarzı maddeye gö... |
| cis-lite-windows | Windows komut çıktılarını (net accounts, netsh advfirewall, reg query, Get-MpComputerStatus) ~20 CIS tarzı maddeye gö... |
| cisco-config-bak | Cisco IOS running-config dosyasında zayıf parola, telnet, varsayılan SNMP community ve eksik sertleştirmeleri bulur. |
| cloudtrail-bak | CloudTrail günlüğünde root kullanımı, MFA'sız giriş, IAM değişikliği ve AccessDenied patlaması. |
| compose-bak | docker-compose.yml'de privileged, host ağı, docker.sock, gömülü parola, 0.0.0.0 portları ve :latest imajlarını arar S... |
| composer-bak | composer.json'da kararsız minimum-stability, '*'/dev-master sürümler, http depolar ve disable-tls/secure-http ayarlar... |
| cookie-bak | Set-Cookie başlıklarını Secure/HttpOnly/SameSite/__Host- kuralları açısından denetler; çerez değerlerini asla yazdırmaz. |
| cors-bak | CORS yanıt başlıklarını (ACAO */null/yansıtma, credentials uyumsuzluğu, Vary: Origin eksikliği) denetler. |
| cron-coz | Cron ifadesini Türkçe açıklar ve sonraki N çalışma zamanını hesaplar. |
| cron-d-tum-bak | tail -n +1 /etc/cron.d/* /etc/cron.daily/* gibi birleşik dökümde (==> dosya <== başlıklı) indir-çalıştır, ters kabuk,... |
| crontab-bak | Crontab dosyalarında kalıcılık (persistence) belirtilerini arayan, salt okunur küçük bir denetim aracı. |
| csp-bak | Content-Security-Policy başlığını zayıf yönergeler (unsafe-inline/eval, joker, data:, eksik object-src/base-uri/frame... |
| csv-ozet | CSV dosyasının sütunlarını profiller: tür, boş oranı, benzersiz değer sayısı ve en sık değerler; veri hazırlama önces... |
| cvss-hesap | CVSS v3.1 temel skor hesaplayıcı: vektör dizesini ayrıştırır, skoru ve önem derecesini verir; resmi örneklerle test e... |
| cvss-yama-onceliklendirme | Zafiyet CSV'sini CVSS, sömürülüyor (elle KEV benzeri), internete açıklık ve varlık kritikliğiyle birleştirip P1/P2/P3... |
| debsums-bak | debsums -c / debsums -s çıktısında değişmiş sistem ikililerini, kritik kütüphaneleri (libc, libpam vb.) ve yapılandır... |
| defender-durum-bak | Get-MpComputerStatus çıktısında kapalı korumaları, eski imzaları ve pasif modu arar. |
| dmesg-bak | dmesg çıktısında BadUSB benzeri cihazları, USB depolama takılmasını, imzasız/out-of-tree modül yüklemeyi, segfault ve... |
| dns-bak | DNS sorgu loglarında tünelleme (veri sızdırma / C2) ve DGA benzeri (rastgele) alan adlarını arar. |
| dns-zone-bak | BIND zone dosyasını (apex CNAME, wildcard, AXFR any, devralınabilir CNAME, SPF/NS eksikliği, özel IP) denetler. |
| docker-config-bak | ~/.docker/config.json dosyasında base64 gömülü kayıt defteri kimliklerini, kimlik token'larını ve proxy parolalarını ... |
| docker-log-bak | Docker günlüğünde açık API, ayrıcalıklı konteyner ve docker.sock bağlama tespiti. |
| dockerignore-bak | .dockerignore'da .env/.git/anahtar dosyalarının dışlanmamasını ve '!' ile geri alınmasını bulur Salt okunur; yalnızca... |
| dockerps-bak | docker ps ve docker inspect çıktısında privileged mod, host ağ/PID, docker.sock ve kök dizin bağlama, tehlikeli yeten... |
| dosya-turu-bak | Dosyanın ilk baytlarındaki magic imzasını tanır ve dosya adı uzantısıyla uyumunu denetler (uzantı sahteciliği, çift u... |
| dovecot-log-bak | Dovecot günlüğünde kaba kuvvet, parola püskürtme ve ele geçirme belirtisi. |
| elasticsearch-bak | elasticsearch.yml dosyasında network.host, xpack.security, TLS ve CORS ayarlarındaki riskleri arar. |
| elf-bak | ELF başlığını ve bölüm/program tablolarını ayrıştırır: tür, mimari, RWX segment, bölüm tablosu yok (stripped/saklanmı... |
| eml-ek-bak | E-posta (.eml) eklerini ad, tür ve boyut açısından inceler (çift uzantı, çalıştırılabilir, parola korumalı arşiv ipuc... |
| eml-govde-bak | E-posta HTML gövdesinde gizli metin, tek piksel resim, form/parola alanı ve görünen bağlantı ile gerçek href uyuşmazl... |
| entropi-bak | Dosyanın genel ve blok blok Shannon entropisini hesaplar; paketlenmiş/şifreli içerik, yüksek entropili artık veri (ov... |
| entropi-hesap | Shannon entropisi hesaplayıcı: dizgenin bit/karakter değerini ve karakter havuzu tabanlı güç tahminini verir; dosyada... |
| env-bak | .env dosyasında zayıf/varsayılan sırları ve riskli ayarları bulur. |
| env-proc-bak | /proc/PID/environ metninde (NUL ya da satır ayrımlı) LD_PRELOAD, LD_LIBRARY_PATH, tehlikeli PATH, proxy ve gizli değe... |
| epoch-cevir | Zaman damgası dönüştürücü: Unix epoch (sn/ms/us), ISO 8601, Windows FILETIME ve WebKit/Chrome zamanı; belirsiz sayıyı... |
| eposta-yolu | Bir e-postanın Received başlıklarından geçtiği sunucu yolunu çıkarır: kaynaktan alıcıya sıralı atlamalar |
| erisim-gozden-gecirme-bak | Kullanıcı-yetki CSV'sinde ayrılan çalışan hesabı, 90 gündür girişsiz aktif hesap, çoklu yönetici ve MFA'sız admin hes... |
| eslesme-benchmark | Bir regex listesindeki her kalıbı 100 KB'lık kötü niyetli satırlarda zaman aşımıyla ölçer; ReDoS (felaket geri izleme... |
| event-id-sozluk | Windows güvenlik/sistem/Defender/PowerShell olay ID'lerini ID veya anahtar kelimeyle arar; metinde geçen kritik olayl... |
| exif-bak | JPEG dosyalarındaki EXIF üst verisini yalnızca okur: GPS konumu, cihaz markası/modeli, yazılım ve tarih alanları. |
| exports-bak | NFS /etc/exports dosyasında no_root_squash, * ile herkese açık paylaşım ve insecure seçeneklerini arar. |
| file-listesi-bak | find / -ls çıktısında son 24 saatte değişen kritik dosyaları, dünyaya yazılabilir sistem dosyalarını, geçici dizindek... |
| filetime-cevir | FILETIME, Unix (s/ms/µs/ns) ve WebKit zaman damgalarını UTC'ye çevirir ve ISO tarihten geri üretir; dosyada gelecek/ç... |
| find-suid-bak | find / -perm -4000 (veya -ls) çıktısında GTFOBins türü SUID ikililerini, geçici/ev dizinlerindeki ve gizli adlı SUID ... |
| firewall-bak | netsh advfirewall show allprofiles/rule çıktısında kapalı profil ve gevşek kuralları arar. |
| fortigate-config-bak | FortiGate 'show' yapılandırma dosyasında telnet/HTTP yönetim erişimi, any-any politika ve trusthost'suz yönetici hesa... |
| fortigate-log-bak | FortiGate günlüğünde port tarama, yönetici girişi kaba kuvvet ve IPS/virüs olayları. |
| frekans-bak | Harf frekansı analizi; Sezar ve Vigenere şifreleri chi-kare ve eşleşme indeksiyle otomatik çözer. |
| fstab-bak | /etc/fstab içinde /tmp, /var/tmp, /dev/shm, /home ve NFS bağlarında nosuid/noexec/nodev eksiklerini arar. |
| gcp-audit-bak | GCP denetim günlüğünde herkese açık IAM, servis hesabı anahtarı ve günlük sink değişikliği tespiti. |
| gcp-firewall-bak | GCP firewall-rules JSON çıktısında 0.0.0.0/0 kaynaklı yönetim/veritabanı portlarını ve tüm protokol izinlerini bulur. |
| gcp-iam-bak | GCP IAM politika JSON'unda allUsers/allAuthenticatedUsers üyeliklerini ve owner/editor temel rollerini bulur. |
| gemfile-bak | Ruby Gemfile'da http kaynakları, sabitlenmemiş git gem'leri ve sürümsüz/açık uçlu gem'leri bulur Salt okunur; yalnızc... |
| git-credentials-bak | ~/.git-credentials dosyasında URL içine gömülü düz metin parola/token kayıtlarını ve http:// kullanımını bulur (maske... |
| gitconfig-bak | .gitconfig'te credential.helper store, sslVerify=false, safe.directory=* ve URL içinde parola gibi riskleri bulur Sal... |
| github-actions-bak | .github/workflows/*.yml dosyalarında güvenlik açıklarını arar (CI/CD tedarik zinciri güvenliği). |
| github-audit-bak | GitHub denetim günlüğünde public yapılan depo, eklenen anahtarlar ve kaldırılan dal korumaları. |
| gitignore-bak | .gitignore'da .env, *.pem, *.key, id_rsa gibi hassas desen eksiklerini bulur Salt okunur; yalnızca Python standart kü... |
| go-mod-bak | go.mod'da eski Go sürümü, replace yönergeleri, pseudo-sürümler ve +incompatible bağımlılıkları denetler Salt okunur; ... |
| gorunen-ad-bak | From görünen adında marka/yönetici adı ya da başka bir e-posta adresi olup gerçek alan adı farklıysa uyarır. |
| gpg-bak | GnuPG gpg.conf/gpg-agent.conf dosyasında zayıf özet/şifre tercihleri, eski seçenekler ve parola önbelleği ayarlarını ... |
| gpo-secedit-bak | secedit /export INF çıktısında zayıf parola, kilitleme ve kullanıcı hakları ayarlarını arar. |
| gradle-bak | build.gradle(.kts)'de http depolar, dinamik sürümler, jcenter ve gömülü kimlik bilgilerini arar Salt okunur; yalnızca... |
| haftalik-ozet | calisma-takip ve kart-tekrar verilerinden haftalık Markdown özeti |
| haproxy-bak | haproxy.cfg dosyasında varsayılan stats parolası, kimliksiz stats arayüzü, eski TLS sürümleri ve zayıf şifreler ile t... |
| har-bak | HAR dosyasında şifresiz istek, URL'de sızan token, çerez bayrakları, üçüncü taraf alanlar ve paylaşım riskini denetle... |
| hash-dosya | Dosyalar için çoklu algoritmalı özet (md5, sha1, sha256, sha512, blake2b, sha3_256) hesaplar ve SHA256SUMS biçimli li... |
| hash-taniyici | Bir metnin hangi hash veya kodlama olabileceğini tahmin eder; base64/hex/base32/URL |
| hex-dump | Dosyayı xxd benzeri biçimde dökümler; dökümü tekrar bayta çevirir. |
| hosts-bak | hosts dosyasında sahte yönlendirme ve güvenlik yazılımı engelleme izlerini arayan, salt okunur küçük bir denetim aracı. |
| hotfix-bak | wmic qfe / Get-HotFix çıktısında son yama tarihini ve yama boşluklarını değerlendirir. |
| htaccess-bak | .htaccess dosyasında dizin listeleme, görsel uzantılı betik işleyicileri, auto_prepend_file ve geniş CORS gibi riskle... |
| html-bak | HTML sayfasında http'ye giden parola formu, rel'siz target=_blank, inline script ve SRI'siz dış kaynakları bulur Salt... |
| html-entity-lab | HTML varlıklarını kodlar/çözer; varlıklarla gizlenmiş script/javascript:/olay işleyici dizilerini bulur. |
| http-durum-sozluk | HTTP durum kodu sözlüğü (Türkçe açıklama + güvenlik notu); erişim günlüğünde IP başına 401/403 yoğunluğunu ve 5xx ora... |
| http-method-bak | OPTIONS/Allow çıktısındaki ve deneme sonuçlarındaki tehlikeli HTTP yöntemlerini (TRACE, PUT, DELETE, WebDAV) denetler. |
| http-yanit-bak | Ham HTTP yanıtlarını (curl -i -L): durum kodu, yönlendirme zinciri/döngüsü/http'ye düşürme, önbellek+çerez, Content-L... |
| iam-policy-bak | AWS IAM / kaynak politikası JSON dosyalarında aşırı yetkiyi ve yetki yükseltme yollarını bulur. |
| idn-bak | Alan adı listesinde IDN/punycode, karışık betik, homograf (Kiril/Yunan lookalike) ve görünmez karakter risklerini bulur. |
| iis-log-bak | IIS günlüğünde tarama, 404 patlaması ve web shell dosya adı tespiti. |
| ioc-eski-bak | Tarihli IOC listesinde (gösterge,YYYY-MM-DD) eskimiş, gelecek tarihli, tekrar eden göstergeleri bulur. |
| ioc-esle | Bir IOC listesini (IP, alan adı, URL, e-posta, md5/sha1/sha256) dosya ya da log içeriğiyle eşleştirir; hangi gösterge... |
| ioc-liste-temizle | IOC listesini normalleştirir: defang çözer, tekrarları ve özel/ayrılmış IP'leri ayıklar, hash türünü sınıflar; CSV/JS... |
| iocayikla | Serbest metinden (olay raporu, e-posta, log) IOC'leri (tehdit göstergeleri) çıkarır: genel IPv4, |
| ip-donustur | IP adresi biçim dönüştürücü: IPv4 ondalık/hex/sekizlik/ikili, IPv6 kısaltma-açma; metindeki URL'lerde gizlenmiş (onda... |
| ip-liste-bak | IP/CIDR listesini denetler: özel/bogon/CGNAT adresler, geçersiz girdi, tekrar, çakışan ve aşırı geniş aralıklar, birl... |
| ipsec-bak | strongSwan ipsec.conf/ipsec.secrets dosyasında aggressive mode, zayıf ike/esp önerileri, IKEv1 ve PSK kullanımını bulur. |
| iptables-bak | iptables-save çıktısında varsayılan ACCEPT politikası, koşulsuz ACCEPT kuralları ve dünyaya açık yönetim portlarını a... |
| iptables-log-bak | iptables kernel günlüğünde SYN taraması, ICMP seli ve şüpheli çıkış tespiti. |
| iso27001-kontrol-listesi | ISO/IEC 27001:2022 Ek A kontrol öz değerlendirme CSV'sinden grup bazlı (A.5-A.8) olgunluk skoru ve eksik kanıt listes... |
| js-guvenlik-bak | JavaScript kaynağında eval, innerHTML, document.write, new Function, postMessage '*' gibi kalıpları regex ile arar Sa... |
| json-log-duzlestir | Satır başına bir JSON nesnesi içeren logları (JSONL) noktalı alan adlarına düzleştirir; geçersiz satırları, aşırı der... |
| juniper-bak | Junos 'show configuration / display set' çıktısında düz metin root parolası, telnet/ftp servisleri, varsayılan SNMP c... |
| jwtbak | JWT token'ı çevrimdışı çözüp yapılandırma zayıflıklarını gösterir: alg=none, exp yok, |
| k8s-audit-bak | Kubernetes audit günlüğünde exec, secret okuma, anonim istek ve cluster-admin bağlama tespiti. |
| k8s-bak | Kubernetes manifest dosyalarında güvensiz pod ve RBAC ayarlarını bulur. |
| kargo-oltalama-bak | Türkçe kargo/PTT/gümrük ücreti SMS ve e-posta oltalama kalıplarını ve resmî olmayan bağlantıları arar. |
| kart-tekrar | Leitner kutusu yöntemiyle aralıklı tekrar kartları (terminal). |
| kerberos-bak | krb5.conf dosyasında des/arcfour (RC4) etype'larını, allow_weak_crypto, kısa/uzun bilet ömrü ve forwardable ayarların... |
| keycloak-realm-bak | Keycloak realm export JSON'unda parola ilkesi eksikliği, kapalı brute-force koruması, implicit flow ve geniş redirect... |
| kisisel-veri-tara | Metin dosyasında kişisel veri adayı tarar: TCKN algoritması, IBAN mod 97, Luhn kart numarası, telefon ve e-posta; bul... |
| klasik-sifre | Klasik şifreler (öğrenme amaçlı): Sezar, Vigenere, Atbash, ROT13, Rail Fence; Sezar kaba kuvvet çözümü ve olası Sezar... |
| known-hosts-bak | SSH known_hosts dosyasında karmasız (hash'siz) kayıtları, tekrarları, aynı host için farklı anahtarı ve joker CA kull... |
| kopya-bulucu | Bir klasörde yinelenen (aynı içerikli) dosyaları bulur. |
| kritik-varlik-bia | İş etki analizi CSV'si: sürecin kritiklik katmanını, en kötü durum kaybını, RTO/MTPD uyumunu ve bağımlılık RTO tutarl... |
| kubeconfig-bak | kubeconfig dosyasında TLS doğrulama kapatma, gömülü token/anahtar/parola ve http sunucu kullanımını bulur (değer yazd... |
| kural-motoru | JSON-satır (JSONL) loglarına Sigma'dan esinlenen kurallar uygulayan küçük tespit motoru. |
| kv-log-ayristir | key=value biçimli log satırlarını (tırnaklı değerler dahil) tabloya çevirir; anahtar tutarlılığını ve ayrıştırılamaya... |
| kvkk-ihlal-sure | KVKK veri ihlali için farkındalıktan itibaren 72 saatlik Kurul bildirim süresini hesaplar, gecikmeyi ve eksik kontrol... |
| kvkk-kontrol-listesi | KVKK uyum öz değerlendirme kontrol listesi (18 madde): cevap şablonu üretir, cevap dosyasından eksikleri, öncelikleri... |
| last-bak | last -F ve lastb çıktısında root uzaktan girişi, dış IP girişlerini, mesai dışı oturumları, reboot kayıtlarını ve kab... |
| ld-preload-bak | /etc/ld.so.preload dosyasında (normalde boş veya yok) herhangi bir kütüphane girdisini ve geçici dizinden yüklemeyi a... |
| ldap-bak | ldap.conf/slapd.conf dosyasında TLS_REQCERT never, ldap:// düz bağlantı, anonim bind ve gömülü bind parolasını bulur ... |
| leef-ayristir | IBM QRadar LEEF 1.0/2.0 satırlarını ayrıştırır; ayırıcı karakterini (sekme, ^ veya xHH) çözer, yüksek önemli olayları... |
| limits-bak | /etc/security/limits.conf dosyasında sınırsız nproc, core dump ve aşırı ayrıcalıklı kaynak limitlerini arar. |
| lnk-bak | Windows kısayol (.lnk) dosyasının başlığını ayrıştırır: bayraklar, bağıl yol, komut satırı argümanları, çalışma dizin... |
| lnk-yol-bak | Dosya yolu listesinde UNC/WebDAV, temp, çift uzantı, RTLO ve ADS kalıplarını arar. |
| log-bosluk-bak | Zaman damgası boşluklarından log silme şüphesi tespiti. |
| log-ozetle | Genel metin günlük özetleyici: IP/sayıları normalleştirerek en sık satır kalıplarını, saatlik dağılımı ve seviye oran... |
| log-tutarlilik-bak | Zaman damgası geri gitme ve sıçrama tespiti (günlük oynama göstergesi). |
| log-uretici | Diğer araçları (authwatch, olay-zaman-cizelgesi, kural-motoru...) denemek için sentetik log üretir. |
| login-defs-bak | /etc/login.defs dosyasında parola yaşı, umask, şifreleme yöntemi ve deneme sınırı ayarlarını denetler. |
| logrotate-bak | logrotate yapılandırmasında kayıtları silen rotate 0, herkese yazılabilir create modu ve riskli betik komutlarını arar. |
| lsmod-bak | lsmod çıktısında bilinen çekirdek rootkit modül adlarını (diamorphine, reptile, adore-ng vb.) ve şüpheli ad kalıpları... |
| lsof-bak | lsof çıktısında silinmiş ama çalışan ikilileri (deleted), memfd kullanımını, kabuk süreçlerinin dış bağlantılarını ve... |
| macho-bak | Mach-O (macOS/iOS) başlığını ve load command'larını ayrıştırır: mimari, dosya türü, RWX segment, şifreli segment, imz... |
| macos-launchagent-bak | macOS LaunchAgent/LaunchDaemon plist XML'inde RunAtLoad/KeepAlive, gizli yol, geçici dizinden çalıştırma, kabuk/osasc... |
| mail-header-bak | E-posta başlıklarında tutarlılık: From/Return-Path/Reply-To uyuşmazlığı, SPF/DKIM/DMARC sonuçları, taklit görünen ad,... |
| makefile-bak | Makefile'da curl/sh, sudo, rm -rf $(DEĞİŞKEN), sabit /tmp ve TLS'siz indirme kalıplarını arar; make çalıştırmaz Salt ... |
| md-arama | Markdown/metin not klasöründe hızlı, çevrimdışı arama. |
| metasil | JPEG ve PNG dosyalarından üstveriyi siler: EXIF/GPS konumu, cihaz bilgisi, XMP, yorumlar, PNG metin |
| mikrotik-bak | MikroTik RouterOS /export çıktısında açık bırakılmış servisleri (telnet, ftp, api, winbox), varsayılan SNMP community... |
| misp-csv-bak | MISP CSV dışa aktarımında sütunları, tür/değer uyumunu (hash uzunluğu, IP, alan adı), uuid ve tekrarları denetler. |
| mitre-esle | Serbest metindeki teknik ifadeleri (Türkçe/İngilizce) MITRE ATT&CK teknik kimliklerine eşler; gömülü ~80 teknikli küç... |
| mitre-kapsam-bak | Kural listesindeki ATT&CK teknik kimliklerinden taktik bazlı kapsama özeti ve kapsanmayan taktikleri çıkarır. |
| mongod-bak | mongod.conf (YAML ve eski biçim) dosyasında tüm arayüzlere bağlanma, kapalı authorization ve TLS eksikliğini arar. |
| morse-lab | Mors kodunu kodlar ve çözer (harf, rakam, temel noktalama). |
| mount-bak | mount çıktısında /proc/PID üzerine bağlama (süreç gizleme), kritik dizinler üzerine bind, noexec olmayan /tmp ve /dev... |
| mssql-errorlog-bak | SQL Server hata günlüğünde brute force, sa hesabı ve xp_cmdshell açılması tespiti. |
| my-cnf-bak | MySQL/MariaDB my.cnf dosyasında bind-address, skip-grant-tables, local-infile gibi riskli ayarları arar; parola değer... |
| my-cnf-client-bak | MySQL/MariaDB my.cnf dosyasında [client] düz metin parola, kapalı SSL, root kullanımı ve tehlikeli sunucu ayarlarını ... |
| mysql-log-bak | MySQL günlüğünde DROP, şema keşfi, enjeksiyon kalıpları ve brute force tespiti. |
| netrc-bak | ~/.netrc dosyasında düz metin parolaları, default girdisindeki parolayı ve ftp gibi şifresiz hedefleri bulur (parola ... |
| netstat-bak | netstat -ano çıktısında riskli dinleyen portları ve şüpheli dış bağlantıları arar. |
| netuser-bak | net user ve net localgroup administrators çıktısında riskli hesapları arar. |
| nginx-log-bak | nginx/Apache 'combined' erişim günlüğünden istatistik: tek IP baskınlığı, 404 taraması, 401/403 kaba kuvvet, 5xx patl... |
| ngram-bak | Metinde en sık 1-4 harflik dizileri ve tekrarlayan dizi aralıklarını (Kasiski ipucu) listeler. |
| notebook-bak | Jupyter .ipynb çıktılarında/kaynağında sızan sır, e-posta, özel anahtar ve curl/sh hücrelerini bulur Salt okunur; yal... |
| npm-bak | package.json'da postinstall/preinstall betikleri, '*'/latest sürümler ve git/http bağımlılıklarını denetler Salt okun... |
| npmrc-bak | npm .npmrc dosyasında düz metin _authToken/_auth, strict-ssl=false, http kayıt defteri ve proxy parolalarını bulur (m... |
| ntp-bak | ntp.conf ve chrony.conf dosyalarında açık monlist/sorgu, herkese açık allow, yerel saat kaynağı ve yetersiz kaynak sa... |
| oauth-bak | OAuth 2.0 / OIDC yapılandırma JSON'unu (discovery, istemci kaydı) implicit akış, PKCE, redirect_uri jokeri, http uç n... |
| ofis-makro-bak | Office belgelerinde (OOXML zip ve eski OLE2) makro, dış ilişki ve DDE izlerini arar. |
| olay-raporu | Olay bilgilerinden (JSON) düzenli bir Markdown olay raporu üretir. |
| olay-siniflandir | Olay şiddet/öncelik hesaplayıcı: etki, yayılma, veri hassasiyeti ve aciliyetten P1-P4 önceliği ile SLA önerisi üretir. |
| olay-sure-hesap | Olay CSV'sinden MTTD (tespit süresi) ve MTTR (kapanış süresi) ortalama/medyanlarını hesaplar; uzun tespit ve tutarsız... |
| olay-zaman-cizelgesi | Farklı log dosyalarını (SSH, web sunucu, uygulama...) tek bir zaman çizelgesinde birleştirir; |
| olay-zaman-ozet | Zaman damgalı CSV olay dosyalarını birleştirip sıralar; kaynak sayıları, toplam süre ve olaylar arası büyük boşluklar... |
| ole-bak | OLE2 (eski Office/MSI) bileşik dosyasının başlığını ve dizin girdilerini (stream/storage adları) ayrıştırır; makro, g... |
| openapi-bak | OpenAPI/Swagger JSON belgesini güvenlik şeması, http sunucu, kimlik doğrulamasız işlemler ve zayıf şemalar açısından ... |
| openvpn-bak | OpenVPN .ovpn/server.conf dosyasında zayıf cipher/auth, tls-auth eksikliği, comp-lzo ve gömülü kimlik bilgilerini bulur. |
| openwrt-bak | OpenWrt 'uci export' çıktısında WAN'a açık SSH/LuCI, zayıf Wi-Fi şifrelemesi ve WAN'dan gelen trafiğe izin veren güve... |
| pam-bak | /etc/pam.d/* dosyalarında nullok, pam_permit.so kötüye kullanımı, zayıf özet ve faillock eksikliğini arar. |
| parola-politika-bak | Parola politikası ayarlarını NIST 800-63B ilkelerine göre değerlendirir (uzunluk, karmaşıklık zorunluluğu, periyodik ... |
| parola-uret | secrets modülüyle güvenli parola ve parola cümlesi üretir; aday parolaları entropiye göre değerlendirir. |
| parolabekci | Parola gücünü çevrimdışı ölçen küçük araç. |
| passwd-bak | /etc/passwd dosyasında ikinci uid 0, kabuklu sistem hesabı ve parola alanı sorunlarını arar. |
| passwd-degisim-bak | Tek dosyada === ESKI === ve === YENI === bölümleriyle verilen iki /etc/passwd sürümünü karşılaştırır: yeni hesap, uid... |
| pc-denetim | Windows güvenlik ayarlarını salt-okunur kontrol eder; hiçbir ayarı değiştirmez. |
| pcap-liste-bak | tcpdump -nn metin çıktısında en çok konuşanları, port taramalarını ve DNS anormalliklerini bulur (pcap dosyası değil,... |
| pdf-bak | PDF dosyasını pdfid tarzı tarar: /JavaScript, /OpenAction, /Launch, /EmbeddedFile, /AA, /URI, /AcroForm, /Encrypt ana... |
| pe-bak | PE (Windows çalıştırılabilir) başlığını ayrıştırır: bölüm entropisi, derleme zamanı, RWX bölüm, şüpheli import adları. |
| pentest-kapsam-bak | Pentest kapsam listesini denetler: geçersiz veya çok geniş CIDR, ana bilgisayar biti dolu ağ, loopback, çakışan aralı... |
| pfsense-log-bak | pfSense filterlog CSV günlüğünde port tarama ve açık yönetim portu tespiti. |
| pfsense-xml-bak | pfSense config.xml yedeğinde any-any geçiş kuralı, HTTP WebGUI, düz metin parola alanı ve zayıf IPsec PSK uzunluğunu ... |
| pg-hba-bak | PostgreSQL pg_hba.conf dosyasında trust yöntemi, 0.0.0.0/0 erişimi ve zayıf kimlik doğrulama yöntemlerini arar. |
| pgpass-bak | PostgreSQL ~/.pgpass dosyasında joker host, süper kullanıcı, zayıf/kısa parola ve biçim hatalarını bulur (parola mask... |
| phishlens | .eml dosyasında oltalama (phishing) belirtilerini çevrimdışı arayan küçük bir analiz aracı. |
| php-guvenlik-bak | PHP kaynağında eval, system, unserialize, değişkenli include ve SQL birleştirme kalıplarını arar Salt okunur; yalnızc... |
| php-ini-bak | php.ini dosyasında expose_php, allow_url_include, display_errors ve disable_functions gibi riskli ayarları arar. |
| playbook-lint | Markdown IR playbook'unda numaralı adımları, sorumlu ve SLA eksiklerini, adım sırasını ve önerilen başlıkları denetler. |
| pom-bak | Maven pom.xml'de http:// depoları, SNAPSHOT/LATEST sürümleri, system kapsamı ve gömülü parolaları arar Salt okunur; y... |
| port-servis-sozluk | Yaygın portlar için servis adı ve risk notu sözlüğü; nmap/netstat benzeri çıktıdaki açık portları değerlendirir. |
| portnot | İki port taraması sonucunu karşılaştırır ve yeni açılan portları gösterir. |
| postfix-bak | Postfix main.cf dosyasında açık röle (mynetworks 0.0.0.0/0, çıplak permit), TLS eksikliği ve SASL ayarlarını arar. |
| postfix-log-bak | Postfix günlüğünde relay denemesi, SASL kaba kuvvet ve red istatistiği. |
| postgres-log-bak | PostgreSQL günlüğünde brute force, COPY PROGRAM, SUPERUSER verme ve DROP tespiti. |
| powershell-bak | PowerShell komut ve betiklerinde kötüye kullanım izlerini bulur; EncodedCommand içeriğini otomatik çözüp içini de tar... |
| pre-commit-bak | .pre-commit-config.yaml'de dal adı rev, http depo ve eksik sır tarayıcı kancasını denetler Salt okunur; yalnızca Pyth... |
| prefetch-liste-bak | Prefetch (.pf) dosya adı listesinde saldırı araçları, çift uzantı ve keşif kümelerini arar. |
| profile-bak | .bashrc, .profile, /etc/profile.d betiklerinde sudo/ssh/su alias hırsızlığını, PROMPT_COMMAND kötüye kullanımını, LD_... |
| ps-bak | ps auxf çıktısında /tmp'den çalışan süreçleri, bellek kullanan sahte çekirdek iş parçacığı adlarını, madenci/ters kab... |
| py-guvenlik-bak | Python kaynağını ast ile tarar (eval, pickle, yaml.load, shell=True, md5, verify=False, gömülü sır, assert); kod çalı... |
| pypirc-bak | ~/.pypirc ve pip.conf dosyalarında düz metin parola/token, http depo, trusted-host ve extra-index-url (bağımlılık kar... |
| rc-local-bak | /etc/rc.local içinde indir-çalıştır, ters kabuk, /tmp'den başlatma, authorized_keys ekleme ve exit 0 sonrası gizlenmi... |
| rdp-bak | .rdp dosyasında kayıtlı kimlik bilgisi, zayıf doğrulama ve sürücü/cihaz yönlendirmelerini arar. |
| redis-bak | redis.conf dosyasında bind, protected-mode, requirepass ve rename-command eksiklerini arar; parola yazdırılmaz. |
| reg-run-bak | reg export çıktısında Run/RunOnce/Winlogon/IFEO/AppInit kalıcılığını arar. |
| regex-bak | Bir düzenli ifadede (regex) ReDoS (katastrofik geri izleme) riskini statik olarak arar. |
| regex-liste-bak | Satır başına bir regex içeren listede katastrofik geri izleme, derlenemeyen ve aşırı geniş kalıpları statik olarak bu... |
| reply-to-bak | From, Reply-To, Return-Path ve Sender alan adı uyuşmazlığını denetler; kurumsal gönderen + ücretsiz posta yanıt adres... |
| requirements-pin-bak | requirements.txt'te sabitlenmemiş sürüm, URL/git bağımlılığı ve --trusted-host kullanımını bulur Salt okunur; yalnızc... |
| risk-kayit-bak | Risk kayıt defteri CSV'sinde sahibi/işlem planı/tarihi eksik ve bir yıldan eski gözden geçirilmemiş açık riskleri bulur. |
| risk-matrisi | Olasılık x etki (1-5) risk kayıt defteri; ısı matrisi ve özet üretir, JSON dosyada saklar. |
| robots-bak | robots.txt içinde hassas yol ifşasını (.git, yedek, admin) ve hatalı yönergeleri denetler. |
| rpm-dogrulama-bak | rpm -Va çıktısında özet değeri (5) değişmiş ikilileri, kritik komutlarda değişikliği, silinmiş (missing) ikilileri ve... |
| rsa-anahtar-bak | PEM/DER RSA açık anahtardan n, e ve bit uzunluğunu çıkarır; kısa modülü uyarır, özel anahtar içeriğini yazdırmaz. |
| rsa-kucuk-lab | Küçük (ders) RSA anahtarlarını çarpanlara ayırır ve textbook RSA şifresini çözer; zayıf n/e için uyarır. |
| rsa-ortak-modul-lab | Aynı n ile farklı e kullanımının mesajı nasıl açığa çıkardığını gösteren öğretici demo. |
| rtf-bak | RTF belgelerinde gömülü nesne (\objdata, \objemb, \objupdate), çok uzun onaltılık bloklar ve kaçınma amaçlı aşırı iç ... |
| rto-rpo-hesap | Sistemlerin RTO/RPO hedeflerini yedek aralığı ve test edilmiş geri dönüş süresiyle karşılaştırır. |
| s3-policy-bak | S3 bucket policy/ACL JSON'unda herkese açık Principal, koşulsuz joker erişim ve AllUsers ACL'lerini bulur. |
| sandbox-rapor-bak | Basit, kendi şemamıza uyan bir sandbox JSON raporunu doğrular ve tutarlılığına bakar (zorunlu alanlar, puan/etiket uy... |
| schtasks-bak | schtasks /query /fo csv /v çıktısında temp/appdata yolu ve LOLBin kullanan görevleri arar. |
| security-txt-bak | security.txt (RFC 9116) dosyasını zorunlu alanlar, süre dolumu ve şifresiz bağlantılar açısından denetler. |
| services-bak | sc qc veya wmic service CSV çıktısında tırnaksız yol, temp yolu ve kabuk komutlu servisleri arar. |
| sg-json-bak | AWS describe-security-groups JSON çıktısında internete (0.0.0.0/0, ::/0) açık yönetim ve veritabanı portlarını bulur. |
| shadow-bak | /etc/shadow dosyasında boş parola, zayıf özet türü ($1$, $5$, DES) ve eski parolaları arar; özet asla yazdırılmaz. |
| sid-coz | SID'i iyi bilinen hesap/grup ve RID adına çevirir; dosyadaki riskli SID'leri (Everyone, Anonymous, RID 502/518/519) i... |
| sifre-lab | Klasik şifreler (Sezar, Atbash, Vigenère) ve bunları kırma alıştırması. |
| sigma-lint | Sigma YAML kuralını satır tabanlı denetler: zorunlu alanlar, UUID, status/level, tarih, çok geniş seçici, boş falsepo... |
| sir-tara | Push etmeden önce bir klasörde sızmış sır (API anahtarı, token, özel anahtar, parola) arayan küçük tarayıcı. |
| smb-bak | Samba smb.conf dosyasında guest ok, SMB1, yazılabilir paylaşım ve zayıf kimlik doğrulama ayarlarını arar. |
| smb-share-bak | net share çıktısında sürücü kökü/sistem dizini paylaşımlarını, gizli özel paylaşımları ve Everyone/FULL iznini arar. |
| smishing-bak | SMS/DM metinlerinde kısa bağlantı, acil dil, kimlik bilgisi isteği, IP bağlantı ve kısa kod göndereni sezgileri (satı... |
| snmpd-bak | snmpd.conf dosyasında varsayılan (public/private) community adları, kaynak kısıtsız rw erişim ve v1/v2c kullanımını a... |
| snort-kural-bak | Snort/Suricata kural dosyasını denetler: sid/rev/msg eksikliği, tekrar sid, any any -> any any, content yokluğu/kısal... |
| soc-simulator | SOC L1 alarm triyajı alıştırması (terminal). |
| sozluk-bak | Kural sözlüğünde (ad/desen/eylem) tekrarlı, aynı adlı farklı tanımlı ve çelişen eylemli kuralları bulur. |
| spf-dmarc-bak | SPF, DMARC ve DKIM TXT kayıt metinlerini (+all/~all, 10 sorgu sınırı, p=none, kısa anahtar) denetler. |
| sql-bak | SQL betiğinde GRANT ALL, parolasız kullanıcı, WHERE'siz DELETE/UPDATE, DROP ve xp_cmdshell risklerini arar; SQL çalış... |
| sqlite-bak | SQLite veritabanı dosyasının başlığını ve şemasını salt okunur inceler (bellekte deserialize; yalnızca sqlite_master ... |
| squid-bak | squid.conf dosyasında http_access allow all, kapatıcı deny all kuralının eksikliği, açık SNMP/cachemgr ve geniş port ... |
| squid-log-bak | Squid proxy günlüğünü (native biçim): riskli/standart dışı portlara CONNECT tünelleri, engellenen istek yığınları, be... |
| ss-bak | ss -tulpn çıktısında tüm arayüzlerde dinleyen riskli servisleri (telnet, redis, docker API vb.), kötü amaçlı bilinen ... |
| ssh-anahtar-denetim | authorized_keys dosyasındaki riskli anahtarları bulan, salt okunur küçük bir denetim aracı. |
| ssh-brute-ozet | SSH günlüğünden kaynak başına başarısız giriş top-N özeti (metin veya CSV). |
| ssh-config-bak | SSH istemci yapılandırmasında (~/.ssh/config) güvenlik zayıflıklarını bulur. |
| ssh-oturum-bak | who ve w çıktısında dış IP'den açık oturumları, uzaktan root oturumunu, şüpheli çalışan komutları (nc, /tmp) ve aynı ... |
| ssl-ayar-bak | 'openssl s_client' çıktı metnini protokol, şifre takımı, anahtar boyutu, imza özeti, sıkıştırma ve doğrulama sonucu a... |
| steg-bak | Görüntü dosyalarında gizli veri belirtileri arar: PNG IEND, JPEG EOI ve GIF sonlandırıcısından sonra eklenmiş veri, g... |
| stix-bak | STIX 2.1 JSON paketinde zorunlu alanları, kimlik biçimini, zaman damgalarını ve indicator pattern sözdizimini denetler. |
| string-cikar | İkili dosyadan ASCII ve UTF-16LE okunabilir dizeleri çıkarır ve IOC süzgecinden geçirir (URL, IP, e-posta, kayıt deft... |
| su-log-bak | su günlüğünde başarısız denemeler ve servis hesaplarından root'a geçiş tespiti. |
| subdomain-liste-bak | Alt alan adı listesinde iç/test/yönetim hizmeti ifşasını (jenkins, phpmyadmin, admin, dev...), iç TLD'leri ve bozuk g... |
| subnet-alistirma | IPv4 alt ağ (subnet) hesaplayıcı ve alıştırma aracı. |
| subnet-bol | VLSM alt ağ bölme hesaplayıcı: ihtiyaç listesinden en küçük uygun alt ağları büyükten küçüğe yerleştirir; eşit bölme ... |
| sudo-log-bak | sudo günlüğünde başarısız denemeler, root kabuğu ve /etc/sudoers müdahalesi tespiti. |
| sudoers-bak | sudoers dosyasındaki aşırı yetkileri bulan, salt okunur küçük bir denetim aracı. |
| switch-portsec-bak | Cisco tarzı switch yapılandırmasında port-security, BPDU guard, storm-control, DHCP snooping ve DAI eksiklikleri ile ... |
| sysctl-bak | sysctl.conf / sysctl.d dosyasında çekirdek sertleştirme anahtarlarının zayıf ya da eksik değerlerini arar. |
| syslog-ayristir | RFC 3164 ve RFC 5424 syslog satırlarını ayrıştırır; PRI değerini tesis (facility) ve önem (severity) olarak çözer. |
| syslog-seviye-bak | Syslog seviye dağılımı ve anormal sessizlik (sustu) tespiti. |
| systemctl-liste-bak | systemctl list-unit-files çıktısında etkin (enabled) olan bilinmeyen servisleri, taklit/rastgele görünümlü adları (kw... |
| systemd-bak | .service birim dosyalarında kalıcılık (persistence) belirtilerini ve sertleştirme eksiklerini bulan, salt okunur küçü... |
| tasklist-bak | tasklist çıktısında svch0st gibi taklit adları, yanlış yolları ve tekrar eden tekil süreçleri arar. |
| tckn-dogrula | T.C. |
| tedarikci-anket-bak | Tedarikçi güvenlik anketi yanıtlarından (evet/kısmen/hayır, ağırlık 1-5) tedarikçi başına risk skoru ve kritik eksikl... |
| tehdit-profil-ozet | CTI notu metninden IOC (IP, alan adı, hash), ATT&CK tekniği, CVE ve aktör adlarını çıkarır; defang'li göstergeleri ta... |
| terraform-bak | Terraform .tf dosyalarında bulut (AWS/Azure) yanlış yapılandırmalarını bulur. |
| tomcat-log-bak | Tomcat günlüğünde /manager brute force, JSP/WAR yükleme ve yeni WAR dağıtımı tespiti. |
| toplanti-notu-aksiyon | Markdown toplantı notlarındaki 'AKSIYON:' satırlarını çıkarır; sahibi (@isim) veya tarihi eksik ve süresi geçmiş aksi... |
| totp-lab | HOTP (RFC 4226) ve TOTP (RFC 6238) öğrenme laboratuvarı; RFC test vektörleriyle doğrulanır, otpauth URI'lerini denetler. |
| triage-ozet | Linux olay müdahalesinde toplanan komut çıktılarını tek dizinde okuyup, dosya adına göre ilgili *-bak aracını çalıştı... |
| typosquat-uret | Marka alan adından yazım hatası (typosquat) varyantları üretir; DNS/proxy günlüğünden çıkardığınız alan adı listesind... |
| uac-flag-coz | userAccountControl sayısını bayraklara ayırır; PASSWD_NOTREQD, DONT_REQ_PREAUTH, delegation gibi riskli bayrakları iş... |
| ufw-log-bak | UFW BLOCK günlüğünde kaynak başına özet ve port tarama tespiti. |
| url-bak | Bir URL listesinde oltalama ve zararlı bağlantı belirtilerini arar (defang hxxp/[.] yazımını da anlar). |
| url-kodlama-lab | URL yüzde kodlamasını kodlar/çözer; katmanlı kodlama, %00 ve kodlanmış .. |
| user-agent-bak | User-Agent listesini (veya günlük satırlarını) sınıflandırır: saldırı/tarama araçları, boş UA, log4shell/shellshock/X... |
| vaka-metrik-ozet | SOC vaka CSV'sinden şiddet ve kategori dağılımı çıkarır; uzun süredir açık yüksek vakaları ve yüksek yanlış pozitif o... |
| varlik-envanter-bak | CSV varlık envanterini denetler: sahibi, kritikliği ve son yama tarihi boş satırlar, yamasız ve eski OS'li varlıklar. |
| vba-bak | Dışa aktarılmış VBA makrosunda AutoOpen, Shell, WScript.Shell, indirici ve Chr() gizleme kalıplarını arar; makro çalı... |
| veri-siniflandirma-bak | Veri türü adlarından sınıflandırma (Kamuya Açık/Dahili/Gizli/Çok Gizli) önerir; beyan edilen sınıf düşükse veya sınıf... |
| vpn-log-bak | VPN günlüğünde kaba kuvvet, hata sonrası bağlantı ve çok IP'den giriş tespiti. |
| vsftpd-bak | vsftpd.conf dosyasında anonim erişim, TLS (ssl_enable) eksikliği, eski SSL/TLS sürümleri ve chroot ayarlarını arar. |
| web-saldiri | Apache/Nginx erişim loglarında yaygın web saldırı izlerini arar. |
| whois-ayristir | whois metnini ayrıştırıp yeni kayıt, süre dolumu, hold/pendingDelete durumları, ad sunucusu sayısı, transfer kilidi v... |
| windows-olay | Windows Güvenlik olay günlüğü XML dışa aktarımını inceler. |
| wireguard-bak | WireGuard wg0.conf dosyasında geniş AllowedIPs, eksik PresharedKey, DNS sızıntısı ve çakışan eş aralıklarını bulur (a... |
| wmi-konsol-bak | Komut geçmişi/betiklerde WMI kalıcılığı, uzaktan çalıştırma ve gölge kopya silme izlerini arar. |
| wordpress-log-bak | WordPress erişim günlüğünde wp-login/xmlrpc brute force ve yapılandırma sızıntısı tespiti. |
| wp-config-bak | WordPress wp-config.php dosyasını placeholder anahtarlar, WP_DEBUG, zayıf DB parolası, varsayılan önek ve sertleştirm... |
| xor-bul | Tek baytlık XOR ile gizlenmiş içerik arar: 255 anahtarın her biri için bilinen izleri (MZ + DOS saplaması, URL, ZIP/P... |
| xor-hamming-lab | Tekrarlı anahtarlı XOR ile şifrelenmiş hex veriyi Hamming mesafesiyle anahtar uzunluğunu tahmin ederek çözer. |
| yama-sla-hesap | CVSS puanına göre yama SLA süresini (9+: 7 gün, 7+: 30, 4+: 90, altı: 180) hesaplar; geciken ve geç yamalanan zafiyet... |
| yapilandirma-denetim | sshd_config, Dockerfile, nginx ve Apache yapılandırmasında güvenlik zayıflıklarını arar. |
| yara-lite | Basit, kendi biçiminde YARA benzeri kural motoru: dize (nocase), onaltılık dizi ve güvenli regex kalıpları ile koşul ... |
| yedek-dogrula | Kaynak klasör ile yedeğini içerik düzeyinde karşılaştırır. |
| yedek-politika-bak | Yedekleme politikası JSON'unu 3-2-1 kuralına (3 kopya, 2 ortam, 1 saha dışı), değişmezlik, şifreleme ve geri yükleme ... |
| zafiyet-csv-ozet | Tarayıcı zafiyet CSV'sinden seviye dağılımı, kritik/yüksek bulgu grupları, çok host'u etkileyen tekrarlar ve yinelene... |
| zaman-normalize | Karışık biçimli zaman damgalarını (ISO-8601, epoch, Apache, gg.aa.yyyy vb.) ISO-8601 UTC'ye çevirir; saat dilimi ve g... |
| zaman-pencere-bak | Korelasyon: aynı anahtar için T saniye içinde N olay (satır: ZAMAN ANAHTAR ...) olup olmadığına bakar. |
| zip-bak | ZIP arşivinin merkezi dizinini inceler (dosyaları AÇMAZ/çıkarmaz): zip slip yolları, zip bomb sıkıştırma oranı, şifre... |
| zlib-gzip-bak | Sıkıştırılmış baytları gzip/zlib/ham deflate olarak tanır, çıktı sınırıyla açar ve sıkıştırma bombası uyarısı verir. |
