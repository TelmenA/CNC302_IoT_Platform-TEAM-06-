# Лаб 05 — Тайлан

**Сэдэв:** Өгөгдлийн шугам (mosquitto → гүүр → EMQX → Node-RED → InfluxDB 3 → Grafana) ба өгсөх урсгал (uplink) тасрах: RPO, MTTR

**Баг:** Team06  
**Хэмжилтийн огноо:** 2026-12-06 (терминал ба Node-RED-ийн цагийн тэмдэг)  
**Тайлан бэлтгэсэн:** 2026-12-10  
**Төлөв:** ДУТУУ ХУВИЛБАР. Алхам 1–3, Алхам 4.1/4.3/4.4 (`uplink60`, `uplink60q0`), Алхам 5.3–5.5 (`qfull`, сэргээлт, microSD `dd`), болон эцсийн сэргээлт/`scp` хийгдсэн. Алхам 4.5 (`uplink180`), Алхам 5.1 (`uplink60clean`, `uplink60cleanboth` хэмжилт), Алхам 6 (`broker30`, `kill20`, `influx30`, `cpu45`, `disk60`) хийгдээгүй тул доорх «Нотолгоо дутуу» хэсгүүдийг дүүргэх шаардлагатай.

## Гишүүд ба хувь нэмэр

| Гишүүн | Хийсэн ажил |
|---|---|
| `B231950001 М.Нэргүй` | Лабораторийн орчин, команд болон хэмжилт гүйцэтгэх |
| `B231950003 А.Тэлмэн` | GitHub репо удирдлага (push), хэмжилтийн өгөгдөл ба дэлгэцийн зургуудыг нэгтгэх |
| `B231950027 Г.Энхбилгүүн` | Тайланг засварлах, найруулга ба бүтцийн хяналт (review) хийх |

**Git commit:** тайлан батлагдсаны дараа бүртгэнэ.  
**Tag:** `lab05-done` — үүсгээгүй.

> **Тайлангийн нотолгооны хязгаарлалт.** Бүх тоог терминал, Node-RED болон Grafana-ийн 30 дэлгэцийн зургаас буулгав. `lab05/out/*-result.json`, `*-sent.jsonl`, `bridge.jsonl` файлууд Pi-ээс Ubuntu руу хуулагдсан ч энэ тайлан бичсэн компьютер дээр байхгүй тул эх JSON-оос дахин тооцоо хийгээгүй. «(тооцоолсон)» гэж тэмдэглэсэн утгууд нь зурагт харагдсан тоонуудаас бодсон үр дүн. Хэмжигдээгүй утгыг зохиолгүй «Нотолгоо дутуу» гэж тэмдэглэв.

## 0. Хэмжилтийн орчин

| Үзүүлэлт | 🥧 Raspberry Pi — edge | 💻 Зөөврийн компьютер — cloud |
|---|---|---|
| Загвар / процессор | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `Raspberry Pi 3 Model B Plus Rev 1.4, 4×Cortex-A53 @ 1.2 GHz` (`aarch64`) | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `DESKTOP-109Q6M3, 12 хэлхээ, Ubuntu/WSL` |
| Хост ба IP | `team06@TEAM06` (`192.168.1.18`), Linux `6.18.50+rpt-rpi-v8` aarch64 | `nergui@DESKTOP-109Q6M3` (`192.168.1.5`, WSL Ubuntu, `.venv`) |
| RAM (нийт / боломжтой) | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `905 MiB RAM` (суурь боломжтой `487 MiB`, mosquitto хязгаар `128 MiB`); Лаб 5 дахь шууд хэмжилт: Нотолгоо дутуу | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `7942/5066 MiB RAM`; Лаб 5 дахь шууд хэмжилт: Нотолгоо дутуу |
| Хадгалалт | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `microSD 29 GiB` (Лаб 5.5 `dd` бичих хурд: `822 kB/s`) | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `1007 GiB диск` |
| Docker | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `Docker 29.9.1` | Лаб 01/04-ийн ижил төхөөрөмжийн лавлагаа: `Docker 29.8.1` |
| Ирмэгийн UNS угтвар | `cnc302/shutis/mhts/lab/team06nte` (`make agent` гаралт) | — |
| Үүл рүү чиглэсэн хаяг | `192.168.1.5:1883` (`failure_inject.sh` ба `make bridge`) | EMQX `emqx:1883` (compose сүлжээ); `localhost:8181` (InfluxDB 3), `localhost:1880` (Node-RED), `localhost:3000` (Grafana) |
| Контейнерүүд | `cnc302-mosquitto` (`eclipse-mosquitto:2.0.22`, порт 1883/9001) | `cnc302-emqx` (`5.8.6`), `cnc302-influxdb` (`3.2-core`), `cnc302-nodered` (`4.0.9`), `cnc302-grafana` (`11.6.16`), `cnc302-registry` (`lab02`), `cnc302-thingsboard` (`3.9.1`) |
| Өгөгдлийн сан | — | InfluxDB 3, сан `cnc302` (`_internal` ба `cnc302` жагсаалтад) |
| Терминалын таб | Pi-1, Pi-2, Pi-3 | Ubuntu-1, Ubuntu-2 |
| `make check`, `timedatectl` (NTP) | Нотолгоо дутуу (`qfull` MTTR = `-0.1 сек` тул ~0.1 с цагийн зөрүүтэй байсан байж болзошгүй) | Нотолгоо дутуу |
| Температур, `get_throttled` | Нотолгоо дутуу | — |

## 1. Гүйцэтгэсэн ажил

### 1.1 Алхам 1 — InfluxDB бэлтгэх ба бичилтийг гараар шалгах (Хүснэгт 5.1)

**[💻 Ubuntu-1]** — сан үүсгэх, `write_lp`, `query_sql`:

