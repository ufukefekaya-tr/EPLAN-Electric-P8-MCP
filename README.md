# EPLAN Electric P8 MCP

![Örnek şema sayfasında iki cihaz konumu](turkce/ornek.svg)

Açık bir **EPLAN Electric P8** projesinde hangi sayfaların ve cihazların bulunduğunu Türkçe sorun. İzin verdiğinizde asistanınız bir deneme sayfası oluşturabilir, cihaz yerleştirebilir ve sayfayı tekrar okuyabilir.

**[Kaynak ZIP'ini indir](https://github.com/ufukefekaya-tr/EPLAN-Electric-P8-MCP/archive/refs/heads/main.zip)** · [Kurulum](#kurulum) · [Türkçe örnek](#uygulama) · [Hata bildir](https://github.com/ufukefekaya-tr/EPLAN-Electric-P8-MCP/issues/new?template=01-turkce.yml) · [Özgün belge](README.upstream.md)

| Başlık | Ayrıntı |
|---|---|
| **Hedef** | EPLAN Electric P8 · yerel Remote Client |
| **Çıktı** | Açık P8 projesinin sayfaları, cihazları ve bağlantıları |
| **Bilgisayar** | Windows · lisanslı P8 · 64 bit Python 3.12 önerilir |
| **İlk adım** | Açık projenin adını ve sayfa listesini okuyun. |

> **Türkçe topluluk sürümü** · [Ufuk Efe Kaya](https://github.com/ufukefekaya-tr) tarafından hazırlanan kurulum ve kullanım rehberi. MCP sunucusu [Canary-ECAD/eplan-mcp](https://github.com/Canary-ECAD/eplan-mcp) projesinden gelir. Üreticiden bağımsızdır.

## Kurulum

ZIP'i açın veya aşağıdaki komutlarla indirin. ZIP kullandıysanız `README.md` ve `turkce` klasörünü birlikte gördüğünüz dizinde PowerShell açın.

```powershell
git clone https://github.com/ufukefekaya-tr/EPLAN-Electric-P8-MCP.git
cd EPLAN-Electric-P8-MCP
```

1. P8'de **Dosya → Ayarlar → İş istasyonu → Arayüzler → Uzaktan erişim** yolunu açın. [Remote Client ile yerel erişime](assets/remoting-allow-local-access.png) izin verin. Ağ üzerinden erişim açmanız gerekmez.
2. Lisanslı EPLAN oturumunu başlatın. Yalnızca test için ayırdığınız projeyi açın.
3. Depo kökünde sanal ortamı ve sunucu bağımlılıklarını hazırlayın. Farklı bir uyumlu Python sürümünüz varsa `-3.12` seçicisini değiştirin.

```powershell
py -3.12 -m venv .\python\.venv
.\python\.venv\Scripts\python.exe -m pip install -r .\python\mcp_server\requirements.txt
.\turkce\MCP-Ayar.ps1
```

Bu yol istemcinizdeki mevcut EPLAN kaydını korur. Aynı sunucuyu ikinci kez kaydetmeyin. Yerel P8 işlemleri için uzak belge servisleri gerekmez.

### Yapay zekâ asistanına bağlama

1. [MCP-Ayar.ps1](turkce/MCP-Ayar.ps1) kurulu klasörün tam yolunu kullanarak **JSON** ayarını ekrana yazar. Sunucuyu başlatmaz ve mevcut ayarlarınızı değiştirmez.
2. `mcpServers` kullanan bir istemcide `eplan-p8` kaydını mevcut sunucuların yanına ekleyin. TOML kullanan bir istemci için `.\turkce\MCP-Ayar.ps1 -Bicim toml` çalıştırın. Yalnızca istemcinize uygun biçimi kullanın.
3. İstemciyi yeniden başlatın ve `eplan-p8` araçlarını kontrol edin. MCP sunucusu yerelde `stdio` üzerinden çalışır. Kullandığınız yapay zekâ hizmetine gönderilen proje içeriğini ayrıca kontrol edin.

[Elle düzenlenebilir JSON örneği](turkce/istemci.json) `C:\MCP\EPLAN-Electric-P8-MCP` dizinini varsayar. Yolları kendi klasörünüze uyarlayın. PowerShell betikleri kısıtlıysa kurumunuzun onayladığı kurulum yolunu izleyin.

## Uygulama

### İlk kontrol · Açık projeyi tanıma

> `eplan_connect` ile yerel P8 oturumuna bağlan. `eplan_status` ile sürümü ve aktif projeyi doğrula. `eplan_live_query_pages` ile sayfaları cihaz yerleşimi ve şema olarak grupla. Tanımlayamadığın sayfaları ayrıca göster. Hiçbir öğeyi değiştirme.

### Deneme sayfası ve cihaz yerleşimi

> Yalnızca açık deneme projesinde çalış. Mevcut sayfa yapısını, uygun bir çok hatlı şema sayfasını ve kullanılabilir sembolleri incele. Boş bir sayfa numarası ile iki cihaz konumu öner. Onayımı bekle. Onaydan sonra `eplan_live_create_page` ve `eplan_live_place_device` ile uygula. `eplan_live_read_page` ile sayfa adını, cihaz etiketlerini ve koordinatları geri oku. Kütüphanede bulamadığın sembolü uydurma.

**Başarı ölçütü** — P8 içinde sayfayı yeniden açın. Cihaz etiketlerini karşılaştırın. Bir bağlantı gerekiyorsa `eplan_live_read_connections` ile iki ucunu da doğrulayın. Ekrandaki grafik çizgisi tek başına elektriksel bağlantıyı kanıtlamaz.

## Neyi doğruladık?

Yerel MCP oturumunda **282 araç** listelendi. Sayfa okuma, oluşturma ve cihaz yerleştirme araçları katalogda bulundu. Bu kontrolde P8 kurulu değildi. [Ana geliştiricinin P8 2027.0.1 denemesinde](https://github.com/Canary-ECAD/eplan-mcp/pull/34) geçici projeye sayfa ve iki cihaz eklenip sayfadan üç yerleşim geri okunmuş.

## Sorun giderme

- **Araçlar görünüyor ama oturum açılmıyor** — EPLAN'ı ve asistanı aynı Windows kullanıcısında çalıştırın. Remote Client iznini kontrol edin. Birden fazla sürüm varsa `eplan_connect` çağrısında sürümü belirtin.
- **Bağımlılık kurulumu durdu** — 64 bit Python 3.12 kullanın. Sanal ortamı Python sürümünü değiştirdikten sonra yeniden oluşturun. P8 2027 ve önceki sürümlerin .NET gereksinimleri farklıdır.
- **Eski sürümler** — [P8 2.9.4 ile ilgili hata kaydı](https://github.com/Canary-ECAD/eplan-mcp/issues/92) var. Kendi sürümünüzde önce okuma denemesi yapın.
- **Yetki** — Bazı araçlar EPLAN içinde C# çalıştırabilir. Çalıştırılacak betiği inceleyin ve değişiklikleri tek tek onaylayın.

[Sunucu belgeleri](python/mcp_server/README.md) · [Araç kataloğu](python/tools.json) · [Ana projenin Türkçe belgesi](README.tr.md)

**Güvenli kullanım** — İlk denemede çevrimdışı bir proje kopyası kullanın. Orijinali yedekleyin. Üretilen projeyi yetkili bir mühendis incelemeli. Fiziksel sisteme aktarım bu rehberin kapsamı dışındadır.

## Geri bildirim ve lisans

[Bu depoya Türkçe hata bildirimi açın](https://github.com/ufukefekaya-tr/EPLAN-Electric-P8-MCP/issues/new?template=01-turkce.yml). Yazılım sürümünü, kullandığınız istemciyi ve sorunu tekrarlayan adımları paylaşın. Müşteri projesini, özel adresleri ve erişim bilgilerini paylaşmayın.

- **Asıl proje** · [Canary-ECAD/eplan-mcp · f303a776](https://github.com/Canary-ECAD/eplan-mcp/tree/f303a776633097ea9d334abaa43a7abd069b8160) · Christian D. Lopez ve katkıcılar
- **Değişiklik kaydı · 21 Aralık 2026** · Ufuk Efe Kaya, ana README'yi Türkçe rehberle değiştirdi. Özgün metin [README.upstream.md](README.upstream.md) olarak korundu. Kurulum yardımcısı, örnek görsel, bağlantı ayarı ve Türkçe hata formu eklendi. MCP motoru değiştirilmedi.
- **Lisans** · [MIT](LICENSE). Üretici yazılımları ve markaları kendi hak sahiplerine aittir.
