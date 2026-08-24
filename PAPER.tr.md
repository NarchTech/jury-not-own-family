# Kendi Ailesi Lehine Oy Kullanamayacak Jüri

**Authors:** Prof. Dr. Mustafa Melikoğlu · Yağız Deniz Altınbaş · Tayfun Tanrıöver

## Tez

Kendi ailesinin ürettiği işi inceleyen bir model, yapısal bir çıkar çatışması içindedir — o işi makul bulmaya meyilli olabilir — bu nedenle doğrulama jürilerimiz yapıları gereği çapraz-ailelidir: üreticinin ailesi yalnızca bu çatışma nedeniyle heyetten diskalifiye edilir, hükümler kör biçimde verilir ve hüküm kanalı, kendisine yönelik injection girişimleri tetikte olmakla yakalanmak yerine yapısı gereği tespit edilebilir olacak şekilde tasarlanır. Aile parmak izini ilan edilecek yerleşik bir sonuç olarak değil, kontrol edilmesi gereken ölçülebilir bir risk olarak ele alıyoruz; çapraz-aile çeşitliliği yapısı gereği uyguladığımız kontroldür ve bu riskin ne kadar büyük olduğunu — ve herhangi bir etkinin hangi yönde işlediğini — ölçmek, burada öne sürdüğümüz bir iddia değil, planlanmış bir takip çalışmasına verdiğimiz görevdir.

## 1 · Yöntemden önce çatışma

OpenTelemetry'nin geliştirme durumundaki semantik uzlaşımları; agent oluşturma ve çağırma, workflow'lar, planlama ve tool execution için ortak span'ler ve öznitelikler tanımlar. Bunlar kararlı bir standart değildir ve her kararın yeniden kurulabileceğini garanti etmez; yalnızca instrument edilmiş agent işlemleri için ortak bir gözlem sözlüğünün tanımlanmakta olduğunu gösterirler (OpenTelemetry Authors, 2026). Doğrulama farklı bir soru ekler: sonucu yargılamaya kim yetkindir?

Bir model jürisi aile uygunluğuyla başlar. Aday bir jüri üyesi üreticinin model ailesine ait olduğunda aday dışlanır. Tarafsızlık talebi bu yapısal çatışmayı ortadan kaldırmaz. Kural; rubrik kalitesi, model kabiliyeti veya oylama usulü tartışmaya girmeden önce işler.

Üst düzey bir iç hüküm kaydı, bu aile-uygunluğu kontrolünde canlı bir örnek-plan reddini belgeliyor. Bu kayıt yalnızca dar bir iddiayı destekler: dışlama kuralı o vakada uygulandı. Daha sonraki hükümlerin doğruluğu, heyetin büyüklüğü veya bileşimi ya da aynı-aile tercihinin yaygınlığı hakkında hiçbir şey söylemez. Heyet kimlikleri ve engine wiring bu kamusal anlatının dışında kalır.

Kontrol edilen risk dardır. Aynı-aile inceleyicileri katı olabilir, çapraz-aile inceleyicileri de yanılabilir. Kontrollü araştırmalar, modellerin her zaman kendi ailelerini tercih ettiği yönünde evrensel bir iddiayı desteklemez. Yakın tarihli bir çalışmada, temeldeki hedef sabit tutulduğunda bile gösterilen öz/öteki etiketleri puanları değiştirmiş; kör koşuldaki pozitif öz-tercih ise o çalışmanın görev ortamında kontrollerden sonra büyük ölçüde ortadan kalkmıştır (Chae et al., 2026). Başka deneyler, bazı değerlendiricilerin incelenen model ve görevlerde kendi üretimlerini tanıyabildiğini ve kayırabildiğini bulmuştur (Panickssery et al., 2024). Bu sonuçlar, kökeni ve aile benzerliğini ölçülecek riskler olarak ele almayı gerekçelendirir; yeni bir alandaki etkinin yönünü ya da büyüklüğünü sabitlemez.