```bash
curl -s -w '  → HTTP %{http_code}\n' -X POST 'http://localhost:8181/api/v3/configure/database' \
  -H 'Content-Type: application/json' -d '{"db":"cnc302"}'
curl -s 'http://localhost:8181/api/v3/configure/database?format=json' | jq
curl -s -w '  → HTTP %{http_code}\n' -X POST 'http://localhost:8181/api/v3/write_lp?db=cnc302&precision=millisecond' \
  -H 'Content-Type: text/plain' \
  --data-binary "telemetry,site=test,device=test0 temperature=24.5 $(date +%s%3N)"
curl -s -X POST 'http://localhost:8181/api/v3/query_sql' -H 'Content-Type: application/json' \
  -d '{"db":"cnc302","q":"SELECT * FROM telemetry LIMIT 5","format":"json"}' | jq
curl -s 'http://localhost:8181/api/v3/query_sql?db=cnc302&format=jsonl&q=SELECT+*+FROM+telemetry+LIMIT+5'
```

Үр дүн: сан үүсгэхэд `attempted to create a resource that already exists → HTTP 409` (Лаб 1-д үүссэн, README-д зөвшөөрөгдсөн), жагсаалтад `_internal`, `cnc302`. `write_lp` → `HTTP 204`. `query_sql` (`json` ба `jsonl`) хоёулаа `device: "test0"`, `site: "test"`, `temperature: 24.5`, `time: "2026-12-06T12:14:31.778"` мөр буцаасан.

![InfluxDB сан, бичилт, асуулга](images/01-influx-create-write-query.jpg)

**Бичилтийн саатлын хэмжилт (5 удаа, `%{time_total}`):**

```bash
for i in 1 2 3 4 5; do curl -s -o /dev/null -w '%{time_total}\n' -X POST \
  'http://localhost:8181/api/v3/write_lp?db=cnc302&precision=millisecond' \
  -H 'Content-Type: text/plain' \
  --data-binary "telemetry,site=test,device=test0 temperature=2$i.0 $(date +%s%3N)"; done
```

Гаралт (с): `0.732664`, `0.976511`, `0.977735`, `0.982750`, `0.975667`.

![Бичилтийн саатал](images/02-write-latency.png)

> README-ийн жишээ утга `0.004215` с (≈ 4.2 мс) байсан бол манай 5 хэмжилт 0.73–0.98 с (дундаж ≈ 929 мс) гарсан. Шалтгааныг тусгайлан шалгаагүй (**Нотолгоо дутуу**; InfluxDB 3-ийн WAL flush хүлээлт болон WSL дискний I/O нөлөөлсөн байх магадлалтай).

### 1.2 Алхам 2 — Node-RED шугам ба Grafana самбар (Хүснэгт 5.2)

Урсгалыг хуулж импортлох:

```bash
cat lab05/flows/nodered-pipeline.json | clip.exe
```

Зураг 03-д `nodered-pipeline.json`-ийн `mqtt-broker` тохиргоо (`broker: "emqx"`, `port: "1883"`, `clientid: "nodered-cnc302"`, `protocolVersion: "5"`, `keepalive: "60"`, `cleansession: false`, `sessionExpiry: "3600"`) харагдана — README §2.3-ын шаардлагатай бүрэн таарч байна.

![Урсгалын JSON](images/03-cat-flow-json.jpg)

Node-RED-ийн урсгал (`localhost:1880/#flow/cnc302tab`): `UNS telemetry` (`mqtt in`, `connected`) → `задлан шинжлэх + шошго` (3 гаралт: 1-р гаралт → `60с цонхны нэгтгэл` ба `line protocol (түүхий)`, 2-р гаралт → `line protocol (integrity)` (`rx_ms`-тэй), 3-р гаралт → `dead-letter файл`) → `InfluxDB 3 бичих` (`POST /api/v3/write_lp?db=cnc302&precision=millisecond`) → `бичилтийг шалгах` (`204` бол `write_ok++`, эсрэг тохиолдолд `write_errors++` + `dead-letter файл`). Тусдаа салаа: `10с тутам статистик` → `тоолуур` → `статистик` (debug).

![Node-RED урсгал](images/04-nodered-flow-editor.png)

Агент ба симулятор ажиллуулах:

```bash
cd ~/cnc302/edge && make agent                                                          # Pi-2
python tools/sim_device.py --target cloud --host localhost --devices 10 --interval 1    # Ubuntu-2
```

`make agent`: `UNS суурь: cnc302/shutis/mhts/lab/team06nte`, `үе: 2.0 сек, QoS 1`, `id=edge-agent-team06nte-11566`. Симулятор: 10 төхөөрөмж, 1.0 сек, QoS 1; 10/20/30/40 сек дээр илгээсэн = 97 / 197 / 296 / 396 (9.7–10.0 мсж/с), холболт = 10, тасалдал = 0, алдаа = 0.

![Агент ба симулятор](images/06-agent-sim-device.jpg)

Статистик (10 сек тутам): өгөгдөл ирэхээс өмнө 8:37:01–8:37:51 PM-д `write_ok: 0, write_errors: 0` (зураг 05); агент ба симулятор ажилласны дараа 8:39:01–8:39:41 PM-д `write_ok` = 222, 434, 644, 854, 1064, `write_errors: 0` (зураг 07). Цааш урсгалын зурагт `бичсэн 2640` (`бичилтийг шалгах`), `ok=2534 алдаа=0` (`тоолуур`, 10 с-ийн шинэчлэлийн зөрүүтэй) харагдана (зураг 08).

![write_ok = 0](images/05-stats-write-ok-0.png)
![write_ok өсөж байна](images/07-stats-write-ok-growing.png)
![Урсгалын төлөв: бичсэн 2640, ok=2534](images/08-flow-written-ok.png)

**Чанарын шүүлт ба dead-letter туршилт (README §2.6):**

```bash
mosquitto_pub -h localhost -t 'cnc302/shutis/mhts/lab/dev9999/telemetry' \
  -m '{"ts":'"$(date +%s%3N)"',"temperature":9999,"humidity":50,"vibration_rms":0.3}'
sleep 2
curl -s -X POST 'http://localhost:8181/api/v3/query_sql' -H 'Content-Type: application/json' \
  -d '{"db":"cnc302","q":"SELECT count(*) c FROM telemetry WHERE device='"'"'dev9999'"'"'","format":"json"}'
docker exec cnc302-nodered wc -l /data/deadletter.jsonl
docker exec cnc302-nodered tail -1 /data/deadletter.jsonl
```

Үр дүн: `[{"c":0}]`; `1 /data/deadletter.jsonl`; сүүлийн мөр: `{"ts":1796561067199,"stage":"parse","reason":"range:temperature","topic":"cnc302/shutis/mhts/lab/dev9999/telemetry","raw":"..."}`.

