# arac-seti-rehber

Küçük, **çevrimdışı, sadece Python standart kütüphanesiyle** yazılmış savunma/SOC odaklı araçların dizini
ve her biri için **"nasıl anlatırım"** notları. Hiçbirinde API anahtarı, harici servis veya ağ isteği yoktur;
hepsi testlidir (`python -m unittest discover -s tests`).

## Dizin

| Alan | Araç | Ne yapar |
|---|---|---|
| E-posta | **phishlens** | `.eml` dosyasında oltalama belirtileri (SPF/DKIM, Reply-To, link uyuşmazlığı, tehlikeli ek) |
| | **eposta-yolu** | `Received` zinciri: sunucu yolu, gecikme, tutarsızlık |
| Log analizi | **authwatch** | sshd logunda kaba kuvvet / spray / ele geçirme |
| | **web-saldiri** | Web erişim logunda SQLi/XSS/traversal/tarama izleri |
| | **windows-olay** | Windows güvenlik olay XML'inde 4625/4720/1102 vb. |
| | **dns-bak** | DNS tünelleme ve DGA ipuçları |
| | **olay-zaman-cizelgesi** | Farklı logları tek zaman çizelgesinde birleştirir |
| | **kural-motoru** | JSONL loglarına Sigma benzeri kurallar |
| | **log-uretici** | Test için sentetik log |
| Ağ | **ag-analiz** | `.pcap` özeti, port taraması ve şifresiz protokol tespiti |
| | **portnot** | İki tarama sonucunu karşılaştırır |
| | **subnet-alistirma** | IPv4 subnet hesap/alıştırma |
| Analiz araçları | **iocayikla** | Metinden IOC çıkarır (defang/refang) |
| | **jwtbak** | JWT yapılandırma zayıflıkları |
| | **hash-taniyici** | Hash/kodlama tanıma |
| | **baslikbak** | HTTP güvenlik başlığı denetimi |
| | **bagimlilikbak** | Bağımlılıkları yerel zafiyet listesiyle eşleştirir |
| | **yapilandirma-denetim** | sshd_config, Dockerfile, nginx ve Apache denetimi |
| | **ssh-anahtar-denetim** | authorized_keys: zayıf/kısa anahtar, tekrar, kısıtlama eksikliği |
| | **crontab-bak** | crontab kalıcılık avı: curl|sh, ters kabuk, /tmp, @reboot |
| | **sudoers-bak** | sudoers aşırı yetki: NOPASSWD ALL, GTFOBins, joker, env_keep |
| | **systemd-bak** | systemd servis kalıcılığı: /tmp, curl|sh, sertleştirme eksikleri |
| | **hosts-bak** | hosts dosyası: sahte yönlendirme, antivirüs engelleme, localhost kaçırma |
| | **regex-bak** | Regex ReDoS riski (statik) |
| Kendi cihazın | **butunluk** | Dosya bütünlük izleme (SHA-256 + HMAC) |
| | **yedek-dogrula** | Kaynak/yedek içerik karşılaştırma |
| | **kopya-bulucu** | Yinelenen dosya bulucu (silmez) |
| | **pc-denetim** | Windows güvenlik ayarları (salt-okunur) |
| | **baslangic-listesi** | Windows başlangıç girdileri |
| | **metasil** | JPEG/PNG üstveri temizleme |
| | **parolabekci** | Parola gücü ölçer |
| Raporlama | **olay-raporu** | Markdown olay raporu üretir |
| Öğrenme | **soc-simulator** | SOC L1 alarm triyajı alıştırması (24 senaryo) |
| | **kart-tekrar** | Leitner kartları (SOC, İngilizce, Linux, portlar) |
| | **sifre-lab** | Klasik şifreler ve kırma |
| Verimlilik | **calisma-takip** | Çalışma süresi takibi |
| | **haftalik-ozet** | Haftalık özet raporu |
| | **md-arama** | Not klasöründe arama |
| | **url-bak** | URL listesi: @ yanıltması, gizli IP, punycode, çift uzantı, açık yönlendirme |
| | **ssh-config-bak** | ~/.ssh/config: StrictHostKeyChecking no, ForwardAgent, zayıf şifre |
| | **env-bak** | .env: zayıf/boş sır, DEBUG, ALLOWED_HOSTS=*, bağlantı dizesinde parola (değer göstermez) |
| | **github-actions-bak** | GitHub Actions: betik enjeksiyonu, pull_request_target, SHA sabitleme, izinler |
| | **k8s-bak** | Kubernetes YAML: privileged, hostPath/docker.sock, RBAC joker, :latest |
| | **terraform-bak** | Terraform: 0.0.0.0/0, public S3, publicly_accessible, şifreleme, gömülü parola |
| | **iam-policy-bak** | AWS IAM politikası: Action *, NotAction, yetki yükseltme, Principal * |

