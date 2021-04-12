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
   "internalDetails":[
            { 
             start:true,
             internalCall:true,
             callStatusType:"RING",
             callStatusChangeTime:1618108401257,
             callPhoneNumber:101,
             callExternalPhoneNumber:'05554443322',
             answerTime:1618108401257
             }
   ],
   "command":"status"
}
```

* subCommand -> Son dahili bilgisinin niçin güncellendiğini belirtir.
```
    ChangeRegister -> Register bilgisi gelmiştir
    CallStart -> Arama başlatılmıştır
    CallEnd -> Arama sonlandırılmıştır
    CallChangeStatus -> Arama bilgisinde değişiklik meydana gelmiştir (Örn: Cevaplandı, Çalmaya başlandı vb.)
```

* internalId -> Agent (Dahili bilgisine özel id'dir)
* phoneNumber -> Dahilinin telefon numarasıdır.
* failedCounter -> Yanlış kullanıcı girişi yapmaya çalıştığında artar (Gün sonunda sıfırlanır)
* registerCounter -> Dahilinin sisteme kayıt olma sayısını belirtir. (Gün sonunda sıfırlanır)
* unregisterCounter -> Dahilinin sistemden kopma sayısını belirtir. (Gün sonunda sıfırlanır)
* internalConnectionStatusList -> Telefon numarasına bağlı dahili sayısını ve dahilinin özelliklerini belirtir. Array tipindedir.
* internalDetails -> Telefon üzerinden yapılan ve gelen arama bilgilerinin bulunduğu bölgedir. Array tipindedir.
* command -> Son gönderilen komut tipi bilgisidir.


## internalDetails
Telefon üzerinden yapılan ve gelen arama bilgilerinin bulunduğu bölgedir. Array tipindedir.
Array içinde gelen object örneği.
```
{ 
  start: true,
  internalCall:true,
  callStatusType:"RINGING",
  callStatusChangeTime:1618108401257,
  callPhoneNumber:101,
  callExternalPhoneNumber:'05554443322',
  answerTime:1618108401257
}
```

* start -> true ise dahili arama yapıyor demektir, false ise dışarıdan gelen arama bilgisidir.
* internalCall -> Dahili araması olup olmadığı bilgisidir.
* callStatusType -> Aramanın durumunu gösterir. Bu tipler **INVITE, RINGING, ANSWERED, CLOSED** <br>
                    **INVITE** : Çağrı başlatıldı<br>
                    **RINGING** : Çalmaya başladı<br>
                    **ANSWERED** : Çağrı cevaplandı<br>
                    **CLOSED** : Çağrı bitirildi.<br>
* callStatusChangeTime -> Çağrı arama durumları arasındaki değişimlerde değiştirildiği zaman bilgisi
* callPhoneNumber -> Dahili aramalarında dahili numarasını verir. Dahili araması değilse 0 yazılır.
* callExternalPhoneNumber -> Gelen ve giden aramanın numarasını belirtir. Sadece dışarıyı aramalarda doldurulur.
* answerTime -> Çağrının cevaplandığı zaman bilgisini verir. Sadece cevaplandığında doldurulur.  