![Dead-letter туршилт](images/09-deadletter-test.png)

**Grafana самбар** (`Лаб 5 — Шугам TEAM06`): гурван панел — `Бичилтийн хурд TEAM06` (`points`), `Идэвхтэй төхөөрөмж TEAM06` (**12**), `Температурын цуваа TEAM06` (≈ 21–27 °C). Зураг Алхам 4-өөс өмнө авсан тул тасалдлын цоорхой харагдсан Grafana зураг **Нотолгоо дутуу**.

![Grafana самбар](images/10-grafana-dashboard.png)

### 1.3 Алхам 3 — Суурь бүрэн бүтэн байдал (Хүснэгт 5.3)

**[🥧 Pi-1]** — гүүрийн төлөв бичиж эхлэх (`bridge.jsonl`):

```bash
mosquitto_sub -h localhost -F '{"ts":%U,"state":%p}' \
  -t "cnc302/$SITE/$AREA/$LINE/$DEVICE_ID/bridge/state" | tee lab05/out/bridge.jsonl
```

Retained мөр: `{"ts":1796561833.249025384,"state":1}`.

![bridge/state](images/11-bridge-state-sub.png)

**[🥧 Pi-2]** — 3 минут нийтэлж, шалгах:

```bash
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 180 --qos 1 --run-id base --outdir lab05/out
$PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" --run-id base --outdir lab05/out
```

`publish`: `attempted 1782`, `published_ok 1782`, `publish_failed 0`, `disconnects 0`, `reconnects 0` (20:57:42–21:00:24). `verify`: илгээсэн `1782`, санд олдсон `1782`, алдагдсан `0 (0.00%)`, холболтын тасалдал `0`, `✓ Тасалдал илрээгүй — бүх мессеж хүрсэн.` → `lab05/out/base-result.json`.

![publish base](images/12-publish-base.jpg)
![verify base](images/13-verify-base.jpg)

### 1.4 Алхам 4 — Өгсөх урсгал (uplink) тасрах: RPO ба MTTR (Хүснэгт 5.4, 5.5)

**4.1 & 4.3 — `uplink60` (QoS 1, 60 с тасалдал):**

```bash
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 1 --run-id uplink60 --outdir lab05/out                       # Pi-2
sleep 60 && bash lab05/failure_inject.sh uplink-down 60                                       # Pi-3
sleep 30; $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60 --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl                                                   # Pi-2
```

- `failure_inject.sh` (зураг 14): `21:11:48` → `21:12:48` (`Нийт: 60 сек`). `uplink-events.jsonl`: `1796562708585` (`state:0`) → `1796562768740` (`state:1`) = `60 155 мс ≈ 60.2 с`.
- `publish` (зураг 15): `attempted 2969`, `published_ok 2969`, `publish_failed 0`, `disconnects 0`.
- `verify` (зураг 16): илгээсэн `2969`, санд олдсон `2969`, алдагдсан `0 (0.00%)`, RPO = **0 с**, **MTTR = 0.1 сек**. Гүүрийн төлөвөөр (`--bridge-log`): `0` удаа тасарсан (`~0.0 сек`, keepalive 60 с дотор илрээгүй). Бодит тасалдлаар (`--cut-log`): `1` удаа (`~60.2 сек`), тасарсан үед `596` илгээсэн / `0` алдагдсан (`0.00%`), ажиллаж байхад `2373` / `0` (`0.00%`). Гүүр 60 с-ийн тасалдлыг илрүүлээгүй (bridge.jsonl-д state:0 гараагүй) тул мессежүүд гүүрийн дарааллаар бус, TCP дахин илгээлтээр хүрсэн байх магадлалтай. Store-and-forward дарааллыг энэ туршилтаар баталгаажуулаагүй; uplink180 хэмжилтээр шалгана.

![uplink-down 60](images/14-uplink-down-60.jpg)
![publish uplink60](images/15-publish-uplink60.jpg)
![verify uplink60](images/16-verify-uplink60.jpg)

**4.4 — `uplink60q0` (QoS 0, 60 с тасалдал):**

```bash
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 0 --run-id uplink60q0 --outdir lab05/out                     # Pi-2
sudo -v; sleep 60 && bash lab05/failure_inject.sh uplink-down 60                              # Pi-3
sleep 30; $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60q0 --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl                                                   # Pi-2
```

- `failure_inject.sh` (зураг 18): `21:20:59` → `21:21:59` (`Нийт: 60 сек`).
- `publish` (зураг 17): `attempted 2970`, `published_ok 2970`, `publish_failed 0`, `disconnects 0`.
- `verify` (зураг 19): илгээсэн `2970`, санд олдсон `2970`, алдагдсан `0 (0.00%)`, RPO = **0 с**, **MTTR = 0.0 сек**. `--bridge-log`: `0` удаа (`~0.0 сек`). `--cut-log`: логт хуримтлагдсан нийт `2` удаа (`~120.3 сек`, энэ ажиллалтынх ~60 с), тасарсан үед `596` / `0` (`0.00%`), ажиллаж байхад `2374` / `0` (`0.00%`).

![publish uplink60q0](images/17-publish-uplink60q0.jpg)
![uplink-down 60 (QoS 0)](images/18-uplink-down-60-q0.jpg)
![verify uplink60q0](images/19-verify-uplink60q0.jpg)

**Хийгдээгүй:** Алхам 4.2 (`$SYS/broker/store/messages/count`, `docker stats`) ба Алхам 4.5 (`uplink180`, 180 с тасалдал) — **Нотолгоо дутуу**.

### 1.5 Алхам 5 — `cleansession`, дарааллын хязгаар ба microSD (Хүснэгт 5.6, 5.7)

**5.1(а) `cleansession true` / `local_cleansession false`:** тохиргоог өөрчилж, `docker compose restart mosquitto` хийсэн (`Connecting bridge cloud (192.168.1.5:1883)`, зураг 20). Гэвч `uplink60clean` болон 5.1(б) `uplink60cleanboth` ажиллалтуудын `publish`/`verify` хийгдээгүй (**Нотолгоо дутуу**; зураг 30-ийн `scp` жагсаалтад ч байхгүй).