## Ortak tasarım ilkeleri (mülakatta söylenebilecekler)

- **Güvenilmeyen girdi varsayımı:** her araç dosya boyutunu sınırlar, çıktıdan kontrol/yön karakterlerini temizler
  (terminal enjeksiyonu), HTML/Markdown/CSV çıktısında kaçış yapar.
- **Salt-okunur ve geri alınabilir:** analiz araçları dosyaları değiştirmez; silme yapan araç yoktur.
- **Sır yönetimi:** anahtar gerekiyorsa ortam değişkeninden alınır (`BUTUNLUK_KEY`); koda/repoya yazılmaz.
  Parola/token komut satırı argümanı olarak alınmaz (kabuk geçmişi).
- **Dürüst sınırlar:** her README "ne yapmaz" bölümü içerir; sonuçlar ipucudur, kesin hüküm değildir.
- **Testler:** gerçek veriye bağlı değil, sentetik ve belgeleme amaçlı IP aralıklarıyla (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24).

## "Nasıl anlatırım" örnekleri

**phishlens:** "Oltalamada tek bir kesin işaret yoktur; bu yüzden puanlı çalışan bir sezgisel analizci yazdım.
Authentication-Results'taki SPF/DKIM/DMARC sonucunu, From ile Reply-To alan adı uyuşmazlığını, link metni ile gerçek
hedef farkını ve çift uzantılı ekleri puanlıyor. Linkleri defang ediyorum ki analist yanlışlıkla tıklamasın."

**authwatch:** "Kaba kuvveti kayan zaman penceresiyle sayıyorum, spray'i tek IP'nin farklı kullanıcı sayısıyla, en
kritik olanı ise başarısız denemelerden hemen sonra gelen başarılı girişle (olası ele geçirme) yakalıyorum."

**butunluk:** "Sadece hash karşılaştırmak yetmez, saldırgan baseline'ı da güncelleyebilir. Bu yüzden baseline'ı
HMAC ile imzalıyorum; anahtar ortam değişkeninden gelir. İmza silinirse bunu da ayrı bir durum olarak yakalıyorum."

**soc-simulator:** "L1 triyajını pratik etmek için gerekçeli senaryolar yazdım: her senaryoda doğru karar kadar
nedeni de öğreniliyor. Yanlış alarm senaryoları da var; çünkü iyi analist her şeyi yükseltmez."

**kural-motoru:** "Sigma'nın fikrini küçültüp JSON kurallarıyla yaptım: alan operatörleri, ve/veya/degil, eşik
(pencere + grup) desteği. Regex uzunluğu sınırlı; kuralların güvenilir kaynaktan olması gerektiğini README'de belirttim."

**ag-analiz:** "pcap'i elle ayrıştırdım (libpcap başlığı, Ethernet/IPv4/TCP/UDP). SYN-ACK'sız SYN'leri farklı hedef
portlara göre sayarak tarama tespit ediyorum; sınırlarımı (pcapng, IPv6 yok) açıkça yazdım."

## Sınırlar

Bunlar öğrenme ve kişisel kullanım amaçlı küçük araçlardır; üretim SIEM/EDR çözümlerinin yerini tutmaz.
Gerçek sistemlerde yalnızca sahibi olduğun veya yazılı izin aldığın verilerde kullan.
