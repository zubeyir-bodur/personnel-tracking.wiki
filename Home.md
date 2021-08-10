This project is the continuation of [this project](https://github.com/zubeyir-bodur/Construction-Personal-Tracking-System). Below is the description sent by the client, both in English and in Turkish.

### Kare Kod ile personel takip uygulaması:

1)	Bir inşaat firması şantiyelerinde üst düzey personellerin farklı bölgelere giriş-çıkış zamanlarını takip etmek istemekte.
2)	Şantiyede 3000 kişi çalışmakta. Personellerden 500 tanesi mimar, mühendis, bölüm şefi, şanfite şefi görevlerini üstlenmekte.
3)	Şantiye içerisinde farklı farklı giriş-çıkış yapılabilecek 15 bölge bulunmakta.
4)	Herbir üst düzey personel herbir bölgede işlerin devamı, kontrolü ve diğer personellerin takibini yapmakta.
5)	Biz firma olarak örneğin Ali Kara isimli mühendisin bu 15 farklı bölgeye gün içerisinde ne zaman giriş yaptı ne zaman çıkış yaptı görmek istiyoruz.
6)	Personeller illa ki hergün her yere giriş çıkış yapacak diye bir şart yok. Farkı farklı günlerde her bölgeye giriş yapabileceği gibi sadece tüm günü 1 bölgede de geçirebilir.
7)	Ancak bazı personeller var ki (örneğin şantiye şefi) hergün her böygeye giriş çıkış mutlaka yapmalı.
8)	Ayrıca yaz dönemi yaklaştığı için bazı personellerimiz yıllık izin hak ettiler. Onların yıllık izinde olduğu zamanları da bilmek istiyoruz ki tatilde oldukları zamanlarda giriş çıkış yapamayacakları için problem oluşmasın.
9)	Biz aplikasyondan, mobil uygulamadan falan anlamayız; Biz biliyoruz ki bizde 3000 personel çalışıyorsa 3000’i de akıllı telefon kullanıyor ve telefonlarının kameraları var.
10)	Bize bu 15 bölge için içerisinde, firma adı, bölge adı, latitude-longitude bilgisi olan kare kodlar oluşturun biz onları bölgelerin girişlerine A4 çıktısı alarak yapıştırırız. Personel o kare kodu okutarak giriş-çıkış yapar.
11)	Bize bir web uygulaması hazırlarsınız, bir sayfa açılır personel açılan sayfada kimlik numarasını yazar, kamera açılır, telefonun kamerası kare kodu okur, o gün ilk defa o kare kodu okutuyorsa giriş, ikinci kez okutuyorsa çıkış yapmış olur.
12)	Gün içerisinde aynı bölgeye birden fazla kez giriş çıkış yapabilir, bunda sorun yok. Ama biz mutlaka ne zaman giriş yaptı, ne zaman çıkış yaptı bilmeliyiz. Ayrıca personel o gün çıkış yapmayı unuttu ve eve gitti diyelim. Gün sonunda system o personele otomatik olarak çıkış yaptırabilmeli.
13)	Biz aylık olarak personellerin bu giriş çıkışlarını raporlamak excel çıktısı almak, insan kaynaklarına ay sonunda otomatik olarak mail attırtmak ve kullandığımız başka bir personel yönetim uygulamasına dış kaynak verisi olarak yükletmek istiyoruz. Bu raporlarda personelin giriş çıkış yaptığı bölge, zamanı, çıkış yapmayı unutup system otomatik olarak çıkış mı yaptırdı vs gibi bilgileri görmek istiyoruz. Personel yönetim sistemi için gerekli olan çıktının formatının JEYSIN 😊 olduğunu biliyoruz sadece.
14)	Şirketiminiz bir server’ı var ama çok hızlı değilmiş, üzerinde MS-SQL koşturuyormuş ve windows server 2016 yüklüymüş ve 4gb ram’e sahipmiş. Sistemci arkadaş  Dat Net Kor 😊 diye birşeyden bahsetti onu da kurmuş mu kuracak mıymış, neymiş, yazılımcı arkadaşlara öyle söyle anlarlar dedi. Siz ne olduğuna bakar anlarsınız.
15)	Süremiz biraz kısıtlı şantiyede isler başladı ve biz hızlıca personeli takibe başlamak istiyoruz.


### Personnel tracking application with QR Code:

1) A construction company wants to track the entry-exit times of senior personnel in different regions at its construction sites.
2) 3000 people work at the construction site. 500 of the personnel undertake the duties of architects, engineers, department chiefs and construction chiefs.
3) There are 15 zones within the construction site where different entrances and exits can be made.
4) Each senior personnel is responsible for the continuation and control of the works in each region and the follow-up of other personnel.
5) We, as a company, would like to see, for example, when the engineer named Ali Kara entered and exited these 15 different regions during the day.
6) There is no requirement that the personnel will enter and exit every place every day. The difference is that they can enter each region on different days, or they can spend the whole day in only one region.
7) However, there are some personnel (for example, the site manager) who must enter and exit every area every day.
8) In addition, some of our staff deserved annual leave as the summer season is approaching. We also want to know when they are on annual leave so that there is no problem as they cannot enter and exit when they are on vacation.
9) We do not understand application, mobile application or anything; We know that if we have 3000 employees, 3000 of them use smartphones and their phones have cameras.
10) For these 15 regions, we create QR codes with company name, region name, latitude-longitude information, and we paste them into the entrances of the regions by printing out A4. The staff makes entry and exit by reading that QR code.
11) You prepare a web application for us, a page opens, the staff writes the ID number on the page that opens, the camera turns on, the phone's camera reads the QR code, if it reads that QR code for the first time that day, it logs in, if it reads it a second time, it logs out.
12) You can enter and exit the same area more than once during the day, no problem. But we must know when he logged in and when he left. Also let's say the staff forgot to check out that day and went home. At the end of the day, the system should be able to log out those personnel automatically.
13) We want to report these entries and exits of the personnel on a monthly basis, get an excel printout, have the human resources send an e-mail automatically at the end of the month and have them uploaded to another personnel management application we use as outsourcing data. In these reports, we want to see information such as the region where the personnel entered and exited, the time, whether the system forgot to log out and logged out automatically, etc. We only know that the format of the output required for the personnel management system is JEYSIN 😊.
14) Your company has a server, but it is not very fast, it is running MS-SQL on it and windows server 2016 is installed and has 4gb ram. The systemist friend mentioned something called Dat Net Kor 😊, he said whether he installed it or not, what is it, tell the software friends that they will understand. You'll see what's going on.
15) Our time is a bit limited. The works have started at the construction site and we want to start following the personnel quickly.