![cleansession true тохиргоо](images/20-cleansession-true-restart.jpg)

**5.3 Дарааллын хязгаар `max_queued_messages 500` (`qfull`, 120 с тасалдал):**

```bash
cd ~/cnc302/edge && make bridge
sed -i 's/^max_queued_messages .*/max_queued_messages 500/' mosquitto/mosquitto.conf
docker compose restart mosquitto && cd ~/cnc302                                               # Pi-3
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 240 --qos 1 --run-id qfull --outdir lab05/out                         # Pi-2
sudo -v; sleep 30 && bash lab05/failure_inject.sh uplink-down 120                             # Pi-3
docker compose -f ~/cnc302/edge/docker-compose.yml logs mosquitto | grep -i "dropped" | tail -5
sleep 30; $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id qfull --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl                                                   # Pi-2
```

- Тохиргоо `max_queued_messages 500` баталгаажсан (зураг 21). `uplink-down 120`: `21:34:38` → `21:36:39` (`Нийт: 121 сек`), `grep -i "dropped"` **юу ч хэвлээгүй** (зураг 22).
- `publish` (зураг 23): `attempted 2353`, `published_ok 2353`, `publish_failed 0`, `disconnects 0`.
- `verify` (зураг 24): илгээсэн `2353`, санд олдсон `2353`, алдагдсан `0 (0.00%)`, RPO = **0 с**, **MTTR = -0.1 сек (скриптийн хэвлэсэн утга; сөрөг MTTR боломжгүй тул Pi ба зөөврийн компьютерийн цагийн ~0.1 с зөрүүнээс үүссэн байж болзошгүй, бодит MTTR ≈ 0). `--bridge-log`: `2` удаа (`~17.0 сек` — өмнөх `docker compose restart mosquitto`-уудаас үүдсэн; `qfull`-ийн үед `ТАСАРСАН үед: 0`, `АЖИЛЛАЖ байхад: 2353`). `--cut-log`: хуримтлагдсан `3` удаа (`~240.4 сек`), энэ тасалдлын үед `1189` илгээсэн / `0` алдагдсан (`0.00%`), ажиллаж байхад `1164` / `0` (`0.00%`).

![max_queued_messages 500](images/21-max-queued-500.png)
![uplink-down 120 (qfull)](images/22-uplink-down-120-qfull.jpg)
![publish qfull](images/23-publish-qfull.jpg)
![verify qfull](images/24-verify-qfull.jpg)

**5.4 Анхны тохиргоонд буцаах:** `max_queued_messages 100000`, `cleansession false`, `local_cleansession false` болгож сэргээсэн (зураг 25).

![Анхны тохиргоо сэргээсэн](images/25-restore-queue-100000.png)

**5.5 microSD-гийн бичих саатал:**

```bash
dd if=/dev/zero of=~/cnc302/sdtest bs=4k count=2000 oflag=dsync 2>&1 | tail -1
rm ~/cnc302/sdtest && vmstat 1 5
```

Үр дүн (зураг 26): `8192000 bytes (8.2 MB, 7.8 MiB) copied, 9.96226 s, 822 kB/s`. Нэг 4 KiB синхрон бичилтийн дундаж саатал = `9.96226 / 2000` ≈ **4.98 мс** (≈ 201 IOPS, тооцоолсон). `vmstat 1 5`: эхний мөр (ассанаас хойших дундаж) `wa=3`, `si=1988`, `so=2089`; дараагийн 4 секундэд (бичилт дууссаны дараа) `si=0`, `so=0`, `bi=0`, `bo=0`, `id=100`, `wa=0`.

![microSD dd ба vmstat](images/26-sdtest-dd-vmstat.jpg)

### 1.6 Алхам 6–7 — Бусад эвдрэл, эцсийн сэргээлт ба файлууд

Алхам 6-ийн 5 эвдрэл (`broker30`, `kill20`, `influx30`, `cpu45`, `disk60`) хийгдээгүй (**Нотолгоо дутуу**). Харин эцсийн сэргээлт, `make health`, `git status`, `scp` амжилттай хийгдсэн:

- **Pi сэргээлт** (зураг 27, 29): `failure_inject.sh restore` → үлдсэн iptables дүрэм `(алга — зөв)`, `cnc302-mosquitto` `Up (healthy)`. `git status --short edge/` → `?? edge/.bridge.conf` (untracked түр файл; tracked `edge/` файлууд цэвэр).
- **Үүл сэргээлт + эрүүл мэнд** (зураг 28): бүх 6 контейнер `Up (healthy)`, `make health` → `EMQX 200`, `InfluxDB 200`, `Grafana 200`, `Registry 200`.
- **Үр дүн хуулах** (зураг 30): `scp` командаар `base-result.json`, `qfull-result.json`, `uplink60-result.json`, `uplink60q0-result.json`, 4 ширхэг `*-sent.jsonl`, `bridge.jsonl`, `uplink-events.jsonl`, `failure-log.txt` файлуудыг Pi (`192.168.1.18`)-ээс Ubuntu `lab05/out/` руу хуулсан.

![Pi сэргээлт](images/27-restore-pi.jpg)
![Үүл сэргээлт ба make health](images/28-restore-cloud-health.jpg)
![git status edge/](images/29-restore-git-status.jpg)
![scp файлууд](images/30-scp-out-files.jpg)

## 2. Хэмжилтийн үр дүн

### Хүснэгт 5.1 — Бичих давхаргын суурь

| Хэмжигдэхүүн | Утга | Тэмдэглэл |
|---|---|---|
| `write_lp` дундаж хугацаа (мс) | **929.1** (тооцоолсон: (732.664 + 976.511 + 977.735 + 982.750 + 975.667) / 5) | 5 хэмжилтийн дундаж, зураг 02. README жишээ (4.2 мс)-ээс өндөр |
| `write_lp` хамгийн удаан (мс) | **982.75** | 4-р хэмжилт (`0.982750` с) |
| Хариу код (амжилттай бичилт) | **204** | зураг 01 |
| `query_sql` мөр буцаав уу | **Тийм** (`device: "test0"`, `temperature: 24.5`) | `json` ба `jsonl` хоёулаа, зураг 01 |

### Хүснэгт 5.2 — Шугамын чанарын хяналт

