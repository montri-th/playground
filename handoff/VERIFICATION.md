# Verification record — release 0.2.0 (2026-12-25)

## Automated

- `npm test`: 176 pass, 0 fail (run 2026-12-25 on the generated repository).
- `check-new-demo.mjs` of the demo hub (starter naming citymeter-shell 0.7.8): every check passes (files, shell, discovery, languages, versions, identity, trend, trend-files, hygiene, campus, budget).
- Data: the page's default view holds every listing of the export (574); 306 of them pass the sheet's count rule. The sheet was read on 2026-12-25; the export's SHA-256 is `585243373cea184be194438307159c0ac75984152551b62a163aa1783af84882`.
- Brand marks: 260 of 280 brands; every file used has the SHA-256 the research register records for that brand id, and the bytes in the sprite have the SHA-256 the manifest records.
- Contact data: no published file carries a telephone number, an e-mail address or a LINE account, read percent-decoded too; 10 source links are withheld for that reason.

## Rendered locally

- 2026-12-25, headless Chromium with software WebGL, the files of this release served from a local web server beside what the sibling demos publish. The basemap's tile host is not reachable there, so the basemap itself (roads, water, context buildings) was empty.
- Five views: Thai, light, 1440 × 900 · English, dark, 1440 × 900 · Thai, light, 393 × 740 · English, dark, 393 × 740 · Bangkok in Thai, light, 1440 × 900.
- In all five: no error in the console, no failed request of the page's own, no sideways scroll, no clipped text, no text under 12 px, no English string missing (`window.__citymeterI18n.missing` empty), no map label that reads 0.
- What the first view said: “574 รายการในทะเบียนวิจัย · 306 ผ่านเกณฑ์นับของชีต · 268 รอตรวจหรือไม่นับ · รายการซ้ำและส่วนย่อย 163 รายการแสดงไว้ แต่ไม่รวมในยอดพื้นที่” · “8% ของแบรนด์อยู่ใน 3 ย่านนี้ สยาม · สวนหลวง ร.9 · วงแหวนรามอินทรา 16 จาก 203 แบรนด์ · 22 จาก 411 รายการ”; in English: “574 listings in the research register · 306 pass the sheet’s count rule · 268 wait for a check or are not counted · 163 duplicate listings and parts of a listed place are shown and left out of the area totals”. The legend read “ย่าน · จำนวนแบรนด์”; Bangkok: “180 รายการในทะเบียนวิจัย · 97 ผ่านเกณฑ์นับของชีต · 83 รอตรวจหรือไม่นับ · รายการซ้ำและส่วนย่อย 53 รายการแสดงไว้ แต่ไม่รวมในยอดพื้นที่”.
- One brand (HarborLand) in Thai on a dark desktop and in English at 393 px: the labels, the colours, the legend title and the first finding count its outlets, and no province at zero has a label.
- One listing left (Kiztopia; Hanuman World; a listing without a province) and two listings left: the finding names the place and states no share.

## Live

- Release 0.1.0 was published on 24 December 2026; the files GitHub Pages served were compared byte for byte with the repository: 107 of 107 the same.
- The live check of release 0.2.0 is written here after it is published.

## Not checked

- Whether each listing is an open shop today (no field visit).
- Whether each brand's mark is its current one (the research register's file is taken as it is).
- Browsers other than Chromium.
- A mall's campus with the real building tiles: the tile host is not reachable where this release was built, so it was drawn with stand-in buildings in three demos of the kind; the first look at the real ones is on the published page.
- The English names of brands and shops (they stay as their sources write them).
