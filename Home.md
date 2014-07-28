## Çeviri Yönergeleri

Gözden geçirme işleminin daha kolay olabilmesi adına, çevirmeye başlamadan önce sayfanın İngilizce hali `commit` edilmeli, bu işlemden sonra çeviriye başlanmalıdır. [Örnek](https://github.com/PlayFrameworkTR/translation-project/commit/e6c4624b8ec422775df033f2c92eb294d9e6b7b4)

**Commit mesajları Play çekirdek geliştiricilerin de okuyabilmesi için İngilizce olmalıdır.**

### Özel İsimler

Özel isimler çevrilmeden olduğu gibi bırakılmalıdır. Özel isimlere örnek olarak sınıf ve fonksiyon gibi kod yapılarının isimleri ile kütüphane ve tasarım deseni(design pattern) adları verilebilir.

`Actions, Controllers ve Results` cümlesi çevirilirken Action, Controller ve Result Play içinde özel yapılar olduklarından çevrilmeden bırakılmalıdırlar. Buna göre çeviri şu şekilde olmalıdır: `Action'lar, Controller'lar ve Result'lar`. 

### Terimlerin Çevirileri

**Wiki’deki mevcut terim çevirileri hakkında itirazlar için issue açılması gerekiyor. Çünkü bu çeviriler dokümantasyon içinde halihazırda kullanılmaktalar. Çeviri değişince dokümantasyonun da değişmesi gerekiyor.**

* action generator: `action üretici`.
* any content: `herhangi içerik`.
* argument: `argüman`.
* blocking: `tıkanmalı`.
* body parser: `gövde ayrıştırıcı`.
* builder: `yapıcı`.
* built-in: `yerleşik`.
* companion object: `eş nesne`.
* composition: `birleştirme`.
* configuration: `yapılandırma`.
* content negotiation: `içerik müzakeresi`.
* data stream: `veri akımı`.
* explicit: `belirtik`.
* expression block: `ifade bloğu`.
* getting started: `başlarken`.
* highly-scalable: `yüksek ölçeklenebilir`.
* implicit: `örtük`.
* implicitly: `örtük biçimde`.
* manual: `kılavuz`.
* method: `metot`.
* migration guide: `göç rehberi`.
* non-blocking: `tıkanmasız`.
* path: `yol`.
* parameter: `parametre`.
* parse: `ayrıştırmak`.
* prerequisite: `ön koşul`.
* recursive: `özyinelemeli`.
* redirect: `yönlendirme`.
* request: `istek`.
* response: `yanıt`.
* response body: `yanıt gövdesi`.
* reverse routing: `tersine yönlendirme`.
* route: `yönlendirme`.
* routing: `yönlendirme`.
* script: `betik`.
* shell: `kabuk`.
* stand-alone: `bağımsız`.
* stateful: `durumlu`.
* stateless: `durumsuz`.
* stream: `akım`.
* stream processing: `akım işleme`.
* syntax: `sözdizim`.
* type: `tür`.


### Noktalama İşaretleri

* Cümle sonundaki `.` işaretinden sonra, bir sonraki cümleye başlamadan önce bir boşluk karakteri bırakılmalı.

`... geliştirmeniz için çalışıyoruz. Play fikri ...` 

* `,` işaretinden sonra bir boşluk karakteri bırakılmalı.

`... üretkenliğini artıran, web mimarisi kurallarına ...`

### Sık yapılan yazım hataları

Çekincede kalınan durumlarda yazım kontrolü için http://sozluk.io kullanılabilir.

* `dökümantasyon` yazımı yanlıştır. Doğrusu `ö` harfi kullanmadan `dokümantasyon` şeklindedir.