| Хэмжигдэхүүн | Утга |
|---|---|
| `write_ok` (2 минутын дараа) | Яг 2 минутын цэг тэмдэглэгдээгүй. 8:39:01–8:39:41 PM-д `222 → 434 → 644 → 854 → 1064` (өсөлт ≈ 210 / 10 с, зураг 07); дараагийн агшинд `ok=2534` (`бичсэн 2640`, зураг 08) |
| `write_errors` | **0** (зураг 05, 07, 08: `алдаа=0`) |
| Хүрээнээс гарсан утга санд оров уу | **Үгүй** — `SELECT count(*) c ... device='dev9999'` → `[{"c":0}]` (зураг 09) |
| `deadletter.jsonl`-ийн мөрийн тоо | **1** (`stage: "parse"`, `reason: "range:temperature"`, зураг 09) |
| Grafana дээр өгөгдөл харагдав уу | **Тийм** — 3 панелд өгөгдөл, идэвхтэй төхөөрөмж = **12** (зураг 10) |

### Хүснэгт 5.3 — Суурь (эвдрэлгүй)

| Хэмжигдэхүүн | Утга |
|---|---|
| Илгээсэн (амжилттай) | **1782** (`published_ok`, зураг 12, 13) |
| Санд олдсон | **1782** (зураг 13) |
| Алдагдал % | **0.00** (0.0 байх ёстой — биелсэн) |
| Холболтын тасалдал | **0** |
| Хамгийн урт тасалдал (мессеж / сек) | **0 / 0** (`✓ Тасалдал илрээгүй — бүх мессеж хүрсэн`) |

### Хүснэгт 5.4 — Өгсөх урсгал тасрах: RPO ба MTTR ⭐

| Ажиллалт | QoS | Тасалдал (с) | Илгээсэн | Санд хүрсэн | Алдагдал % | **RPO (с)** | **MTTR (с)** | Гүүр дахин холбогдох хугацаа (с) |
|---|---|---|---|---|---|---|---|---|
| `uplink60` | 1 | 60 (бодит ~60.2) | 2969 | 2969 | 0.00 | **0** | **0.1** | Илрээгүй (`bridge.jsonl`-д `state:0` гараагүй) |
| `uplink60q0` | 0 | 60 | 2970 | 2970 | 0.00 | **0** | **0.0** | Илрээгүй (`bridge.jsonl`-д `state:0` гараагүй) |
| `uplink180` | 1 | 180 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |

### Хүснэгт 5.5 — Бодит тасалдал ба гүүрийн мэдээлсэн төлөвөөр хуваасан алдагдал (`--cut-log`, `--bridge-log`)

| Ажиллалт | Бодит тасалдал (с, `--cut-log`) | Гүүрийн мэдээлсэн тасалдал (с, `--bridge-log`) | Илрүүлэх хугацаа (с) | Бодит тасалдлын үед: илгээсэн / алдагдсан / % | Ажиллаж байхад: илгээсэн / алдагдсан / % |
|---|---|---|---|---|---|
| `uplink60` (QoS 1) | ~60.2 (1 удаа) | ~0.0 (0 удаа) | > 60 (илрүүлж амжаагүй) | 596 / 0 / 0.00% | 2373 / 0 / 0.00% |
| `uplink60q0` (QoS 0) | ~60 (логт нийт 2 удаа, ~120.3) | ~0.0 (0 удаа) | > 60 (илрүүлж амжаагүй) | 596 / 0 / 0.00% | 2374 / 0 / 0.00% |
| `uplink180` (QoS 1) | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |

### Хүснэгт 5.6 — `cleansession` ба дарааллын хязгаарын харьцуулалт

| Тохиргоо | Гүүр унасан үед илгээсэн | Алдагдсан | Алдагдал % | Дараалал хадгалагдав уу |
|---|---|---|---|---|
| `cleansession false`, `local_cleansession false`, дараалал 100000 (үндсэн, `uplink60`) | 596 (`--cut-log`) | 0 | 0.00 | Тийм |
| `cleansession true`, `local_cleansession false`, дараалал 100000 | Нотолгоо дутуу (тохиргоо хийсэн ч `uplink60clean` ажиллалт байхгүй) | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| `cleansession true`, `local_cleansession true`, дараалал 100000 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| `cleansession false`, дараалал 500 (`qfull`, 120 с тасалдал) | 1189 (`--cut-log`) | 0 | 0.00 | Тодорхойгүй (дараалал 500-д хүрээгүй; логт dropped гараагүй, зураг 22, 24) |

> `qfull` туршилтад 120 с (бодит 121 с) тасалдлын үед 1189 мессеж илгээгдсэн нь max_queued_messages = 500-аас олон боловч алдагдал 0.00%, mosquitto логт dropped мөр гараагүй. Гүүр тасралтыг илрүүлээгүй (--bridge-log: ТАСАРСАН үед 0) тул мессежүүд гүүрийн дараалалд биш, TCP илгээх буферт (≈ 1189 × 100 Б ≈ 119 KB) хуримтлагдсан байж болзошгүй. Энэ нь таамаглал бөгөөд батлаагүй. Дарааллын халилтыг үнэхээр шалгахын тулд илгээх хурд эсвэл ачааллын хэмжээг нэмэх, эсвэл тасалдлыг keepalive-ээс урт болгож дахин ажиллуулна.

### Хүснэгт 5.7 — Дарааллын нөөцийн зардал

