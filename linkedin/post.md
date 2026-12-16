# LinkedIn post: workflow automation before AI

Format: text and two images: [post-image.png](post-image.png) first (the 2015 model), [post-image-2.png](post-image-2.png) second (the 2026 rebuild). No carousel, no link in the post.

The image shows the original 2015 BPMN 2.0 model with three of its automated steps up close: a condition that sends an automatic e-mail, the 15-day timer the system counts, and an approve-or-cancel decision that routes the file. Two internal labels are masked in this copy; the original image in [diagrams/](../diagrams/license-process-bpmn.jpg) is unchanged.

## English (as posted)

Workflow automation is suddenly on every company's agenda, mostly because of AI. I built one back in 2015, without AI, n8n or any of today's tools.

It was a municipal business license process with 42 steps across 11 roles and several directorates. I modelled it in BPMN 2.0 as a software workflow. The standard was designed so that the same diagram people read can also be run by software, and that is what happened: the model itself was imported into the system and ran there. Staff could see on the diagram where each file stood. Every decision point carried a condition, such as whether the zoning check had passed, that decided which way a file went next; developers wrote code only where a condition needed it. The system moved each file to the next desk on its own, started legal deadlines without anyone counting days, and notified the right people at each step.

That software workflow sat on top of a business process run by people: the clerk at the counter, the inspector who visits the shop, the municipal police who seal the door if it comes to that. Much of that business never appears in the software: site visits, papers handed over and collected, notices given in person. A few remote meetings can seem enough to model a process like this, but here they weren't. I had to witness it, spending days alongside the staff in each department, to see how the work really flowed and where files got stuck. Turning a business process like this into a software workflow is a skill of its own: you have to understand the parts the system will never see, then decide what it needs to know about them.

The goal was twofold: make the license easier for the business owner applying for it, and make the whole process manageable for the municipality by tracking and automating dozens of interdependent bureaucratic steps. Once the process ran in the system, every step left a record, which made it far easier to report on and to see where files were slowing down.

This year I rebuilt that 2015 model with AI from the only image I had left. In a few hours it split the single sheet into an overview and six stage diagrams, added role lanes and checked each step against today's regulation. What it couldn't do was the part that mattered most in 2015: watch the work in the field, separate the software process from the business process, and decide which of its own conclusions were true. It misread the process in a way only someone who had been there could catch.

The technology for this kind of automation has been around for more than a decade. Today, even AI agents in regulated processes tend to work inside a model like this one, because every step still has to follow explicit rules and leave an audit trail. What decides whether any of it works is still how well you understand the process behind it.

The first image is that 2015 model, with three of its automated steps up close. The second is the 2026 rebuild, with what AI made easy and what is still a human job.

Old craft. New tools. Same curiosity.

#ProductManagement #ProcessAutomation #BPMN

## Türkçe

İş akışı otomasyonu, çoğunlukla yapay zekâ sayesinde, birden her şirketin gündemine girdi. Ben 2015'te, yapay zekâ, n8n ya da bugünün araçlarından hiçbiri olmadan bir tane kurdum.

Bu, 11 role ve birkaç müdürlüğe yayılan 42 adımlık bir belediye işyeri ruhsatı süreciydi. Onu BPMN 2.0 ile bir yazılım iş akışı olarak modelledim. Bu standart, insanların okuduğu diyagramın aynı zamanda yazılım tarafından çalıştırılabilmesi için tasarlanmıştı ve olan da buydu: modelin kendisi sisteme import edildi ve orada çalıştı. Çalışanlar her dosyanın nerede durduğunu diyagramın üzerinde görebiliyordu. Her karar noktası, örneğin imar kontrolünün geçip geçmediği gibi, dosyanın bir sonraki adımda hangi yöne gideceğini belirleyen bir koşul taşıyordu. Yazılımcılar sadece bir koşulun gerektirdiği yerde kod yazıyordu. Sistem her dosyayı kendiliğinden bir sonraki masaya taşıyor, yasal süreleri kimse gün saymadan başlatıyor ve her adımda doğru kişileri bilgilendiriyordu.

O yazılım akışı, insanların yürüttüğü bir iş sürecinin üstünde duruyordu: gişedeki memur, dükkânı ziyaret eden denetçi, gerekirse kapıyı mühürleyen zabıta. O iş sürecinin büyük kısmı yazılımda hiç görünmez: saha ziyaretleri, verilen ve alınan evraklar, yüz yüze yapılan bilgilendirmeler. Böyle bir süreci modellemek için uzaktan yapılan birkaç toplantı yeterli görünebilir, ama burada yetmedi. Sürece tanık olmam gerekti. Her departmanda çalışanların yanında günler geçirerek işin gerçekte nasıl aktığını ve dosyaların nerede takıldığını gördüm. Böyle bir iş sürecini yazılım iş akışına çevirmek başlı başına bir yetenek: sistemin hiç görmeyeceği kısımları anlamak, sonra sistemin onlar hakkında neyi bilmesi gerektiğine karar vermek gerekir.

Amaç iki yönlüydü: ruhsat için başvuran işletme sahibinin işini kolaylaştırmak ve birbirine bağlı onlarca bürokratik adımı izlenebilir ve otomatik hale getirerek sürecin tamamını belediye için yönetilebilir kılmak. Süreç sistemde çalışmaya başladığında her adım bir kayıt bırakıyordu. Bu da raporlamayı ve dosyaların nerede yavaşladığını görmeyi çok kolaylaştırdı.

Bu yıl o 2015 modelini, elimde kalan tek görüntüden yola çıkarak yapay zekâyla yeniden kurdum. Birkaç saat içinde tek sayfayı bir genel bakışa ve altı aşama diyagramına böldü, rol şeritlerini ekledi ve her adımı bugünkü mevzuatla karşılaştırdı. Yapamadığı ise 2015'te en çok önem taşıyan kısımdı: işi sahada izlemek, yazılım sürecini iş sürecinden ayırmak ve kendi sonuçlarından hangisinin doğru olduğuna karar vermek. Süreci, ancak orada bulunmuş birinin yakalayabileceği bir şekilde yanlış okudu.

Bu tür bir otomasyonun teknolojisi on yıldan fazladır var. Bugün mevzuata bağlı süreçlerde yapay zekâ ajanları bile genellikle böyle bir modelin içinde çalışıyor, çünkü her adımın hâlâ açık kurallara uyması ve denetlenebilir bir iz bırakması gerekiyor. Bunların hiçbirinin işe yarayıp yaramayacağını belirleyen şey hâlâ arkasındaki süreci ne kadar iyi anladığın.

İlk görsel o 2015 modeli, altta otomasyon adımlarından üçü yakından görünüyor. İkinci görsel 2026'daki yeni versiyon: yapay zekânın kolaylaştırdıkları ve hâlâ insana kalan işler.

Eski bir zanaat. Yeni araçlar. Merak aynı.
