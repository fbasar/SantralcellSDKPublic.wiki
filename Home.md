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