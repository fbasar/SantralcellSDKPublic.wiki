# Santralcell SDK Uygulaması 

Santralcell SDK uygulaması Santralcell'e bağlı agent'ların telefon durumlarını başka bir uygulama üzerinden kullanılabilmesini sağlamak için geliştirilmiş bir uygulamadır.

## Ayarları

Santralcell SDK uygulamasının ayaları uygulamanın bulunduğu dizin altında appsettings.json dosyasından yapılmaktadır. 

Örnek appsettings.json dosyası
```
{
  "AppSettings": {
    "Url": "http://santral.santralcell.com",
    "UserName": "xxx",
    "Password": "xxx",
    "SaveType": "file",
    "SavePath": "C:\\ext\\status"
  }
}

```
### Url Açıklama
Kullanmakta olduğunuz santralcell sunucusunun url'sini belirtmektedir. Santralcell bulut yapısını kullanıyorsanız http://santral.santralcell.com olabileceği gibi kendinize özel kurulan bir santralcell sunucusunun da urlsini yazabilirsiniz.

### UserName ve Password Açıklama
Santralcell'e kullanıcı girişi yapmak için kullandığınız bilgilerdir.

### SaveType
Santralcell üzerinden dahililerin telefonlarına ait gelen bilgilerin ne şekilde kaydedileceğini belirleyen tiptir. 
Tipler :
* file

Dosya olarak yazılan durum bilgilerinin okunması için gerekli örnek dosyaları aşağıdadır. 

c# için örnek kodlara https://gist.github.com/fbasar/485a16a046147d10abb4b4f256ca8453 adresinden ulaşabilirsiniz.<br>
java için örnek kodlar https://github.com/fbasar/FileWatcher adresinden ulaşabilirsiniz.<br>

### SavePath
SaveType eğer file yazılırsa SavePath özelliği aktive olmaktadır. SavePath özelliği dahililere ait telefonların durumlarının hangi klasöre yazılacağını belirlemektedir. Daha detaylı bilgi için <a href="https://github.com/fbasar/SantralcellSDKPublic/wiki/SavePath-Detaylar%C4%B1">tıklayınız</a>.