Eşlik eden ampirik bir makale aynı ayrımı operasyonel olarak yapar. Körlüğü eksiksiz sunmak yerine, jürisinin bir kısmındaki kalıntı niteliğinde ve asimetrik aynı-aile maruziyetini açıklar (Melikoğlu, Altınbaş, & Tanrıöver, 2026; concept DOI: https://doi.org/10.5281/zenodo.22086013). Bu sınırlılık, uygunluk kuralı için motivasyondur; kuralın doğruluğu garanti ettiğine dair kanıt değildir.

## 2 · Açık etiketlerin ötesinde körleme

Bir üretici etiketini kaldırmak açık köken bilgisini ele alır. Ancak sözdizimi, düzenleme, ihtiyatlı ifade veya başka yüzey özelliklerindeki aile bağlantılı örüntüleri bırakabilir. Bu nedenle kontrollü bir feed, körlüğü bir adın silinmesiyle eşitlemek yerine jüri üyesinin görebildiği bütün malzemeyi dikkate almak zorundadır.

Mevcut vaka kaydı bir aile parmak izi sonucu ortaya koymaz. Özel bir yeniden-türetim denetimi; körlenmiş bir aile-atıf derlemi, tanımlanmış bir normalizasyon müdahalesi veya normalleştirilmiş sonuç ile normalleştirilmemiş sonucu eşleyen bir karşılaştırma bulmamıştır. Bu nedenle bu makale normalizasyon için hiçbir örneklem sayısı, atıf oranı, karşılaştırmalı değer veya etki yönü bildirmez. Etiketli bir kümedeki görünür farklılıklar kör test değildir.

Literatür, sorunun açık tutulmasını destekler. Etiket manipülasyonları içerik sabit tutulduğunda bile değerlendirmeyi değiştirebilirken, öz-tanıma deneyleri açık etiketlerin olası tek kimlik kanalı olmadığını gösterir (Chae et al., 2026; Panickssery et al., 2024). Bulguların hiçbiri, belirli bir normalizasyon usulünün aile bilgisini ortadan kaldırdığı iddiasına izin vermez.

Normalizasyonun ayrıca katı bir operasyonel sınırı vardır. Köken ve yüzey-kimliği işaretlerini maskeleyebilir. İncelenmekte olan asli argümanı yeniden yazmamalıdır. Tartışmalı bir çıkarım, kanıt unsuru, eksiklik veya akıl yürütme adımı değişirse jüri farklı bir sunumu değerlendiriyor demektir.

Bu sınır, geride bir gerilim bırakır. Yüzey kimliği; ses, yapı ve hatta akıl yürütmenin sunumuyla iç içe geçebilir; bu özelliklerden bazıları, atanmış bir lens için bizzat ilgili olabilir. Savunulabilir bir vaka kaydı incelenen özelliği adlandırmalı, hangi işaret sınıflarının maskelendiğini belirtmeli, nelerin tanınabilir kaldığını kabul etmeli ve maskelemenin değerlendirme nesnesini değiştirip değiştirmediğini test etmelidir. Normalizasyon usulü mühürlü kalabilir, ancak kapsamı ve sınırlılıkları kamusal yöntem anlatısında yer almalıdır.

## 3 · Diskalifiye ve çeşitli lens'ler etrafında kurulan bir heyet

Heyet iki aşamada kurulur. Önce üretici ailesi belirlenir ve dışlanır. Ardından uygun jüri üyeleri, model aileleri ve değerlendirme lens'leri arasında seçilir. Jüri üyeleri aynı kontrollü vaka malzemesini alır ve makaleyi hangi sistemin ürettiği söylenmeden hükümlerini ayrı ayrı verir. Atanmış lens'ler, dikkati çalışmanın farklı boyutlarına yöneltir. Kimlikler, tescilli lens atamaları, rubrik ifadeleri, prompt'lar, yapılandırma ve orkestrasyon açıklanmaz.

Bu, ölçülmüş bir panel bileşimine ilişkin rapor değil, mimari bir yönergedir. Yayın-kalitesindeki ledger bir uygunluk reddini destekler, ancak kamusal bir aile-sayısı özeti veya vakaya özgü kör-feed kaydı sunmaz. Dolayısıyla bu makale bir heyet büyüklüğü, aile sayısı veya canlı-çalıştırma doğruluk iddiası açıklamaz.

Burada çeşitlilik, yapısı gereği uygulanan bir kontroldür. Üretici-ailesinin diskalifiye edilmesi beyan edilen çatışmayı ele alır; lens çeşitliliği, heyetin fark etmekle görevlendirildiği kusur türlerini genişletir. İki kural da jüri üyelerinin istatistiksel olarak bağımsız olmasını garanti etmez. 350'den fazla dil modelini kapsayan geniş bir çalışma, farklı mimariler ve sağlayıcılar arasındaki korelasyonlar dahil olmak üzere, kayda değer ölçüde korelasyonlu hatalar bulmuştur (Kim et al., 2025). Panele özgü bir çalışma da nominal dokuz üyeli bir panelin, değerlendirilen sınıflandırma ve tercih ortamlarında yalnızca yaklaşık 2.0–2.5 etkin oy taşıyabildiğini; aile başına bir jüri üyesi seçmenin orada bağımsızlığı geri getirmediğini bulmuştur (Kohli, 2026). Bu büyüklükler belge incelemesine aktarılamaz, ancak uyarı aktarılır: aile etiketi bir kovaryans tahmini değildir ve nominal oy sayısı etkin oy sayısı değildir.

Dolayısıyla heyet büyüklüğü ve lens kapsamı, ölçülmesi gereken tasarım değişkenleridir. Yayımlanmış panel çalışmaları, değerlendirilen ortamlar boyunca üç-modelli ve üç-aileli bir panel için faydalar bulmuş, ancak genel olarak yeterli bir panel büyüklüğünü açıkça ortaya koymamıştır (Verga et al., 2024). Bir takip çalışması, daha fazla koltuk ya da daha fazla atamanın yargıyı geliştirdiğini varsaymak yerine panel bileşimlerini karşılaştırmalıdır. Bağımlılığın denetlenebilir bir gözlem birimi olması için bireysel kararlar toplulaştırmadan önce kaydedilmelidir.

Rol ve kabiliyet ataması, önceki çok-agent'lı çalışmalarda yerleşik orkestrasyon tasarımı seçimleridir (Wu et al., 2023). Bu emsal, lens atamasının açık mimari olarak ele alınmasını destekler; bu jürinin mühürlü wiring'ini doğrulamaz veya optimal bir tahsis tanımlamaz.

## 4 · Feed hijyeni körlemenin parçasıdır

Jüri üyeleri yalnızca kendilerine ulaşanı değerlendirebilir. Süreç malzemesi görevi sessizce değiştirebilir. Örneğin bir değişiklik günlüğü, üreticinin kaygılarını açığa çıkarabilir ve önceki inceleyicilerin hangi noktalara bastırdığını gösterebilir. Bu bilgi, bir jüri üyesini yalnızca sunulan çalışmadan hareketle oluşturmayacağı bir kusur teorisine yöneltebilir.

Bu makale geçmişteki bir değişiklik-günlüğü vakası hakkında hiçbir ampirik iddiada bulunmaz. Öne sürülen yanlış-pozitif vaka, nedensel iz, sonuçlandırma ve toplu etki için yayın-kalitesinde bir kayıt mevcut değildi; bu nedenle söz konusu vaka kanıta dönüştürülmek yerine dışlanmıştır.

Genel feed kuralı gizlemeden daha dardır. Atanmış yargı için gereken kanıtı dahil edin. İstenmeyen köken işaretleri veya vakaya ilişkin önceden kurulmuş bir teori sağlayan süreç kalıntılarını dışlayın. Sorunlu pasajlar dahil asli kanıt sunumda kalır. Uygun her jüri üyesi, beyan edilmiş aynı dışlamalar altında değerlendirilen aynı sürümü almalıdır. Yukarıdaki etiket-manipülasyonu kanıtı, jüri üyesinin görebildiği atfın değerlendirmeyi değiştirebileceği yönündeki daha dar önermeyi destekler; değişiklik günlüklerini veya her tür köken kalıntısını doğrudan test etmez (Chae et al., 2026).

Vaka kaydı, değerlendirilen sürümü ve dışlanan malzeme kategorilerini tanımlamalıdır. Kamusal bir anlatı; normalizasyon mekaniklerini, iç tooling'i ve günlükleri saklı tutarken hangi malzeme sınıflarının mevcut ya da yok olduğunu yine de bildirebilir. Feed hijyeni jürinin yanıtlaması istenen soruyu korur; yanıtın doğru olduğuna ilişkin kanıt değildir.

## 5 · Hüküm kanalını korumak

Körleştirilmiş girdiler bütünlük sorununu bütünüyle çözmez. İncelenen materyal güvenilmeyen girdidir ve hüküm kanalını etkilemeye çalışabilir. NIST'in adversarial-machine-learning taksonomisi, istem enjeksiyonunu daha yüksek güven düzeyindeki talimatlarla güvenilmeyen girdi arasındaki sınırın istismar edilmesi olarak çerçevelerken dolaylı istem enjeksiyonu araştırması, erişilen materyale gömülü talimatların bütünleşik bir uygulamayı nasıl tehlikeye atabildiğini göstermektedir (Vassilev et al., 2025; Greshake et al., 2023).

Mimari, güvenlik kontrolüne kamuya açık tek bir ad verir: **hüküm-kanalı bütünlük tokenları**. Bunun amacı, sahte veya yerinden edilmiş bir hükmü, bir incelemecinin şüpheli metni fark etmesine dayanmak yerine protokol yoluyla saptanabilir kılmaktır. Burada herhangi bir token biçimi, yaşam döngüsü, yerleşimi, challenge değeri veya motor mekanizması açıklanmamaktadır. Jüri üyeleri değerlendirme merceklerini uygulamaktan sorumlu olmaya devam eder; kanal kontrolü, akıl yürütmelerinin sağlam olup olmadığına karar vermez.

“Yapı gereği saptanabilir” ifadesi bir tasarım özelliğini adlandırır. Bu kısa yöntem makalesi, söz konusu özelliğe ilişkin herhangi bir güvenlik benchmark'ı, tehdit-kapsama oranı veya ampirik doğrulama bildirmemektedir. NIST ve istem enjeksiyonu literatürü, bu mekanizmanın etkinliğini değil, tehdit çerçevesini ortaya koyar. Herhangi bir performans beyanında bulunulmadan önce bir takip çalışmasının saldırgan modelini, saldırı yüzeyini, başarısızlık ölçütlerini ve karşıolgusal testi açıklaması gerekir.

## 6 · Vaka-sonucu iddiası olmadan asimptot freni

Revizyon döngülerinin bir durdurma kuralına ihtiyacı vardır. Bir jüri, karar bakımından ilgili boyut gelişmeyi bıraktıktan sonra da öneriler üretmeyi sürdürebilir; ilave döngüler ise yalnızca üslubu değiştirirken veya aynı itirazı yeniden keşfederken zaman tüketebilir. **Asimptot freni** bir yönetişim kuralıdır: ileriye dönük ölçümler bir başka döngüyü artık gerekçelendirmediğinde, insan sorumlu bir boyuttaki çalışmayı durdurabilir. Bu, otomatik bir mimari kontrol değildir ve sorumluyu çok erken durma riskinden kurtarmaz.

Aktif öğrenme alanındaki önceki çalışmalar, durdurmayı ardışık tahminler arasındaki istikrara dayanan ileriye dönük ve sıralı bir karar olarak ele almaktadır (Bloodgood & Vijay-Shanker, 2009). Bu analoji, gözlemlenebilir durdurma kanıtını önceden tanımlamayı teşvik eder; bu mimarideki bir insan kararını doğrulamaz. Ayrı çalışmalar, persona-koşullu çok-perspektifli değerlendirmeyi ve yinelemeli geri bildirim/iyileştirmeyi incelemiştir (Jin et al., 2025; Madaan et al., 2023). Bu emsaller yalnızca ayrı mercekleri ve revizyon döngülerini teşvik eder. Burada tartışmayı, ortak hükümleri, jüri üyesi bağımsızlığını veya güvenilirlik-ağırlıklı oylamayı ima etmezler.

Bu makalede ledger ile doğrulanmış bir canlı-çalıştırma sayısı, yeniden yazım seyri, plato ölçümü, yakınsama istatistiği veya inceleme makamı tasarrufu bildirilmemektedir. Daha önceki taslak placeholder'ları böyle bir vaka anlatısı önermişti; ancak gerekli kanıt yayın düzeyinde yeniden türetilemedi. Yöntem iddiası bu sonuçlar olmadan da geçerliliğini korur: durdurma açık, ileriye dönük, insanın hesap verebilirliğinde ve bir jürinin doğru olduğu iddialarından ayrı olmalıdır.

## 7 · Mimarinin ortaya koyduğu ve takip çalışmasının sınaması gerekenler

Bu kısa yöntem makalesi, doğrulanmış bir etki tahmini veya ledger ile doğrulanmış bir vaka sonucu değil, bir doğrulama mimarisi sunmaktadır. Mimarinin uygulaması amaçlanan kuralları ortaya koyar: üretici-ailesi diskalifikasyonu, kontrollü körleştirilmiş akışlar, ayrı mercek hükümleri, bağımlılığa ilişkin açık belirsizlik, korunan bir hüküm kanalı ve insana ait bir durdurma kararı. Çapraz-aile jüri üyelerinin doğru, bağımsız, kalibre edilmiş veya belirli bir alternatiften daha iyi olduğunu ortaya koymaz.

Titiz bir takip çalışması, örnekleme çerçevesini tanımlamalı ve bireysel hükümleri muhafaza etmelidir. Jüri üyeleri arasındaki bağımlılığı tahmin etmeli, nominal ve etkin oy sayılarını karşılaştırmalı ve görevler ile mercekler genelinde kalibrasyonu sınamalıdır. Ayrıca, jüri üyesine özgü güvenilirliğin, tek biçimli havuzlama yerine güvenilirliği dikkate alan bir toplulaştırmayı gerektirecek kadar farklılaşıp farklılaşmadığını sınamalıdır. Klasik gözlemci-hatası modelleri, doğrudan gözlemlenen ground truth olmadan değerlendiriciye özgü hata oranlarını tahmin etmenin bir yolunu sağlar; yakın tarihli LLM-jüri çalışmaları ise karşılaştırmalı değerlendirme için jüri üyesine özgü güvenilirlik modelleri önermektedir (Dawid & Skene, 1979; Qian et al., 2026). Burada iki yöntem de uygulanmamıştır.

Kalibrasyon ayrı bir ölçüm sorunudur. Yakın tarihli çalışmalar, dil modeli jüri üyelerinden gelen belirsizlik tahminlerinin gözlemlenen hatayı proper scoring rules kullanarak takip edip etmediğini değerlendirmektedir (Radharapu et al., 2026). İlişkili-hata çalışmaları, panel aile sayılarının neden madde düzeyindeki bağımlılık tahminlerinin yerini tutamayacağını ayrıca göstermektedir (Kim et al., 2025; Kohli, 2026). Takip çalışması, tek bir çoğunluk hükmü yerine etki büyüklüklerini, belirsizliği, panel bileşimine duyarlılığı ve bir-aileyi-dışarıda-bırak analizlerini bildirmelidir.

Aynı çalışma, yönlerini varsaymadan aile-parmak-izi ve normalizasyon etkilerini ölçmeli; sınırlı görevler altında panel büyüklüğünü ve mercek dağılımını karşılaştırmalı; ayrıca hüküm-kanalı özelliğini açıklanmış bir tehdit modeli altında sınamalıdır. Durdurma ölçütleri ileriye dönük biçimde yazılmalı ve duyarlılık analizine tabi tutulmalıdır. Bir sonuç daha sonra, kanıtının izin verdiği güç düzeyinde betimlenebilir.

Yakın vadeli yayın standardı daha basittir: sınanmamış tasarım özelliklerini tasarım özellikleri olarak betimlemek, yeniden türetilemeyen vaka sonuçlarını dışarıda bırakmak ve mühürlü uygulama ayrıntılarını mühürlü tutmak. Yapısal bağımsızlık bir frendir, hakikat sertifikası değil.

## AI katılımı beyanı

AI sistemleri taslak oluşturma, çeviri, kaynak triyajı ve tutarlılık kontrollerine yardımcı oldu. İnsan yazarlar tez, kanıt sınırları, atıf kararları ve nihai yayın onayı konusundaki sorumluluğu korudu.

## Kaynakça

- Bloodgood, M., & Vijay-Shanker, K. (2009). A Method for Stopping Active Learning Based on Stabilizing Predictions and the Need for User-Adjustable Stopping. *Proceedings of CoNLL-2009*, 39–47. https://doi.org/10.13016/M25P4M
- Chae, S., Kim, M., Jung, D., Choi, S., & Jung, S. (2026). Self- and Other-Labels Induce Bidirectional Bias in LLM Judges. *arXiv preprint*. https://doi.org/10.48550/arXiv.2608.18091
- Dawid, A.P., & Skene, A.M. (1979). Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm. *Applied Statistics*, 28(1), 20–28. https://doi.org/10.2307/2346806
- Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection. *Proceedings of AISec 2023*. https://doi.org/10.1145/3605764.3623985
- Jin, B., Bao, J., Hou, Y., Sun, Y., Zhang, Y., Wang, H., Liang, B., & Xu, R. (2025). A Multi-persona Framework for Argument Quality Assessment. *Proceedings of ACL 2025*. https://doi.org/10.18653/v1/2025.acl-long.593
- Kim, E.M., Garg, A., Peng, K., & Garg, N. (2025). Correlated Errors in Large Language Models. *Proceedings of the 42nd International Conference on Machine Learning*, 30038–30066. arXiv:2506.07962. https://arxiv.org/abs/2506.07962
- Kohli, G. (2026). Nine Judges, Two Effective Votes: Correlated Errors Undermine LLM Evaluation Panels. *arXiv preprint*. https://doi.org/10.48550/arXiv.2605.29800
- Madaan, A., Tandon, N., Gupta, P., et al. (2023). Self-Refine: Iterative Refinement with Self-Feedback. *Advances in Neural Information Processing Systems 36*. https://doi.org/10.52202/075280-2019
- Melikoğlu, M., Altınbaş, Y.D., & Tanrıöver, T. (2026). Portability of a Disk-Anchored Agent Identity Across Foundation Models: A Blind, Internally Pre-Sealed A/B Comparison [Preprint]. *Zenodo*. https://doi.org/10.5281/zenodo.22086013
- OpenTelemetry Authors. (2026). Semantic Conventions for GenAI agent and framework spans (Development status; revision 56d6b11a02129319bf371083fa134b7ce989c976). <https://github.com/open-telemetry/semantic-conventions-genai/tree/56d6b11a02129319bf371083fa134b7ce989c976/docs/gen-ai>
- Panickssery, A., Bowman, S.R., & Feng, S. (2024). LLM Evaluators Recognize and Favor Their Own Generations. *Advances in Neural Information Processing Systems 37*, 68772–68802. https://doi.org/10.52202/079017-2197
- Qian, M., Sun, G., Gales, M.J.F., & Knill, K.M. (2026). Who can we trust? LLM-as-a-jury for Comparative Assessment. *arXiv preprint*. https://doi.org/10.48550/arXiv.2602.16610
- Radharapu, B., Saxena, E., Li, K., Whitehouse, C., Williams, A., & Cancedda, N. (2026). Calibrating LLM Judges: Linear Probes for Fast and Reliable Uncertainty Estimation. *Proceedings of ACL 2026, Industry Track*, 193–216. https://doi.org/10.18653/v1/2026.acl-industry.14
- Vassilev, A., Oprea, A., Fordyce, A., Anderson, H., Davies, X., & Hamin, M. (2025). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (NIST AI 100-2e2025). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.100-2e2025
- Verga, P., Hofstatter, S., Althammer, S., Su, Y., Piktus, A., Arkhangorodsky, A., Xu, M., White, N., & Lewis, P. (2024). Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models. *arXiv preprint*. https://doi.org/10.48550/arXiv.2404.18796
- Wu, Q., Bansal, G., Zhang, J., et al. (2023). AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation. *arXiv preprint*. https://doi.org/10.48550/arXiv.2308.08155