| Асуулт | Хариулт |
|---|---|
| Нэг мессежийн бодит хэмжээ (Б) | Нотолгоо дутуу (хэмжигдээгүй). Лавлагаа: `sent.jsonl` логийн мөрийн дундаж хэмжээ ≈ 101–103 Б (`base-sent.jsonl` 176 KB / 1782, `qfull-sent.jsonl` 236 KB / 2353, зураг 30 — энэ нь лог мөрийн хэмжээ, MQTT ачаалал биш); Лаб 04 README жишиг ачаалал = 200 Б |
| 100 000 мессежийн RAM (MiB) | Тооцоолсон үнэлгээ (хэмжилт биш): 100 Б/мсж гэвэл ≈ **9.5 MiB**; 200 Б/мсж гэвэл ≈ **19.1 MiB**; mosquitto-гийн дотоод бүтэц/мета-өгөгдлийг оруулан 500–1000 Б/мсж гэж таамаглавал ≈ **48–95 MiB** |
| Дараалал дүүрэх хугацаа таны хурдаар (с) | **10 000 с** (≈ 2 цаг 47 мин, тооцоолсон: `100 000 / 10 мсж/с`) |
| Дараалал өсөх үед mosquitto-гийн RAM хэдээр өсөв (MiB) | Нотолгоо дутуу (`docker stats` зураг байхгүй) |
| Дараалал халихад аль мессеж хаягдав (хуучин уу, шинэ үү) | Нотолгоо дутуу (`qfull`-д 0% алдагдал гарсан). Албан ёсны баримтаар (README §3): хязгаарт хүрсний дараах **шинэ** мессеж хаягдана |

**Дарааллын RAM-ын арифметик (README §5.2, тооцоолсон үнэлгээ):**
- `100 000 мессеж × 100–200 Б (ачаалал) = 9.5–19.1 MiB`; mosquitto-гийн дотоод зардалтай (500–1000 Б/мсж таамаг) `≈ 48–95 MiB`.
- Pi-гийн боломжтой RAM (Лаб 04, Хүснэгт 4.1) = **487 MiB**; гэхдээ mosquitto контейнерийн RAM хязгаар **128 MiB** (суурь ашиглалт 60.64 MiB, үлдэгдэл ≈ **67 MiB**).
- Дүгнэлт (үнэлгээ): Pi хост өөрөө 487 MiB RAM-тай тул амьд үлдэх магадлалтай ч, **128 MiB хязгаартай mosquitto контейнер** мессеж тус бүр ≥ 700 Б санах ой зарцуулбал OOMKilled болох эрсдэлтэй.

**microSD бичих саатал (README §5.5):** `8192000 Б (7.8 MiB)`, `9.96226 с`, **822 kB/s** (`0.822 MB/s`), нэг 4 KiB синхрон бичилт дунджаар **4.98 мс** (зураг 26).

### Хүснэгт 5.8 — Эвдрэлийн матриц ⭐

| # | Эвдрэл | Үргэлжлэл (с) | Шинж тэмдэг | Илгээсэн | Санд хүрсэн | Алдагдал % | RPO (с) | MTTR (с) | Автоматаар сэргэв үү |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Суурь (эвдрэлгүй) | — | Эвдрэлгүй, тасалдал 0 | 1782 | 1782 | 0.00 | 0 | — | — |
| 1 | `uplink-down`, QoS 1 (`uplink60`) | 60 (бодит ~60.2) | `iptables DROP` 60 с; `bridge.jsonl`-д `state:0` гараагүй | 2969 | 2969 | 0.00 | 0 | 0.1 | Тийм |
| 2 | `uplink-down`, QoS 0 (`uplink60q0`) | 60 | `iptables DROP` 60 с; `bridge.jsonl`-д `state:0` гараагүй | 2970 | 2970 | 0.00 | 0 | 0.0 | Тийм |
| 3 | `uplink-down`, QoS 1 (`uplink180`) | 180 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 4 | `cleansession true` (+ `local_cleansession true`) | 60 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 5 | Дараалал 500 (`qfull`) | 120 (бодит 121) | `iptables DROP` 120 с; `dropped` лог гараагүй | 2353 | 2353 | 0.00 | 0 | -0.1 | Тийм |
| 6 | `broker` (SIGTERM) | 30 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 6б | `broker-kill` (SIGKILL) | 20 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 7 | `influx` (үүлний сан) | 30 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 8 | `cpu` | 45 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |
| 9 | `disk` | 60 | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу | Нотолгоо дутуу |

## 3. Дүгнэлт ба найдвартай байдлын паспорт

1. **Өгөгдлийн шугам бүрэн ажилласан:** InfluxDB 3 (`HTTP 204`), Node-RED (`write_errors = 0`, `write_ok` 222 → 1064 → 2534), чанарын шүүлт (`temperature = 9999` → санд `c = 0`, `/data/deadletter.jsonl`-д `stage: "parse"`, `reason: "range:temperature"`), Grafana (`Лаб 5 — Шугам TEAM06`, 3 панел, 12 төхөөрөмж).
2. **Суурь ба 60 с өгсөх урсгалын тасалдалд 0% алдагдал:** `base` (1782/1782), `uplink60` QoS 1 (2969/2969, тасарсан үед 596/596, **RPO = 0 с, MTTR = 0.1 с**), `uplink60q0` QoS 0 (2970/2970, тасарсан үед 596/596, **RPO = 0 с, MTTR = 0.0 с**). Хоёр 60 с тасалдалд `bridge.jsonl` дээр `state:0` гараагүй нь `keepalive_interval = 60` с-тэй нийцэж байгаа бөгөөд `--cut-log` ашиглан бодит тасалдлыг баталгаажуулсан.
3. **microSD бичих саатал:** `822 kB/s` (≈ 4.98 мс / 4 KiB синхрон бичилт). Иймд мессеж бүрийг шууд диск рүү бичих боломжгүй, mosquitto RAM-д буферлэж `autosave_interval 60` тутамд хадгалах нь үндэслэлтэй.
4. **Цагийн синхрончлол ба бичилтийн саатал:** `qfull`-ийн MTTR `-0.1 сек` гарсан нь Pi ба зөөврийн компьютерийн цаг ~100 мс зөрүүтэй байсан байж болзошгүйг илтгэнэ (timedatectl шалгаагүй тул батлаагүй) `write_lp` дундаж саатал 929 мс нь README жишээнээс өндөр тул шалтгааныг шалгах шаардлагатай.
5. **Багийн найдвартай байдлын паспорт (ноорог — дутуу туршилтуудын дараа баталгаажуулна):**
   - **Зорилтот RPO:** `0 с` (төлөвлөсөн болон 60 с хүртэлх сүлжээний тасалдалд `uplink60`-аар нотлогдсон); цахилгаан гэнэт тасрахад (`autosave_interval 60`) `≤ 60 с` (онолын, `broker-kill` хэмжигдээгүй).
   - **Зорилтот MTTR:** `≤ 10 с` (богино тасалдалд 0.1 с хэмжигдсэн; `keepalive` давсан урт тасалдалд `restart_timeout 5 60` нэмэгдэнэ — `uplink180` хэмжигдээгүй).
   - **Шаардлагатай тохиргоо:** QoS 1, `cleansession false`, `local_cleansession false`, `queue_qos0_messages true`, `persistence true`, `max_queued_messages` утгыг 128 MiB контейнерийн хязгаарт багтаан сонгох (жишээ нь 20 000–50 000).
