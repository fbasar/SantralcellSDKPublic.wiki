# SavePath Detayları

## Dosya Yapısı

appsettings.json içindeki SavePath'te belirtilen klasörde, dahili telefon numarasına göre dosya yapısı oluşur. 

c:\ext\status klasörü içinde 100.json, 101.json, 102.json şekilde dosyaları oluşturulur. 

## Dahili durumunu belirten dosya içeriği


```
{
   "subCommand":"ChangeRegister",
   "internalId":1,
   "phoneNumber":"1300",
   "failedCounter":0,
   "registerCounter":12,
   "unregisterCounter":0,
   "internalConnectionStatusList":[
          {
            "registerStatus":"Registered",
            "userAgent":"C610 IP/42.250.00.000.000",
            "networkIp":"94.54.41.159",
            "localIp":"192.168.0.10",
            "port":"28002",
            "expireTime":1618108676105,
            "updateTime":1618108376105
           },{
            "registerStatus":"Registered",
            "userAgent":"SCWebPhone",
            "networkIp":"94.54.41.159",
            "localIp":"f2epu68ulivq.invalid;transport=ws;received=94.54.41.159",
            "port":"50970",
            "expireTime":1618108701257,
            "updateTime":1618108401257
    }],
   "internalDetails":[],
   "command":"status"
}
```