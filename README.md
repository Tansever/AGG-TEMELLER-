# AGG-TEMELLER-

OSİ MODELİ------------------------------------------------------------------------------------------------------
Neden katman var (kısa cevap):
Her katman tek bir işe bakar. Bir sorun çıkınca "hangi katmanda?" diye bakıp orayı çözersin. Ayrıca bir katmanı değiştirince diğerleri etkilenmez (mesela WiFi'den kabloya geçersin, üst katmanlar aynı kalır).

7	Application	(UYGULAMA) kullanıcının gördüğü uygulama (tarayıcı, mail)
Senin gördüğün, kullandığın katman. Tarayıcı, mail programı, WhatsApp... Buradaki protokoller: HTTP, HTTPS, FTP, DNS.
Benzetme: Mektubu yazan ve okuyan sen.

6	Presentation(SUNUM)	veriyi düzenler, şifreler (encryption)
Veriyi, uygulamanın anlayacağı formata çevirir. Üç iş:
Şifreleme (encryption) — mesela HTTPS'deki şifreleme burada
Sıkıştırma — dosyayı küçültme
Format çevirme — veriyi doğru biçime sokma

5	Session	(OTURUM) bağlantıyı açar/kapatır, oturumu yönetir
Katman 5: Session (Oturum)
İki cihaz arasındaki konuşmayı (oturumu) yönetir: başlatır, açık tutar, bitince kapatır.
Benzetme: Telefon görüşmesi gibi. Açarsın, konuşursun, kapatırsın. Session katmanı bu "açma-kapama"yı yönetir.

4	Transport	(TAŞIMA) veriyi parçalara böler, TCP/UDP burada
Transport (Taşıma)   TCP/UDP
Bu katman, veriyi karşıya düzgün ve eksiksiz ulaştırmaktan sorumlu. İki işi var:
Parçalama: Büyük veriyi küçük parçalara böler (segment), karşıda birleştirir.
Yöntem seçme: Veriyi TCP mi UDP mi ile göndereceğine karar verir.
TCP ve UDP'yi bugün ayrıca derinlemesine işleyeceğiz (Çarşamba konusu), şimdilik sadece şunu bil:
TCP → garantili, sıralı, eksiksiz (önemli veriler: web, mail, dosya)
UDP → hızlı ama garantisiz (canlı yayın, oyun, video görüşme)
Benzetme: TCP = taahhütlü posta (teslim garantili, imza alınır). UDP = normal mektup kutusuna atmak (hızlı ama "ulaştı mı?" takibi yok

3	Network (Ag)	adresleme ve yönlendirme, IP burada
Katman 3: Network (Ağ)
Bu katman, farklı ağlar arasında veri taşır. Data Link aynı ağdaydı; Network ise senin ağından çıkıp internetteki başka bir sunucuya ulaşmayı sağlar.
En önemli kavramı: IP adresi.
IP adresi = cihazın ağdaki adresi. Şuna benzer: 192.168.1.5
Veri, IP adresine bakılarak doğru yere yönlendirilir (routing).
MAC sabitti; IP ise değişir (başka ağa bağlanınca IP'n değişir).
Benzetme:
MAC = kimlik numaran (sabit, doğuştan)
IP = ev adresin (taşınınca değişir)
Bu katmanda veri packet (paket) halinde gider. Örnek cihaz: router (yönlendirici) — farklı ağları birbirine bağlayan cihaz.

2	Data Link(VERİ BAGI)	aynı ağdaki cihazlar arası, MAC adresi
Data Link (Veri Bağı)
Bu katman, aynı ağdaki cihazlar arası iletişimden sorumlu. Yani senin evindeki modem, telefon, bilgisayar — hepsi aynı ağda, bunların arasındaki konuşma bu katmanda.
En önemli kavramı: MAC adresi.
MAC adresi = her cihazın fiziksel kimlik numarası. Üretimde verilir, değişmez. Şuna benzer: 00:1A:2B:3C:4D:5E.
Her ağ kartının kendine ait, dünyada tek bir MAC adresi vardır.
Aynı ağdaki cihazlar birbirini MAC adresiyle bulur.
Benzetme: MAC = kimlik numaran gibi (doğuştan, değişmez). IP ise (birazdan göreceğiz) ev adresin gibi (taşınınca değişir).
Bu katmanda veri frame (çerçeve) denen paketler halinde gider. Örnek cihaz: switch.

1	Physical(FİZİKSEL) 	kablo, sinyal, fiziksel donanım
Katman 1: Physical (Fiziksel)
En alttaki katman. İşi en basit: veriyi fiziksel sinyale çevirip karşıya göndermek.
Burada veri artık 1'ler ve 0'lar (bit) halindedir. Physical katman bunları:
kabloda → elektrik sinyali
fiberde → ışık
WiFi'de → radyo dalgası
Örnek cihazlar: ethernet kablosu, hub, sinyal.

Şimdilik hepsini ezberlemene gerek yok. Önce şunu oturtalım: veri gönderilirken yukarıdan aşağı (7→1), alınırken aşağıdan yukarı (1→7) gider.

TCP/IP MODELİ-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

2. TCP/IP  MODELİ (4 katman)
OSI’nin sadeleştirilmiş, gerçekte kullanılan hali. Aynı işleri yapar, bazı katmanları birleştirir.
TCP/IP (4)	OSI’de karşılığı

Application	5+6+7 (Session+Presentation+Application)
Transport	4
Internet	3 (Network)
Network Access	1+2 (Physical+Data Link)
• OSI’nin üst 3 katmanı → tek Application
• OSI’deki Network → TCP/IP’de Internet (dikkat: Network Access alt 2 katmandır, karıştırma)
• TCP/IP = modelin adı. TCP = Transport’taki garantili taşıma protokolü (UDP’nin kardeşi). Farklı şeyler.

IP ADRESLEME-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

IP adresi (ağ + host)
Bir IP 4 oktet (parça): 192.168.1.5, her oktet 0-255.
IP iki kısımdan oluşur:
• Ağ kısmı → hangi ağdasın
• Host kısmı → o ağdaki hangi cihazsın
Benzetme (telefon): 0532 = operatör (ağ), 123 45 67 = numaran (host).
Aynı ağdaki cihazların ağ kısmı aynı, host kısmı farklı. Örnek: 192.168.1.10 ve 192.168.1.55 /24’te aynı ağta (ilk 3 parça aynı).
IP adresinin iki kısmı
Bir IP: 192.168.1.5
Bu adres aslında ikiye ayrılır:
Ağ kısmı (network) → hangi ağdasın
Host kısmı → o ağdaki hangi cihazsın
Benzetme (telefon):
0532 123 45 67
0532 = operatör (ağ kısmı)
123 45 67 = senin numaran (host kısmı)
Aynı ağdaki bütün cihazların ağ kısmı aynıdır, sadece host kısmı farklıdır. Mesela evindeki cihazlar:
192.168.1.5
192.168.1.6
192.168.1.7
İlk üç parça (192.168.1) hep aynı = ağ kısmı. Son parça değişiyor = host kısmı.

SUBNETTİNG-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

/sayı = ağ kısmının bit sayısı. IP toplam 32 bit. /24 = ilk 3 oktet ağ, son oktet host.

Cihaz sayma, 3 adım:
1.  32 − /sayı = host bit
2.  2^(host bit) = toplam adres
3.  − 2 = kullanılabilir cihaz
(−2 çünkü: ilk adres = ağ adresi, son adres = broadcast, cihaza verilmez.)

Ezber tablo:
CIDR	Host bit	Toplam	Cihaz
/24	8	256	254
/25	7	128	126
/26	6	64	62
/27	5	32	30
/28	4	16	14
2’lik tabloyu bil (256-128-64-32-16), hepsinden −2 = cihaz.
Ters soru (kaç cihaz lazimsa hangi /x): İhtiyacı karşılayan en küçük 2’nin kuvvetini bul → o üs = host bit → /x = 32 − host bit. Örnek: 7.457.651 cihaz → 2^23 (8.3M) yeter → host 23 → /9.

Önce şu formül (subnetting'in kalbi):
Host kısmında kaç bit kalıyorsa, cihaz sayısı ona göre.

/24 → host 8 bit → 2⁸ = 256 adres → −2 = 254
/25 → host 7 bit → 2⁷ = 128 adres → −2 = 126
/26 → host 6 bit → 2⁶ = 64 adres → −2 = 62
/27 → host 5 bit → 2⁵ = 32 adres → −2 = 30
/28 → host 4 bit → 2⁴ = 16 adres → −2 = 14

Mantık: / sayısı büyüdükçe ağ büyür, host küçülür, cihaz sayısı azalır.
Kolay yol: 32'den / sayısını çıkar = host bit sayısı.
/26 → 32 − 26 = 6 bit host → 2⁶ = 64 → −2 = 62 cihaz

SUBNETTING NOTU
IP = ağ kısmı + host kısmı

IP 4 oktet (parça): 192.168.1.5, her oktet 0–255
Ağ kısmı = hangi ağdasın, host kısmı = o ağdaki hangi cihaz
Aynı ağdaki cihazların ağ kısmı aynı, host kısmı farklı
/sayı ne demek?

IP toplam 32 bit (4 oktet × 8 bit)
/sayı = ağ kısmının bit sayısı
/24 → ilk 3 oktet ağ, son oktet host
Cihaz sayma — 3 adım:
32 − /sayı = host bit
2^(host bit) = toplam adres
− 2 = kullanılabilir cihaz
(−2 çünkü: ilk adres = ağ adresi, son adres = broadcast, cihaza verilmez)
Ezber tablo:

CIDR	Host bit	Toplam adres	Cihaz
/24	8	256	254
/25	7	128	126
/26	6	64	62
/27	5	32	30
/28	4	16	14

(2'lik tabloyu bil: 256-128-64-32-16, hepsinden −2 = cihaz)
Kural: /sayı büyüdükçe → ağ büyür, host küçülür, cihaz azalır.
Blok (kutu) mantığı:

Blok büyüklüğü = toplam adres (örn /28 → 16'şar)
Bloklar: 0–15, 16–31, 32–47...
Her blokta: ilk adres = ağ, son adres = broadcast, aradakiler = cihaz
Örnek: /28'de 192.168.1.20 → 16–31 kutusunda → ağ .16, broadcast .31, cihazlar .17–.30

Host bit	Cihaz (~)	/x
8	254	/24
10	1022	/22
12	4094	/20
14	16382	/18

TCP VE UDP-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

TCP = güvenilir, garantili yöntem.

Veriyi gönderir, karşının aldığını kontrol eder
Bir parça kaybolursa tekrar gönderir
Sırayı korur
Ama bu kontroller yüzünden biraz yavaş
Nerede: web (HTTP/HTTPS), mail, dosya indirme — yani her parçası önemli olan şeyler.
UDP = hızlı ama garantisiz yöntem.

Veriyi gönderir, arkasına bakmaz ("aldın mı?" diye sormaz)
Parça kaybolursa kaybolur, tekrar göndermez
Ama çok hızlı
Nerede: canlı yayın, online oyun, video görüşme — yani hız, mükemmellikten önemli olan şeyler. (Videoda 1 kare kaybolsa fark etmez, ama donma olsa batar.)
Benzetme:
TCP = taahhütlü kargo (imza alınır, kaybolursa tekrar gönderilir, ama yavaş)
UDP = broşürü kapıya bırakmak (hızlı, ama ulaştı mı bilinmez)

3LÜ EL SIKIŞMA HANDSHAKE-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

3’lü El Sıkışma (3-way handshake)
Sadece TCP’de var (UDP onay beklemez). Bağlantı kurmadan önce iki taraf anlaşır:
1. SEN  → SYN     → SUNUCU   (bağlanmak istiyorum)
2. SEN  ← SYN-ACK ← SUNUCU   (tamam, ben de hazırım)
3. SEN  → ACK     → SUNUCU   (anlaştık, başlıyoruz)
• SYN = başlayalım mı? (synchronize)
• ACK = tamam, anladım (acknowledge)
• Benzetme: Alo? → Alo buyur? → Tamam dinliyorum.
Güvenlik — SYN flood: Saldırgan sürekli SYN gönderir ama 3. adımı (ACK) hiç göndermez. Sunucu yarım bağlantılarla boşuna bekler, kaynağı tükenir.

YAYGIN PORTLAR---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Port = bilgisayardaki kapı numarası. Her servisin bilinen bir portu var. Pentest’te altın değerinde: tarayınca hangi port açık, oradan hangi servis var anlarsın.
Port	Servis	Ne işe yarar
21	FTP	dosya transferi
22	SSH	güvenli uzak bağlantı
25	SMTP	mail gönderme
53	DNS	alan adı → IP çevirme
80	HTTP	web (şifresiz)
139	NetBIOS	Windows ağ paylaşımı
443	HTTPS	web (şifreli)
445	SMB	Windows dosya paylaşımı
3306	MySQL	veritabanı
3389	RDP	Windows uzak masaüstü
En kritik 6: 22 (SSH), 53 (DNS), 80 (HTTP), 443 (HTTPS), 3306 (MySQL), 3389 (RDP).
Karışan ikili: 3306 = MySQL, 3389 = RDP.

file:///home/cemre/%C4%B0ndirilenler/Ag%20Temelleri%20Calisma%20Notu.pdf


DNS--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

DNS = isimden IP bulma
Sen tarayıcıya google.com yazarsın ama bilgisayarlar isimle değil IP ile konuşur. DNS, ismi IP'ye çeviren sistemdir.
Benzetme: telefon rehberi. Sen "Ahmet" dersin, rehber onun numarasını bulur. DNS de "google.com" dersin, IP'sini bulur (örn. 142.250.187.14).
Akış:

google.com yazarsın
Bilgisayar DNS sunucusuna sorar: "google.com'un IP'si ne?"
DNS cevap verir: "142.250.187.14"
Bilgisayar o IP'ye bağlanır
Hatırla: DNS portu 53'tü (dünkü port listesinden).
Küçük bir ek bilgi (pentest için işine yarar): DNS'te farklı kayıt türleri var, en önemlileri:
A kaydı → domain'i IPv4 adresine çevirir (en temel olan)
MX kaydı → mail sunucusunu gösterir
CNAME → bir domain'i başka bir domain'e yönlendirir (takma ad gibi)

DHCP-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

DHCP = bir cihaz ağa bağlanınca ona otomatik IP veren sistem.
Düşün: Telefonun WiFi'ye bağlandığında sen elle IP yazmıyorsun değil mi? Otomatik bir IP alıyor. İşte onu veren DHCP.
Benzetme: Bir otele giriş yapınca resepsiyon sana oda numarası verir. DHCP de ağa gelen cihaza "sen şu IP'yi kullan" diye numara verir.
Soru: Sence neden her cihaza elle IP vermek yerine DHCP (otomatik) kullanılır?
Tam isabet ✅ Binlerce cihaza elle IP vermek imkansız, hem de çakışma olur (iki cihaza aynı IP denk gelir). DHCP hepsini otomatik, çakışmasız halleder.

Kısa ek: DHCP'nin IP verme süreci 4 adımdır, baş harfleri DORA:

Discover → cihaz "IP arıyorum" diye bağırır
Offer → DHCP "al sana şu IP" der
Request → cihaz "tamam bunu istiyorum" der
Acknowledge → DHCP "onaylandı, senindir" der

İsmini (DORA) ve mantığını bil yeter.

ARP------------------------------------------------------------------------------------------------------------

ARP = IP'den MAC bulma. (DNS isim→IP yapıyordu, ARP ise IP→MAC yapar.)
Hatırla: Aynı ağda cihazlar birbirini MAC adresiyle bulur (dünkü Data Link katmanı). Ama sen IP biliyorsun, MAC'i bilmiyorsun. İşte ARP, "şu IP'nin MAC'i ne?" sorusunu çözer.
Benzetme: Bir apartmanda "5 numaralı daire kimin?" diye sorup kapıyı bulmak gibi. IP = daire no, MAC = kişinin kimliği.

Akış:
192.168.1.5'e veri göndereceksin ama MAC'ini bilmiyorsun
ARP ağa sorar: "192.168.1.5 kimde? MAC'ini söyle"
O cihaz cevap verir: "benim MAC'im şu"
Artık veriyi gönderebilirsin

NAT------------------------------------------------------------------------------------------------------------

NAT = evindeki tüm cihazların, dışarıya tek bir IP ile çıkmasını sağlar.

Şöyle düşün: Evinde telefon, bilgisayar, TV var. Her birinin iç IP'si farklı (192.168.1.5, 192.168.1.6...). Ama internete çıkınca hepsi modemin tek dış IP'siyle görünür.
Benzetme: Bir şirketin tek santral numarası gibi. İçeride herkesin dahili numarası var ama dışarıya hep aynı santral numarası görünür. NAT da içerideki özel IP'leri, tek bir genel IP'ye çevirir.
Neden var? Çünkü IPv4 adresleri tükendi. Herkese ayrı genel IP yetmiyor, bu yüzden bir ağ tek IP paylaşıyor.
İki tür IP ayrımı:

Özel (private) IP → ev/ofis içi (192.168.x.x, 10.x.x.x)
Genel (public) IP → internette görünen
---------------------------------------------------------------------------------------------------------------
Protokol	           Ne yapar	                       Çevirir
DNS	                 isimden IP bulur	               domain → IP
DHCP	               otomatik IP verir	             (cihaza IP dağıtır)
ARP	                 IP'den MAC bulur	               IP → MAC
NAT	                 iç IP'yi dış IP'ye çevirir	     özel IP → genel IP


WİRESHARK------------------------------------------------------------------------------------------------------

Wireshark nedir: Ağdan geçen paketleri yakalayıp gösteren program. Bilgisayarın internetle konuşurken gönderip aldığı her şeyi tek tek görürsün. (Pentest'te ağı dinleyip veri akışını görmek için kullanılır.)

İzin sorunu (Linux): "Yerel arabirimlerde yakalama izniniz yok" hatası alırsan:

sudo usermod -aG wireshark $USER   # kendini wireshark grubuna ekle
newgrp wireshark                   # grubu o terminalde aktif et
wireshark                          # tekrar aç

Yakalamaya başlama: Arayüz listesinden WiFi olana (wlan0) çift tıkla. Paketler akmaya başlar.

Filtre çubuğu: En üstteki uzun kutu. Oraya yazıp Enter'a basınca sadece o tür paketler kalır:

dns → sadece DNS paketleri
http → sadece HTTP paketleri

DNS'i görmek:

dns filtresi uygula
Standard query = soru ("şu domainin IP'si ne?")
Standard query response = cevap (domain → IP)
Örnek: api.github.com → 140.82.121.5
Hepsi port 53'ten gider

HTTP'yi görmek:

http filtresi uygula
Düz HTTP nadir (çoğu site HTTPS), test için http://neverssl.com aç
GET / = "bu sayfayı bana ver" (temel HTTP isteği)
Detayda: Host (hangi site), User-Agent (tarayıcı/cihaz)

Güvenlik dersi: HTTP şifresizdir → Wireshark her şeyi düz yazı gösterir (site, veri, hatta şifre). HTTPS şifrelidir → saldırgan dinlese bile okuyamaz. HTTPS'in önemi tam bu.

NMAP-----------------------------------------------------------------------------------------------------------

Nmap nedir: Bir hedefi (IP veya ağ) tarayıp hangi portları açık, hangi servisler çalışıyor onu bulan program. Pentest'te ilk yaptığın şey budur: "karşıda ne var?" diye bakmak.

-sS → SYN taraması (gizli tarama)
Hatırla, TCP'de 3'lü el sıkışma vardı: SYN → SYN-ACK → ACK.
-sS şunu yapar: Sadece SYN gönderir, cevap gelince (SYN-ACK) "port açık" diye anlar ama 3. adımı (ACK) göndermez, bağlantıyı yarıda keser.
Neden? Çünkü bağlantı tam kurulmadığı için hedef bunu loglamaz (kaydetmez). Yani daha sessiz/gizli bir tarama. Pentest'te en çok kullanılan tarama budur.
Benzetme: Kapıyı çalıp, açılınca "açık demek ki" deyip kaçmak gibi — içeri girmeden anlarsın.
Not: -sS genelde root/sudo ister:
sudo nmap -sS 192.168.1.5

-sV → servis sürümü (version) tespiti
-sS sana "22 portu açık" der ama üzerinde ne çalıştığını tam söylemez. -sV ise o portta hangi servis ve hangi sürüm olduğunu bulur.
Örnek fark:
-sS → "22 açık"
-sV → "22 açık, OpenSSH 8.9 çalışıyor"
Neden önemli? Çünkü sürüm bilgisi altın değerinde. "OpenSSH 8.9" gibi bir sürüm görürsen, o sürümün bilinen açıklarını (zafiyetlerini) araştırırsın. Pentest'in kalbi bu.
Benzetme: Kapının açık olduğunu bilmek bir şey (-sS), ama "bu kapı 2010 model, kilidi zayıf" demek (-sV) saldırı için çok daha değerli.
nmap -sV 192.168.1.5


-sC → varsayılan scriptlerle tarama
Nmap'in içinde hazır küçük scriptler var (NSE = Nmap Scripting Engine). -sC, bu hazır scriptleri çalıştırıp hedef hakkında ekstra bilgi toplar.
Ne tür bilgi? Mesela:
Web sunucusunun başlık bilgileri
Anonim FTP girişi açık mı
SSL sertifika detayları
Bilinen bazı zayıflıklar
Yani -sV "ne çalışıyor" derken, -sC "bu servisle ilgili ilginç/zayıf şeyler var mı" diye otomatik kontrol eder.
nmap -sC 192.168.1.5


-p- → bütün portları tara
Normalde Nmap sadece en yaygın 1000 portu tarar (hız için). Ama bir servis 1000'in dışında bir portta olabilir (mesela 8080, 54321). -p- ile 65535 portun hepsini tarar.
nmap -p- 192.168.1.5
Artısı: hiçbir portu kaçırmazsın
Eksisi: çok daha yavaş (tüm kapıları tek tek deniyor)
Ek bilgi: Belirli portu da seçebilirsin:
-p 22 → sadece 22
-p 22,80,443 → bunlar
-p- → hepsi


-O → işletim sistemi tespiti (büyük O harfi)
-O, hedefin hangi işletim sistemini kullandığını tahmin eder (Windows mı, Linux mi, hangi sürüm).
sudo nmap -O 192.168.1.5

Nmap nedir: Bir hedefi (IP/ağ) tarayıp hangi portların açık, hangi servislerin çalıştığını bulan araç. Pentest'te ilk adım: "karşıda ne var?"

En basit:
nmap 192.168.1.5          # tek hedef
nmap 192.168.1.0/24       # tüm ağ

Flag'ler:
Flag	Ne yapar
-sS	SYN (gizli) tarama — sadece port açık mı bakar
-sV	servis + sürüm tespiti
-sC	varsayılan scriptlerle ekstra bilgi
-p-	bütün portları (65535) tara
-O	işletim sistemi (OS) tespiti

Detaylar:
-sS → SYN gönderir, SYN-ACK gelince "açık" der ama ACK göndermez (el sıkışmayı yarıda keser). Hedef loglamaz → gizli. Genelde sudo ister.
-sV → sadece "22 açık" değil, "22 açık, OpenSSH 8.9" der. Sürüm = açık/zafiyet araştırmak için altın değerinde.
-sC → Nmap'in hazır scriptleri (NSE) çalışır, ekstra bilgi/zayıflık toplar. -sV ile çok birlikte kullanılır.
-p- → normalde sadece en yaygın 1000 port taranır; -p- hepsini tarar. Daha kapsamlı ama yavaş.
-p 22 → tek port, -p 22,80,443 → belirli portlar
-O → OS tespiti (Windows/Linux + sürüm). Saldırı yöntemi OS'a göre değişir. sudo ister.

Sık kullanılan kombinasyon:
sudo nmap -sS -sC -sV 192.168.1.5     # gizli + script + sürüm
sudo nmap -sS -sV -p- -O 192.168.1.5  # kapsamlı tarama

















