6. **Дутуу хэсгүүд:** `uplink180`, `uplink60clean` / `uplink60cleanboth`, Алхам 6-ийн 5 эвдрэл (`broker30`, `kill20`, `influx30`, `cpu45`, `disk60`), Grafana дээрх тасалдлын цоорхойн зураг, мөн `lab05-done` Git tag.

## 4. Хяналтын асуултын хариулт

1. **Хүснэгт 5.5, QoS 1 — бодит тасалдлын үед хэд алдагдав? Аль тохиргоо боломжтой болгов? `cleansession` ба `local_cleansession`-ийн ялгаа?**  
   `uplink60` (QoS 1)-д бодит тасалдлын (~60.2 с) үед илгээсэн **596** мессежээс **0** алдагдсан (`0.00%`). Үүнийг `cleansession false`, `local_cleansession false` (мөн QoS 1-ийн PUBACK хүлээлт) боломжтой болгосон. Хүснэгт 5.6-ийн 2 ба 3-р мөр манай хэмжилтэд **Нотолгоо дутуу**. Онолоор (README §3): `cleansession` нь алсын (EMQX) талын session/захиалгыг, `local_cleansession` нь гүүрний локал (Pi mosquitto) дарааллыг удирддаг тул зөвхөн `cleansession true` хийхэд локал дараалал хадгалагдаж, хоёуланг `true` болгоход дараалал устана.
2. **QoS 0 ба QoS 1-ийн алдагдлын зөрүү? `queue_qos0_messages true` үед ялгаа бага байвал юуг харуулах вэ?**  
   Манай 60 с туршилтад `uplink60` (QoS 1) ба `uplink60q0` (QoS 0) хоёулаа **0.00%** алдагдалтай (зөрүү **0%**) гарсан. Энэ нь 60 с тасалдлын турш гүүр `keepalive_interval = 60` с-ээс өмнө холболтоо хаагаагүй тул TCP давхаргын дахин илгээлт болон `queue_qos0_messages true` тохиргоо хамтран богино тасалдлыг давж чадсаныг харуулна (урт тасалдалд TCP хаагдвал илрүүлэхээс өмнөх QoS 0 мессеж алдагдах эрсдэлтэй).
3. **RPO ба MTTR хэдэн секунд гарав? Аль нь илүү муу вэ? 40 секунд хоцорч ирсэн мессеж ямар хэрэглээнд болох, ямарт нь болохгүй вэ?**  
   `uplink60`-д **RPO = 0 с**, **MTTR = 0.1 с**; `uplink60q0`-д **RPO = 0 с**, **MTTR = 0.0 с** (`uplink180` — Нотолгоо дутуу). RPO нь бүрмөсөн алдагдсан өгөгдлийн хугацаа тул түүхэн бүрэн бүтэн байдлын хувьд RPO муу байх нь илүү ноцтой, харин бодит хугацааны хяналтад MTTR өндөр байх нь аюултай. 40 с хоцорсон мессеж нь Grafana чиг хандлага, түүхэн тайлан/шинжилгээнд хүлээн зөвшөөрөгдөх боловч яаралтай дохиолол, аваарын зогсоолт (e-stop), хаалттай хэлхээний удирдлагад тохиромжгүй.
4. **`max_queued_messages 100000` хэдэн MiB? Pi 3B-ийн RAM-тай харьцуулахад аюулгүй юу? Ямар утга сонгох вэ?**  
   Нэг мессежийн бодит RAM хэмжээ хэмжигдээгүй (**Нотолгоо дутуу**). Тооцоолсон үнэлгээгээр 100–200 Б ачаалалд 9.5–19.1 MiB, харин mosquitto-гийн дотоод бүтэцтэй (500–1000 Б/мсж таамаг) **48–95 MiB** болно. Pi-ийн сул RAM 487 MiB (Лаб 04, Хүснэгт 4.1) боловч mosquitto контейнерийн хязгаар **128 MiB** (суурь 60.64 MiB ашиглаж байсан, чөлөөт ≈ 67 MiB) тул `100000` нь контейнер OOM болох эрсдэлтэй. Аюулгүйн нөөцтэйгээр `20000–50000` (10 мсж/с-ээр 33–83 мин тасалдал даана) орчим утга эсвэл `max_queued_bytes` (жишээ нь 32–48 MiB) хамт тохируулах нь илүү аюулгүй.
5. **Дараалал 500 болгосон туршилтад (`qfull`) аль мессеж алдагдав — эхнийх үү, сүүлийнх үү?**  
   Манай `qfull` хэмжилтэд **0 мессеж алдагдсан** (2353/2353, тасарсан үед 1189/1189, `dropped` лог гараагүй, зураг 22, 24) тул халилтын чиглэлийг туршилтаар ажиглаагүй (**Нотолгоо дутуу**). Албан ёсны баримтаар (README §3): mosquitto нь хязгаарт хүрсний дараах **шинэ** мессежийг чимээгүй хаядаг (drop-new, хуучин нь үлдэнэ). Түүхэн тасралтгүй байдалд drop-new тохиромжтой ч бодит хугацааны төлөв хянахад шинэ утга илүү үнэтэй (drop-oldest илүү).
