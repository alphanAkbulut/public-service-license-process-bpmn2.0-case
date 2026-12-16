# Yapay zekâdan önce iş akışı otomasyonu: 2015'ten bir vaka

*[English](workflow-automation-before-ai.md)*

İş akışı otomasyonu bugün, büyük ölçüde yapay zekâ sayesinde, her şirketin gündeminde. Ben 2015'te böyle bir sistemi yapay zekâ, n8n ya da bugünün araçlarından hiçbiri olmadan kurdum. İstanbul'daki bir ilçe belediyesi ruhsat işlerini yazılıma taşıyordu. Benim görevim, bir ruhsatın gerçekte nasıl verildiğini çözmek ve yazılımın bu süreci çalıştırabilmesini sağlamaktı. Analizi tek başıma yaptım. Ortaya 11 role ve birkaç müdürlüğe yayılan 42 adımlık bir BPMN 2.0 modeli çıktı. Modeli Spring Tool Suite içindeki bir BPMN modelleyicisinde çizdim.

Söz konusu belge *İşyeri Açma ve Çalışma Ruhsatı*. Türkiye'de hemen her dükkân, kafe ya da küçük işletme bu ruhsatı belediyesinden almak zorunda. Bu süreç *sıhhi müesseseleri*, yani dükkân, kafe ve alkol servisi olmayan restoran gibi düşük riskli işyerlerini kapsıyordu. İstanbul'da bu ruhsatları ilçe belediyeleri veriyor.

Bu sayfa, kısa bir LinkedIn paylaşımının uzun hali. Modelin nasıl çalıştığını, analizin nasıl yapıldığını, yazılım süreciyle onun arkasındaki iş süreci arasındaki farkı, sürecin aşamalarını, o günden bu yana mevzuatta nelerin değiştiğini, bu tür otomasyonun neleri yapamadığını ve modeli bu yıl yapay zekâyla yeniden kurduğumda neler olduğunu anlatıyor.

## Çalışan bir model

Bu model süreci çalıştırıyordu. Sisteme import edildi ve orada çalıştı; çalışanlar her dosyanın hangi aşamada olduğunu doğrudan diyagramın üzerinde görebiliyordu. Bu mümkündü, çünkü BPMN 2.0 2011'de yayımlandığında tam da bunun için tasarlanmıştı: insanların okuduğu diyagram, aynı zamanda yazılım tarafından çalıştırılabilmeliydi.

Her karar noktasında bir koşul vardı: imar kontrolü olumlu mu, başvuru sahibinin e-posta adresi kayıtlı mı gibi. Dosyanın bir sonraki adımda hangi yola gideceğine bu koşul karar veriyordu. Yazılımcılar yalnızca basit bir kuralla ifade edilemeyen koşullar için kod yazdı. Gerisini model yönetiyordu.

Günlük işte bunun karşılığı şuydu: sistem her dosyayı kendiliğinden bir sonraki masaya taşıyor, yasal süreleri kimse gün saymadan başlatıyor ve her adımda ilgili kişileri bilgilendiriyordu. Her adım bir kayıt bıraktığı için süreci raporlamak ve dosyaların nerede yavaşladığını görmek de çok kolaylaştı.

## Analizi nasıl yaptım

Süreci, işin yapıldığı masaların başında öğrendim. İlk taslağımda beş adım vardı ve gerçek süreçten çok uzaktı. Ne kadar uzak olduğunu görmenin tek yolu, işi yapılırken izlemekti.

Bu yüzden müdürlük müdürlük dolaştım ve işi yapan insanların yanında günler geçirdim: gişedeki memur, işyerlerinde tespit yapan personel, imar dosyalarını inceleyen şefler, imzayı atan müdürler. Her ziyaret, toplantılarda hiç konuşulmamış yeni adımlar çıkardı. Bunların çoğu, insanların üzerinde düşünmeden yaptığı rutin işler ve istisnalardı. Harita beş adımdan ona, sonra yirmiye, otuza ve sonunda kırkın üzerine çıktı.

Böyle bir süreci modellemek için uzaktan yapılan birkaç toplantı yeterli görünebilir. Burada yetmedi. İnsanlar her gün yaptıkları işi pek anlatmaz; doğru sorular da çoğu zaman önce izlemekten çıkar. Sahada olmak, dosyaların nerede takıldığını da gösterdi. Bunlar, otomasyonun ortadan kaldırması gereken darboğazlardı: hem ruhsatını bekleyen işletme sahibi hem de dosyaları masadan masaya taşıyan çalışanlar için. Orada olmamın bir sebebi de dildi. Çalışanlar kendi iş jargonlarıyla konuşur. İşin bir parçası, bu dili hem onların hem de yazılımcıların okuyabileceği bir şeye çevirmekti.

