# 新岩館檢查（2027-01-01）

由 `src/find_new_gyms.py` 在 GitHub Actions 上每半年產生一次（1 月、7 月）。
OSM 連線：成功

第一次檢查：以下是 OSM 上目前有、但地圖還沒收錄的攀岩地點。之後只會列出新出現的。

這些只是候選，可能是戶外岩場、已停業或名稱不準。要收錄的話，確認是室內館後加到 `data/manual/gyms_seed.json`，不能確認的寫進 `verify`。

| 關注地區 | 名稱 | 標籤 | 連結 |
|---|---|---|---|
| ⭐ 宜蘭 | 攀岩場 | sport=climbing | [OSM](https://www.openstreetmap.org/node/9501881753) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
| ⭐ 宜蘭 | 宜蘭國民運動中心 | leisure=sports_centre, sport=swimming;climbing;cycling;table_tennis, website=https://yilansports.com.tw/ | [OSM](https://www.openstreetmap.org/relation/20671094) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%AE%9C%E8%98%AD%E5%9C%8B%E6%B0%91%E9%81%8B%E5%8B%95%E4%B8%AD%E5%BF%83%20%E6%94%80%E5%B2%A9) |
| ⭐ 永和 | （無名稱） | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/node/5377430582) [Google 地圖](https://www.google.com/maps/search/?api=1&query=25.0076184%2C121.5277635) |
| ⭐ 永和 | 攀岩場 |  | [OSM](https://www.openstreetmap.org/way/1245787756) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
| ⭐ 永和 | 永和獅子攀岩廣場 | sport=climbing | [OSM](https://www.openstreetmap.org/way/1467096805) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%B0%B8%E5%92%8C%E7%8D%85%E5%AD%90%E6%94%80%E5%B2%A9%E5%BB%A3%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 根抱石 |  | [OSM](https://www.openstreetmap.org/node/4070047136) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A0%B9%E6%8A%B1%E7%9F%B3%20%E6%94%80%E5%B2%A9) |
|  | 攀岩場 | sport=climbing | [OSM](https://www.openstreetmap.org/node/4074616534) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 唭哩岸攀岩場 |  | [OSM](https://www.openstreetmap.org/node/4164220050) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%94%AD%E5%93%A9%E5%B2%B8%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 樹抱石 |  | [OSM](https://www.openstreetmap.org/node/4221005940) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A8%B9%E6%8A%B1%E7%9F%B3%20%E6%94%80%E5%B2%A9) |
|  | 瑠公攀岩基地 | leisure=fitness_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/4526316791) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E7%91%A0%E5%85%AC%E6%94%80%E5%B2%A9%E5%9F%BA%E5%9C%B0%20%E6%94%80%E5%B2%A9) |
|  | 攀岩塔 | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/node/5655150586) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A1%94%20%E6%94%80%E5%B2%A9) |
|  | The Bivy | sport=climbing, website=https://www.taiwanrockclimbing.com | [OSM](https://www.openstreetmap.org/node/6794354109) [Google 地圖](https://www.google.com/maps/search/?api=1&query=The%20Bivy%20%E6%94%80%E5%B2%A9) |
|  | 樹抱石 |  | [OSM](https://www.openstreetmap.org/node/7259943041) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A8%B9%E6%8A%B1%E7%9F%B3%20%E6%94%80%E5%B2%A9) |
|  | 樹抱石 |  | [OSM](https://www.openstreetmap.org/node/8569322985) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A8%B9%E6%8A%B1%E7%9F%B3%20%E6%94%80%E5%B2%A9) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/9467562650) [Google 地圖](https://www.google.com/maps/search/?api=1&query=24.5565554%2C120.7530961) |
|  | 壽山岩場 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/9481324542) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%A3%BD%E5%B1%B1%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 迪卡儂 | sport=fitness;soccer;exercise;basketball;cycling;baseball;camping;climbing, website=https://www.decathlon.tw/ | [OSM](https://www.openstreetmap.org/node/9524456390) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E8%BF%AA%E5%8D%A1%E5%84%82%20%E6%94%80%E5%B2%A9) |
|  | 攀岩場 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/9862100448) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | Rock Climbers |  | [OSM](https://www.openstreetmap.org/node/10277714385) [Google 地圖](https://www.google.com/maps/search/?api=1&query=Rock%20Climbers%20%E6%94%80%E5%B2%A9) |
|  | 樹抱石神木 |  | [OSM](https://www.openstreetmap.org/node/10968481771) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A8%B9%E6%8A%B1%E7%9F%B3%E7%A5%9E%E6%9C%A8%20%E6%94%80%E5%B2%A9) |
|  | 原岩攀岩館-明德店 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/13417522409) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%8E%9F%E5%B2%A9%E6%94%80%E5%B2%A9%E9%A4%A8-%E6%98%8E%E5%BE%B7%E5%BA%97%20%E6%94%80%E5%B2%A9) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/node/13437893337) [Google 地圖](https://www.google.com/maps/search/?api=1&query=22.9980705%2C120.2154637) |
|  | 階梯攀岩區 | leisure=playground | [OSM](https://www.openstreetmap.org/node/14272888127) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%9A%8E%E6%A2%AF%E6%94%80%E5%B2%A9%E5%8D%80%20%E6%94%80%E5%B2%A9) |
|  | 體育活動中心 | sport=climbing | [OSM](https://www.openstreetmap.org/way/193248286) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%AB%94%E8%82%B2%E6%B4%BB%E5%8B%95%E4%B8%AD%E5%BF%83%20%E6%94%80%E5%B2%A9) |
|  | 體育館 | sport=multi;basketball;volleyball;climbing;bedminton | [OSM](https://www.openstreetmap.org/way/193249153) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%AB%94%E8%82%B2%E9%A4%A8%20%E6%94%80%E5%B2%A9) |
|  | 大安運動中心 | leisure=sports_centre, sport=badminton;basketball;climbing;golf;roller_skating;swimming;table_tennis, website=https://dasc.cyc.org.tw/ | [OSM](https://www.openstreetmap.org/way/194580871) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%A4%A7%E5%AE%89%E9%81%8B%E5%8B%95%E4%B8%AD%E5%BF%83%20%E6%94%80%E5%B2%A9) |
|  | 攀岩場地 | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/way/286922783) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%E5%9C%B0%20%E6%94%80%E5%B2%A9) |
|  | 探索教學體驗場地 | sport=climbing_adventure | [OSM](https://www.openstreetmap.org/way/335698567) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%8E%A2%E7%B4%A2%E6%95%99%E5%AD%B8%E9%AB%94%E9%A9%97%E5%A0%B4%E5%9C%B0%20%E6%94%80%E5%B2%A9) |
|  | 三重國民運動中心 | leisure=stadium, sport=basketball;swimming;climbing;badminton;running | [OSM](https://www.openstreetmap.org/way/344665661) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E4%B8%89%E9%87%8D%E5%9C%8B%E6%B0%91%E9%81%8B%E5%8B%95%E4%B8%AD%E5%BF%83%20%E6%94%80%E5%B2%A9) |
|  | （無名稱） | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/way/356901118) [Google 地圖](https://www.google.com/maps/search/?api=1&query=24.1177844%2C120.6741231) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/362518883) [Google 地圖](https://www.google.com/maps/search/?api=1&query=24.1213633%2C120.5974698) |
|  | （無名稱） | sport=climbing_adventure | [OSM](https://www.openstreetmap.org/way/362518900) [Google 地圖](https://www.google.com/maps/search/?api=1&query=24.1204683%2C120.5987238) |
|  | 攀岩場 | leisure=pitch | [OSM](https://www.openstreetmap.org/way/368190046) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 攀岩場 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/402105183) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 雷朗極限探索園區 | leisure=sports_centre, sport=climbing_adventure | [OSM](https://www.openstreetmap.org/way/452709117) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%9B%B7%E6%9C%97%E6%A5%B5%E9%99%90%E6%8E%A2%E7%B4%A2%E5%9C%92%E5%8D%80%20%E6%94%80%E5%B2%A9) |
|  | 攀岩場 | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/way/496585246) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 探索教育場 | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/way/527264957) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%8E%A2%E7%B4%A2%E6%95%99%E8%82%B2%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | 體育館 | sport=multi;basketball;volleyball;climbing;bedminton | [OSM](https://www.openstreetmap.org/way/545409736) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%AB%94%E8%82%B2%E9%A4%A8%20%E6%94%80%E5%B2%A9) |
|  | 體育館 | sport=multi;basketball;volleyball;climbing;bedminton | [OSM](https://www.openstreetmap.org/way/545409737) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%AB%94%E8%82%B2%E9%A4%A8%20%E6%94%80%E5%B2%A9) |
|  | 體育館 | sport=multi;basketball;volleyball;climbing;bedminton | [OSM](https://www.openstreetmap.org/way/546233037) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%AB%94%E8%82%B2%E9%A4%A8%20%E6%94%80%E5%B2%A9) |
|  | 霞雲探索教育基地 | leisure=sports_centre, sport=climbing;溜索 | [OSM](https://www.openstreetmap.org/way/673602573) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E9%9C%9E%E9%9B%B2%E6%8E%A2%E7%B4%A2%E6%95%99%E8%82%B2%E5%9F%BA%E5%9C%B0%20%E6%94%80%E5%B2%A9) |
|  | 山訓攀岩場 |  | [OSM](https://www.openstreetmap.org/way/733467687) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%B1%B1%E8%A8%93%E6%94%80%E5%B2%A9%E5%A0%B4%20%E6%94%80%E5%B2%A9) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/819112651) [Google 地圖](https://www.google.com/maps/search/?api=1&query=25.0970782%2C121.740984) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/820113975) [Google 地圖](https://www.google.com/maps/search/?api=1&query=22.6680491%2C120.3494135) |
|  | 桃園青年體驗學習園區 | leisure=sports_centre, sport=climbing_adventure, website=https://www.tyacamps.com.tw/ | [OSM](https://www.openstreetmap.org/way/1012320346) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%A1%83%E5%9C%92%E9%9D%92%E5%B9%B4%E9%AB%94%E9%A9%97%E5%AD%B8%E7%BF%92%E5%9C%92%E5%8D%80%20%E6%94%80%E5%B2%A9) |
|  | 安樂社區攀爬樂園 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/1158096957) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%AE%89%E6%A8%82%E7%A4%BE%E5%8D%80%E6%94%80%E7%88%AC%E6%A8%82%E5%9C%92%20%E6%94%80%E5%B2%A9) |
|  | 攀岩運動區 | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/way/1377997014) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E6%94%80%E5%B2%A9%E9%81%8B%E5%8B%95%E5%8D%80%20%E6%94%80%E5%B2%A9) |
|  | 嘉義市國民運動中心 | leisure=sports_centre, sport=swimming;table_tennis;badminton;billiards;basketball;climbing;fitness | [OSM](https://www.openstreetmap.org/way/1536509589) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E5%98%89%E7%BE%A9%E5%B8%82%E5%9C%8B%E6%B0%91%E9%81%8B%E5%8B%95%E4%B8%AD%E5%BF%83%20%E6%94%80%E5%B2%A9) |
|  | （無名稱） | leisure=pitch, sport=climbing | [OSM](https://www.openstreetmap.org/way/1567346215) [Google 地圖](https://www.google.com/maps/search/?api=1&query=25.0517309%2C121.6074871) |
|  | （無名稱） | leisure=sports_centre, sport=climbing | [OSM](https://www.openstreetmap.org/relation/13707059) [Google 地圖](https://www.google.com/maps/search/?api=1&query=24.1531656%2C120.6396242) |
|  | 迪卡儂 | sport=fitness;table_tennis;climbing;swimming;soccer;basketball;multi;tennis;gymnastics;equestrian;baseball;yoga;shooting;skateboard;exercise;canoe;billiards;volleyball;skiing;disc_golf | [OSM](https://www.openstreetmap.org/relation/22787238) [Google 地圖](https://www.google.com/maps/search/?api=1&query=%E8%BF%AA%E5%8D%A1%E5%84%82%20%E6%94%80%E5%B2%A9) |

## 關注地區手動對照

OSM 常常比較晚才有新館，請點下面的連結，看有沒有地圖上還沒有的館：

- **宜蘭**：[攀岩館](https://www.google.com/maps/search/?api=1&query=%E5%AE%9C%E8%98%AD%20%E6%94%80%E5%B2%A9%E9%A4%A8) [抱石](https://www.google.com/maps/search/?api=1&query=%E5%AE%9C%E8%98%AD%20%E6%8A%B1%E7%9F%B3)。地圖已收錄：久淘攀岩館 宜大殿、舞岩抱石攀岩館
- **永和**：[攀岩館](https://www.google.com/maps/search/?api=1&query=%E6%B0%B8%E5%92%8C%20%E6%94%80%E5%B2%A9%E9%A4%A8) [抱石](https://www.google.com/maps/search/?api=1&query=%E6%B0%B8%E5%92%8C%20%E6%8A%B1%E7%9F%B3)。地圖已收錄：趣攀岩 TitoRock（永和國民運動中心）
