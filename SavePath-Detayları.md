# SavePath Detayları

## Dosya Yapısı

appsettings.json içindeki SavePath'te belirtilen klasörde, dahili telefon numarasına göre dosya yapısı oluşur. 

c:\ext\status klasörü içinde 100.json, 101.json, 102.json şekilde dosyaları oluşturulur. 

## Dahili durumunu belirten örnek dosya içeriği


```
{
   "subCommand":"ChangeRegister",
   "internalId":1,
   "phoneNumber":"100",
   "failedCounter":0,
   "registerCounter":12,
   "unregisterCounter":0,
   "internalConnectionStatusList":[
          {
            "registerStatus":"Registered",
            "userAgent":"C610 IP/42.250.00.000.000",
            "networkIp":"97.57.47.157",
            "localIp":"192.168.0.10",
            "port":"28002",
            "expireTime":1618108676105,
            "updateTime":1618108376105
           },{
            "registerStatus":"Registered",
            "userAgent":"SCWebPhone",
            "networkIp":"97.57.47.157",
            "localIp":"97.57.47.157",
            "port":"50970",
            "expireTime":1618108701257,
            "updateTime":1618108401257
    }],
   "internalDetails":[],
   "command":"status"
}
```