Harita oturduktan sonra yazılımın uyması gereken kuralları ve kısıtları tanımladım: her adımda kim işlem yapabilir, bir dosyayı ne ileri taşır, bir süre ne zaman başlar. Ardından süreci geliştirme ekibiyle birlikte yazılıma aktardık.

## Yazılım süreci ve iş süreci

Yazılımın gördüğü süreç, işin yalnızca bir kısmıydı. Yazılım iş akışı, insanların yürüttüğü bir iş sürecinin üzerinde duruyordu. Bu insanlar farklı müdürlük ve birimlerdendi ve her birinin kendi görevi vardı: gişedeki memur, dükkânı yerinde ziyaret eden denetçi, raporunu veren itfaiye birimi ve gerekirse kapıyı mühürleyen zabıta. Bu iş sürecinin büyük kısmı yazılımda hiç görünmez: saha ziyaretleri, verilen ve teslim alınan evraklar, yüz yüze yapılan bilgilendirmeler.

Böyle bir iş sürecini yazılım iş akışına dönüştürmek başlı başına bir yetenek. Önce sistemin hiçbir zaman görmeyeceği kısımları anlamak, sonra sistemin bunlar hakkında neyi bilmesi gerektiğine karar vermek gerekiyor. Bunu büyük ölçüde her departmanda çalışanların yanında günler geçirerek, süreci baştan sona yaşanırken izleyerek öğrendim.

Amaç iki yönlüydü: ruhsat için başvuran işletme sahibinin işini kolaylaştırmak ve birbirine bağlı onlarca bürokratik adımı izlenebilir ve otomatik hale getirerek süreci belediye için yönetilebilir kılmak. Mevzuat ne olması gerektiğini söyler. Bunun gerçekte nasıl yapılacağını sahadaki insanlar belirler. Yazılımın ise ikisine de uyması gerekir.

Tek bir adım, üç katmanı da gösteriyor. Denetimde bir eksik bulunduğunda:

| Katman | Ne söylüyor ya da ne yapıyor |
| --- | --- |
| Mevzuat | İşletmeye eksiği gidermesi için bir kez 15 gün süre verilir. Giderilmezse ruhsat iptal edilir ve işyeri kapatılır (13. madde). |
| Saha | Denetçi işyerine gider ve eksikleri not eder. 15 gün sonra birinin tekrar gitmesi gerekir. |
| Yazılım | İşletme sahibine otomatik olarak SMS ya da e-posta gider. 15 gün dolduğunda ikinci denetim ekibin iş listesine düşer. |

Sürecin tamamına bakınca, sistemin kaydettikleri ve o sırada sahada olanlar şöyle:

| Sistemde | Sahada |
| --- | --- |
| Başvuru kaydedildi | İşletme sahibi belediyeye gelir ve evraklarını kâğıt olarak teslim eder |
| Formlar verildi | Basılı örnek formlar elden verilir |
| Başvuru işlemde | Ruhsat kesinleşene kadar işletme sahibine basılı bir belge verilir |
| Bildirim gönderildi | İşletme sahibine SMS ulaşır |
| Denetim tamamlandı | Denetçi işyerini yerinde ziyaret eder |
| İşyeri kapatıldı | Zabıta kapıyı mühürler, ardından bunu sisteme işler |

Bir yapay zekâya mevzuatı verip "süreci çiz" diyememenin sebebi de bu. Mevzuat, üç katmandan yalnızca biri.

## Aşama aşama süreç

42 adım altı aşamada toplanıyor. Her aşamada sistemin üstlendiği iş, bir çalışanın elle takip etmek zorunda kalmadığı bir iş demek. Yeniden kurulan model bir genel bakış ve her aşama için ayrı bir diyagramdan oluşuyor: 9 diyagramda 142 öğe. Orijinaldeki her adım yerinde duruyor, sonradan eklenen her şey kırmızıyla işaretli. [Genel bakış diyagramına](../diagrams/v2/00-overview.svg) ve [bütün aşama diyagramlarına](../diagrams/v2/) buradan bakabilirsiniz.