6. **`influx` эвдрэл: хэдэн мессеж алдагдав, dead-letter-т хэд орсон бэ? Чимээгүй эвдрэлийг хэрхэн илрүүлэх вэ?**  
   `influx30` хийгдээгүй тул Хүснэгт 5.8-ын 7-р мөрийн тоо **Нотолгоо дутуу** (зөвхөн `parse` шатны dead-letter = 1 мөр нотлогдсон, зураг 09). Node-RED урсгалын кодоос (`nodered-pipeline.json`): InfluxDB унахад `http request` нь 204-өөс өөр код эсвэл `ECONNREFUSED`/`ENOTFOUND` буцаана; `бичилтийг шалгах` функц `write_errors`-ийг нэмэгдүүлж, мессеж бүрийг `stage: "write"` хэлбэрээр `lp` мөрийн хамт `/data/deadletter.jsonl`-д бичнэ. Төхөөрөмж MQTT ack-ийг брокероос авдаг тул юу ч анзаарахгүй. Илрүүлэхийн тулд: 10 с тутам гарах `статистик` зангилааны `write_errors > 0` утга дээр дохиолол тавих, `/data/deadletter.jsonl`-ийн мөрийн тоо өсөхийг хянах, мөн InfluxDB дэх сүүлийн цэгийн нас `> 15–30 с` болмогц Grafana alert ажиллуулна.
7. **`dd … oflag=dsync` хэмжилт: MB/с, нэг бичилтийн мс? `autosave_interval 60` ба InfluxDB-д хэрхэн нөлөөлөх вэ? 6 ба 6б мөрийн ялгаа?**  
   Манай хэмжилтээр (зураг 26): **822 kB/s** (`0.822 MB/s`), нэг 4 KiB синхрон бичилт дунджаар **4.98 мс** (≈ 201 IOPS). Ийм удаан синхрон бичилттэй microSD дээр мессеж бүрийг шууд диск рүү буулгавал өндөр хурдад I/O ханаж (`wa` өснө) карт хурдан элэгдэнэ. Тиймээс mosquitto дарааллыг RAM-д барьж `autosave_interval 60` тутамд `mosquitto.db` рүү багцлан бичдэг; энэ нь гэнэтийн уналтад сүүлийн ≤ 60 с-ийн дараалал алдагдах эрсдэлтэй. Хүснэгт 5.8-ын 6 (`broker`, SIGTERM) ба 6б (`broker-kill`, SIGKILL) хэмжигдээгүй (**Нотолгоо дутуу**); онолоор SIGTERM үед `mosquitto.db` хадгалагдах бол SIGKILL үед хадгалагдахгүй тул RPO өснө.
8. **Гүүр тасралтыг хэдэн секундын дараа илрүүлэв? `keepalive_interval`-ийг 60 → 15 болговол RPO (QoS 0), MTTR ба зардал хэрхэн өөрчлөгдөх вэ?**  
   60 с тасалдлуудад (`uplink60`, `uplink60q0`) гүүр тасралтыг **илрүүлж амжаагүй** (`--bridge-log`: 0 удаа, > 60 с). `keepalive_interval`-ийг 60-аас 15 с болговол тасралтыг илүү хурдан илрүүлж (QoS 0-ийн TCP-д алдагдах цонх багасч RPO сайжрах, урт тасалдлын дараа дахин холболт эрт эхлэх тул MTTR багасах) давуу талтай; харин зардал нь 4 дахин олон PINGREQ/PINGRESP урсгал болон тогтворгүй сүлжээнд худал тасалдал (false disconnect) нэмэгдэх эрсдэл юм.

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Төлөв |
|---|---|---|---|
| `cat lab05/out/uplink-events.jsonl` → `No such file or directory` | Команд `~/cnc302/edge` хавтаснаас ажилласан | `cd ..` хийж `~/cnc302` дээрээс давтсан | Шийдсэн (зураг 14) |
| `write_ok = 0` (8:37 PM) | Агент/симулятор эхлэхээс өмнөх статистик | Агент ба симулятор асаахад 222 → 1064 → 2534 болж өссөн | Шийдсэн (зураг 05, 07, 08) |
| `write_lp` саатал ≈ 0.73–0.98 с (README ≈ 4.2 мс) | Тодруулаагүй (WAL flush / WSL I/O байж болзошгүй) | Шалгаагүй | Шийдээгүй (зураг 02) |
| `qfull` MTTR = `-0.1 сек` | Pi ба зөөврийн компьютерийн цаг ~0.1 с зөрүүтэй (`timedatectl` шалгаагүй) | Хоёр хост дээр NTP (`timedatectl`) шалгах | Шийдээгүй (зураг 24) |
| `git status --short edge/` → `?? edge/.bridge.conf` | Түр/далд файл үлдсэн | Шаардлагагүй бол устгах эсвэл `.gitignore` шалгах | Шийдээгүй (зураг 29) |

## 6. Ашигласан эх сурвалж

- `lab05/README.md` (BatdalaiS/CNC302_IoT_Platform), `lab05/data_integrity.py`, `lab05/failure_inject.sh`, `lab05/flows/nodered-pipeline.json`
- [mosquitto.conf(5)](https://mosquitto.org/man/mosquitto-conf-5.html), [InfluxDB 3 Core — v3 write_lp API](https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/), [Grafana — InfluxDB query editor](https://grafana.com/docs/grafana/latest/datasources/influxdb/query-editor/), [Node-RED — Handling errors](https://nodered.org/docs/user-guide/handling-errors)
- Хиймэл оюуны туслах: энэ тайлангийн ноорог, хүснэгтийн бүтцийг дэлгэцийн зургаас бөглөхөд ашигласан; тоо бүрийг зурагтай тулган шалгасан.

## 7. Хэмжилтийн файлууд

`lab05/out/` дотор (`scp`-ээр Pi-ээс Ubuntu руу хуулагдсан, зураг 30; Git-д зөвхөн `*-result.json`, `failure-log.txt`-ийг `git add -f`):

- Үр дүнгийн JSON: `base-result.json` (196 Б), `uplink60-result.json` (733 Б), `uplink60q0-result.json` (736 Б), `qfull-result.json` (737 Б)
- Илгээлтийн лог (Git-д оруулахгүй): `base-sent.jsonl` (176 KB), `uplink60-sent.jsonl` (306 KB), `uplink60q0-sent.jsonl` (312 KB), `qfull-sent.jsonl` (236 KB)
- Төлөв ба эвдрэлийн лог: `bridge.jsonl` (304 Б), `uplink-events.jsonl` (186 Б), `failure-log.txt` (2330 Б)
- Dead-letter файл: Node-RED контейнер дотор `/data/deadletter.jsonl` (volume `nodered-data`)
- Тайлангийн зургууд: `images/01-influx-create-write-query.jpg` … `images/30-scp-out-files.jpg` (нийт 30 зураг)
