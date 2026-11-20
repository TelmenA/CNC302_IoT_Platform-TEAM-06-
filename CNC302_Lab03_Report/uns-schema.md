# Team06 — Unified Namespace (UNS) схем

**Огноо:** 2026-11-20. **Төлөв:** Багийн хяналтын хувилбар; хүссэн бодлого ба ажиглагдсан тохиргоог ялгасан.

## 1. Зорилго ба шатлал

Raspberry Pi-ийн Mosquitto-д виртуал төхөөрөмжүүдийн өгөгдлийг цуглуулж, Ethernet сүлжээгээр үүлний EMQX рүү дамжуулна.

`cnc302/<site>/<area>/<line>/<device>/<channel>`

- site: shutis — байгууллага/талбай.
- area: mhts — сургууль/хэсэг.
- line: lab, line01–line03 — лаборатори эсвэл үйлдвэрлэлийн шугам.
- device: team06nte, dev0001 — тухайн шатлал дахь давтагдашгүй төхөөрөмжийн ID.
- channel: telemetry, health, status, anomaly, cmd, config, event. Нийлмэл bridge/state болон ota/<төрөл>-ийг тусгайлан зөвшөөрнө.

Нэрийн site/area/line/device хэсэгт жижиг үсэг, тоо, цэг, доогуур зураас, зураас хэрэглэнэ; 1–32 тэмдэгт, эхнийх үсэг эсвэл тоо. Зай, том үсэг хэрэглэхгүй. Энэ нь курсын UNS гэрээ; MQTT стандарт бүх topic-д ийм шатлал шаарддаггүй.

## 2. Хүснэгт 3.7 — Сувгийн бодлого

| Суваг | Чиглэл | QoS | Retained | Bridge | Жишээ topic |
|---|---|---|---|---|---|
| telemetry | Ирмэг → Үүл | 1 | Үгүй | out | cnc302/shutis/mhts/line01/dev0001/telemetry |
| health | Ирмэг → Үүл | 1 | Тийм (санал) | out | cnc302/shutis/mhts/line01/dev0001/health |
| status | Ирмэг → Үүл | 1 | Тийм | out | cnc302/shutis/mhts/line01/dev0001/status |
| anomaly | Ирмэг → Үүл | 1 | Үгүй | out | cnc302/shutis/mhts/line01/dev0001/anomaly |
| bridge/state | Ирмэг → Үүл | 1 | Тийм | out | cnc302/shutis/mhts/lab/team06nte/bridge/state |
| cmd | Үүл → Ирмэг | 1 | Үгүй | in | cnc302/shutis/mhts/line01/dev0001/cmd |
| config | Үүл → Ирмэг | 1 | Тийм | in | cnc302/shutis/mhts/line01/dev0001/config |
| event | Ирмэг → Үүл | 1 | Үгүй | out | cnc302/shutis/mhts/line01/dev0001/event |
| ota/* | Хоёр тал | 1 | Төрлөөс хамаарна | in/out | cnc302/shutis/mhts/lab/team06nte/ota/request |


Энэ хүснэгт нь багийн зорьж буй бодлого. Agent QoS1 гэж хэвлэсэн ч observer QoS0 харуулсан; subscriber-ийн QoS-ийг шалгалгүй нийтлэгчийн QoS-ийг түүнээс дүгнэхгүй. Health-ийн retained=yes нь санал бөгөөд зурагт хэрэгжсэн нь нотлогдоогүй. Bridge in/out дүрмүүдийг бодит конфигураци болон end-to-end туршилтаар шалгана.

## 3. Жишээ topic

```text
cnc302/shutis/mhts/line01/dev0001/telemetry
cnc302/shutis/mhts/line01/dev0002/telemetry
cnc302/shutis/mhts/line02/dev0003/telemetry
cnc302/shutis/mhts/line03/dev0004/telemetry
cnc302/shutis/mhts/line01/dev0001/health
cnc302/shutis/mhts/line01/dev0001/status
cnc302/shutis/mhts/line01/dev0001/anomaly
cnc302/shutis/mhts/line01/dev0001/cmd
cnc302/shutis/mhts/line01/dev0001/config
cnc302/shutis/mhts/line01/dev0001/event
cnc302/shutis/mhts/lab/team06nte/bridge/state
cnc302/shutis/mhts/lab/team06nte/ota/request
cnc302/shutis/mhts/lab/team06nte/ota/status
```

Эдгээр нь схемд зориулсан жишээ. Бүх topic-оор амжилттай мессеж дамжуулсан гэсэн баталгаа биш; OTA suffix-ийг тухайн агентын кодтой тааруулна.

## 4. Retained ба тушаал-хариу

Status-ийн хамгийн сүүлийн төлөвийг retained хадгалж, гэнэтийн салалтад LWT offline нийтэлнэ. Config нь сүүлийн тохиргоо, health нь сүүлийн эрүүл мэндийн мэдээлэл хадгалах саналтай. Telemetry, anomaly, event болон cmd retained биш: шинэ subscriber хуучин тушаалыг дахин гүйцэтгэхээс сэргийлнэ.

Cmd нь үүлээс ирмэг рүү in, хариу event нь ирмэгээс үүл рүү out. Request_id-г хоёуланд нь дамжуулж хариуг хүсэлттэй холбоно. QoS1-ийн давтан хүргэлтэд нэг ID-тай тушаалыг давхар гүйцэтгэхгүй байхаар агент зохионо. MQTT5 Response Topic/Correlation Data-г ашиглаж болох бөгөөд application request_id-тай уялдуулна.

## 5. Өргөтгөл ба bench

Шинэ талбай/хэсэг нэмэхэд `cnc302/shutis/newarea/line01/dev0100/telemetry` гэх мэт нэрлэнэ. Одоогийн topic өөрчлөгдөхгүй боловч bridge filter, ACL, registry-г шинэчлэх хэрэг гарна.

Bench нь хэмжилтийн суваг тул үйлдвэрлэлийн UNS whitelist-д нэмэхгүй. Туршилтын `…/bench` урсгалыг strict шалгалтаас өмнө зогсооно. Тусдаа namespace сонговол benchmark-ийн bridge filter-ийг тааруулна. `spBv1.0/#` нь тусдаа Sparkplug namespace; cnc302-д зориулсан гүүрийн дүрэм түүнийг автоматаар хамруулахгүй.

## 6. Баталгаажуулалт

Эхний ажиглалт 216/216 topic нийцсэн. Зориудын тестэд 3/219 зөрчил илэрсэн. Agent strict 20 секундийн цонхонд 211/211 нийцэж exit=0 гарсан. Энэ нь тухайн цонхны үр дүн; ирээгүй topic-ийг баталгаажуулахгүй. Дэлгэрэнгүй команд, зураг, хязгаарлалтыг report.md-ээс үзнэ.