1. **Kayıt ve saha tespiti.** Başvuru kaydedilir, evrak ve borç kontrolü yapılır, beyan formu alınır. *Sistem saha tespitini başvuruyla aynı anda başlatır; iki birim birbirini beklemez.*
2. **Teknik görüşler.** İtfaiye raporu, adres tespiti ve imar incelemesi. *Üçü paralel yürür; sistem hepsi tamamlanmadan dosyayı ilerletmez.*
3. **Saha denetimi.** İmar uygun bulunmadıysa başvuru iptal edilir, uygunsa işyeri denetlenir. *Eksik varsa 15 günü sistem sayar ve ikinci denetimi kendisi açar.*
4. **Komisyon ve harç.** Ruhsat komisyonu dosyayı inceler, harç tahsil edilir. *Sistem işletme sahibini ödemeye davet eder, tahsilat kaydı düşünce dosyayı ilerletir.*
5. **Yönetim onayı.** Başkan yardımcısı ve belediye başkanı onaylar ya da iptal eder. *Karar hangi yöndeyse dosya o masaya gider; iptal edilen dosya yeniden onaya sunulabilir.*
6. **Ruhsatlandırma.** Kesin ruhsat düzenlenir. *İşletme sahibi otomatik olarak bilgilendirilir.*

**İptal ve kapatma** aşaması, model yeniden kurulurken eklendi. İşletme genellikle zaten açık olduğu için her iptal, işyerinin kapatılmasıyla sonuçlanıyor: dosya zabıtaya bir iş emri olarak düşüyor, zabıta kapıyı mühürlüyor ve bunu sistemde onaylıyor.

Orijinal model bilinçli olarak tek sayfaydı. Çalışanların ve yazılımcıların bütün akışı aynı anda, tek bir duvarda görmesi gerekiyordu. Katmanlı versiyon ise o odada bulunmamış okuyucular için.

## On yılda mevzuat

Bu sürecin kalbindeki maddeler (yönetmeliğin 6, 12 ve 13. maddeleri) 2007'den bu yana değişmedi; yani ana akış bugün de geçerli olurdu. Değişiklikler daha çok çevresinde:

| Tarih | Değişiklik | Bu süreç için anlamı |
| --- | --- | --- |
| Ocak 2026 | Konaklama tesisleri itfaiye raporu sunmak zorunda; sunamazlarsa ruhsat iptal edilir ve işyeri kapatılır ([kaynak](https://www.alomaliye.com/2026/01/10/konaklama-tesislerinde-yangin-uygunlugu-itfaiye-raporu-sunulamazsa-ruhsat-iptali-ve-kapatma/amp/)) | O sektör için itfaiye raporu kuralı güncellenmeli |
| Aralık 2025 | Yeni 45/A maddesi: mevzuata uygun bir başvuruya iki ay içinde ruhsat verilmezse Bakanlık re'sen ruhsat verebilir ([kaynak](https://www.alomaliye.com/2025/12/11/isyeri-acma-ve-calisma-ruhsatlarina-iliskin-yonetmelikte-degisiklik-karar-sayisi-10681/)) | Başvuru tarihinden itibaren işleyen, yazılımda izlenmesi gereken iki aylık bir süre |
| Nisan 2021 | Ruhsat devirlerinde daha sıkı kurallar ([kaynak](https://www.alomaliye.com/2021/04/17/isyeri-acma-ve-calisma-ruhsatlari-degisiklik-3835/)) | Devirler bu sürecin dışındaydı |
| Haziran 2020 | Belge gerektiren mesleklerde mesleki yeterlilik belgesi şartı ([kaynak](https://www.alomaliye.com/2020/06/09/isyeri-acma-ve-calisma-ruhsatlari-2626/)) | Kayıt aşamasında ek bir belge kontrolü |

Yazılım açısından en ilginç olanı Aralık 2025 değişikliği: başvuru sahibinin değil, belediyenin takip etmesi gereken yasal bir süre getiriyor. Bu karşılaştırma bir süreç analizidir, hukuki görüş değildir.

## Bu tür otomasyonun yapamadıkları

Bu yaklaşımın da sınırları var. Bütün yolların önceden çizilmesi gerekir; hiçbirine uymayan bir durum yine birinin masasına düşer ve elle çözülür. Model, çizildiği günün mevzuatını yansıtır; mevzuat değiştiğinde modelin de değişmesi gerekir. İşin iyi tarafı, bu değişikliğin kodun içinde kaybolmak yerine herkesin görebildiği modelin üzerinde yapılması.

Anlaşılmamış bir süreci de düzeltemez. Bozuk ya da yarım anlaşılmış bir süreci otomasyona taşımak onu daha iyi değil, yalnızca daha hızlı çalıştırır. Emeğin büyük kısmının yazılıma değil analize gitmesinin sebebi de bu.

## Yapay zekâyla yeniden kurmak

Yapay zekâ bu modeli birkaç saatte yeniden kurdu. Ama neyin doğru olduğuna yine ben karar verdim.

Elimde orijinal modelin sadece bir görüntüsü vardı. Yapay zekâdan iki şey istedim: modeli orada bulunmamış birinin de okuyabileceği hale getirmesi ve bugünkü mevzuatla karşılaştırması. Başlamadan önce de sınırları koydum: orijinalden hiçbir şey silinmeyecek, her ekleme kırmızıyla işaretlenecek, süreçte hiçbir değişiklik benim haberim olmadan yapılmayacak.

Sonuç gerçekten işe yaradı. Aşama diyagramları, rol şeritleri, her adımın yasal dayanağı ve on yıllık mevzuat karşılaştırması birkaç saatte hazırdı. Ama dört sonucunu düzeltmem gerekti ve bu düzeltmelerin hiçbiri mevzuattan çıkmadı, sahadan çıktı:

| Yapay zekânın vardığı sonuç | Sahadan bildiğim |
| --- | --- |
| Denetim ruhsattan önce geldiği için süreç mevzuata aykırı. | İşletmeler önce açılıp sonra başvuruyordu. Bu, ruhsatı kesinleştiren bir iş akışıydı. |
| Buradaki bir aylık süre ciddi bir risk. | O adımlar pratikte birkaç günde bitiyordu. |
| Haritayı sadeleştirmek için bazı yollar birleştirilebilir. | Her yol kalıyor. Hiçbir şey silinmedi, her ekleme kırmızıyla işaretlendi. |
| Bildirim gönderildiğinde adım biter. | Bildirim zabıtaya bir iş emri olarak düşer. Zabıta işyerini mühürler ve bunu sistemde onaylar. |

Yapay zekâyla çalışırken işin hızlı kısmını ona, doğru kısmını kendime bırakıyorum.

## Neden hâlâ önemli

2015'te kurduğum bu yapı eskimedi. Bu tür bir otomasyonun teknolojisi on yıldan uzun süredir var; değişen, ona gösterilen ilgi. Bugün mevzuata bağlı süreçlerde yapay zekâ ajanları bile genellikle böyle bir modelin içinde çalışıyor, çünkü her adımın hâlâ açık kurallara uyması ve denetlenebilir bir iz bırakması gerekiyor. İş akışı motorları sabit iskeleti sağlıyor, ajanın daha esnek davranışı da bu iskeletin içinde yer alıyor ([Scott Logic](https://blog.scottlogic.com/2026/07/08/auditable-agentic-orchestration.html), [Backbase](https://www.backbase.com/blog/agentic-ai-vs-bpm-in-banking)).

Böyle bir sistemin geride bıraktığı kayıtlar, bugün process mining'in de çalışma malzemesi: olay kayıtlarını okuyarak darboğazları ve verimsizlikleri bulmak ([Google Cloud](https://cloud.google.com/discover/what-is-process-mining?hl=en)).

Bunların hiçbirinin işe yarayıp yaramayacağını belirleyen şey ise hâlâ arkasındaki süreci ne kadar iyi anladığınız.

## Dosyalar

Dokuz diyagram, standart BPMN 2.0 dosyası. [Camunda Modeler](https://camunda.com/download/modeler/)'da ya da tarayıcıda [bpmn.io](https://demo.bpmn.io/) üzerinden açıp her yolu kendiniz takip edebilirsiniz. Dosyalar [model/v2](../model/v2/) klasöründe. [2015 tarihli orijinal model](../diagrams/license-process-bpmn.jpg) olduğu gibi saklanıyor.

Kamu sektöründe ya da başka bir alanda mevzuata bağlı süreçler üzerinde çalışıyorsanız ve fikir alışverişi yapmak isterseniz bana hello@alphanakbulut.com adresinden ulaşabilirsiniz.

*Eski bir zanaat. Yeni araçlar. Merak aynı.*

## Kaynaklar

- [BPMN 2.0 spesifikasyonu, Object Management Group](https://www.omg.org/spec/BPMN/2.0)
- [Süreç motorlarında BPMN 2.0 desteğinin gelişimi, Bamberg Üniversitesi](https://www.uni-bamberg.de/fileadmin/pi/Geiger2016OnTheEvolution.pdf)
- [The rise of agentic orchestration, Scott Logic](https://blog.scottlogic.com/2026/07/08/auditable-agentic-orchestration.html)
- [Agentic AI vs BPM in banking, Backbase](https://www.backbase.com/blog/agentic-ai-vs-bpm-in-banking)
- [What is process mining?, Google Cloud](https://cloud.google.com/discover/what-is-process-mining?hl=en)
- [n8n basın sayfası](https://n8n.io/press/) (2019'da kuruldu)
