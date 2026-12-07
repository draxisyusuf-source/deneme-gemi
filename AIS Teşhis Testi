#!/usr/bin/env python3
"""
TEŞHİS (Open Waters AIS): İstanbul kıyısı bu kaynakta duyuluyor mu?

AISStream 31 Aralık 2026'da kapanıyor. Bu script, AISStream uyumlu Open Waters
uç noktasını (wss://ais.openwaters.io/v0/stream) aynı İstanbul kutusuyla dinler ve:
  * bölge bölge mesaj / gemi sayısını sayar (teshis.py ile aynı bölgeler),
  * KONTROL olarak Rotterdam'ı da dinler (bağlantı/token çalışıyor mu anlaşılsın),
  * mesajlarda "kaynak/istasyon" alanı varsa dağılımını raporlar
    (kaynak "aisstream" ise veri 31 Aralık'tan sonra kaybolur!),
  * sunucunun gönderdiği ack/hata mesajlarını ve 2 ham örneği rapora ekler.

Ana ajanı ve durum.json'u ETKİLEMEZ. Sonuç SADECE yöneticiye mail atılır.
"""
import asyncio
import json
import os
import time
from collections import Counter
from datetime import datetime

import websockets

import teshis as t   # bölgeler, sayaç, mesaj işleme ve mail gönderme yardımcıları

TOKEN = (os.getenv("OPENWATERS_TOKEN") or "").strip() or None   # yapıştırırken kalan boşluk/satır sonunu temizle
URL = os.getenv("AIS_URL", "wss://ais.openwaters.io/v0/stream")
SURE = int(os.getenv("TESHIS_SURESI", "240"))            # sn
KONTROL = os.getenv("KONTROL", "1") == "1"                # Rotterdam kontrol kutusu
KONTROL_KUTUSU = [[51.80, 3.90], [52.10, 4.60]]
KAYNAK_ALANLARI = ("source", "station", "receiver", "origin", "provider")
STD_UST = {"MessageType", "MetaData", "Message"}
STD_META = {"MMSI", "MMSI_String", "ShipName", "latitude", "longitude", "time_utc"}


def konum(m):
    msg = m.get("Message") or {}
    for tip in ("PositionReport", "StandardClassBPositionReport"):
        p = msg.get(tip)
        if p and p.get("Latitude") is not None and p.get("Longitude") is not None:
            return p["Latitude"], p["Longitude"]
    return None


def kontrolde_mi(lat, lon):
    (a, b), (c, d) = KONTROL_KUTUSU
    return min(a, c) <= lat <= max(a, c) and min(b, d) <= lon <= max(b, d)


def yeni_durum():
    return {
        "sayac": t.yeni_sayac(), "gemiler": {}, "kontrol": {"mesaj": 0, "gemi": set()},
        "toplam": 0, "sunucu": [], "ornek": [], "kaynak": Counter(),
        "ek_ust": set(), "ek_meta": set(), "hata": None,
    }


def isle_ow(ham, m, s):
    """Tek bir çözülmüş mesajı duruma işler. Hata döndüren mesajda s['hata'] set eder."""
    if "MessageType" not in m:                       # ack / heartbeat / hata vb.
        if len(s["sunucu"]) < 6:
            s["sunucu"].append(ham[:300])
        if "error" in m or "Error" in m:
            s["hata"] = str(m.get("error") or m.get("Error"))
        return
    s["toplam"] += 1
    if len(s["ornek"]) < 2:
        s["ornek"].append(ham[:500])
    s["ek_ust"] |= set(m.keys()) - STD_UST
    meta = m.get("MetaData") or {}
    s["ek_meta"] |= set(meta.keys()) - STD_META
    for kap in (m, meta):
        for k, v in kap.items():
            if k.lower() in KAYNAK_ALANLARI and not isinstance(v, (dict, list)):
                s["kaynak"][f"{k}={v}"] += 1
    k = konum(m)
    if k and KONTROL and kontrolde_mi(*k):
        mmsi = str(meta.get("MMSI") or "")
        s["kontrol"]["mesaj"] += 1
        if mmsi:
            s["kontrol"]["gemi"].add(mmsi)
        return
    t.isle(m, s["sayac"], s["gemiler"])


async def dinle():
    s = yeni_durum()
    if not TOKEN:
        s["hata"] = "OPENWATERS_TOKEN tanımlı değil (openwaters.io/ais/token adresinden ücretsiz alınır)."
        return s
    kutular = [t.TEST_KUTUSU] + ([KONTROL_KUTUSU] if KONTROL else [])
    abone = {"APIKey": TOKEN, "BoundingBoxes": kutular,
             "FilterMessageTypes": ["PositionReport", "StandardClassBPositionReport",
                                    "ShipStaticData"]}
    bitis = time.time() + SURE
    while time.time() < bitis and s["hata"] is None:
        try:
            async with websockets.connect(URL, open_timeout=30) as ws:
                await ws.send(json.dumps(abone))
                print(f"[TEŞHİS-OW] Bağlandı ({URL}), {SURE} sn dinleniyor...")
                while True:
                    kalan = bitis - time.time()
                    if kalan <= 0:
                        return s
                    try:
                        ham = await asyncio.wait_for(ws.recv(), timeout=kalan)
                    except asyncio.TimeoutError:
                        return s
                    try:
                        m = json.loads(ham)
                    except Exception:
                        continue
                    if isinstance(ham, bytes):
                        ham = ham.decode("utf-8", "replace")
                    isle_ow(ham, m, s)
                    if s["hata"]:
                        return s
        except Exception as e:
            print(f"[TEŞHİS-OW] Bağlantı sorunu: {e}")
            await asyncio.sleep(5)
    return s


def rapor(s):
    simdi = datetime.now(t.TR).strftime("%d.%m.%Y %H:%M")
    r = [f"OPEN WATERS TEŞHİS RAPORU - {simdi} (TR)",
         f"Adres: {URL}",
         f"Dinleme: {SURE} sn | İstanbul kutusu: enlem 40.85-41.50, boylam 28.40-29.40"
         + (" | Kontrol: Rotterdam" if KONTROL else ""), ""]
    if s["hata"]:
        r += [f"!! Hata: {s['hata']}", ""]
    r.append(f"Toplam gelen AIS mesajı: {s['toplam']}")
    if KONTROL:
        r.append(f"KONTROL (Rotterdam): {s['kontrol']['mesaj']} mesaj | {len(s['kontrol']['gemi'])} gemi")
    r += ["", "İSTANBUL BÖLGE BAZINDA (mesaj | gemi):"]
    ist_mesaj = 0
    for ad in [b[0] for b in t.BOLGELER] + [t.DISI]:
        v = s["sayac"][ad]
        ist_mesaj += v["mesaj"]
        r.append(f"  {ad}: {v['mesaj']} mesaj | {len(v['gemi'])} gemi")

    r += ["", "MESAJ KAYNAĞI (kaynak/istasyon alanları):"]
    if s["kaynak"]:
        for k, n in s["kaynak"].most_common(15):
            r.append(f"  {k}: {n}")
    else:
        r.append("  Mesajlarda kaynak/istasyon alanı bulunamadı.")
    if s["ek_ust"] or s["ek_meta"]:
        r.append(f"  Standart dışı alanlar: üst={sorted(s['ek_ust'])} meta={sorted(s['ek_meta'])}")
    if s["sunucu"]:
        r += ["", "SUNUCUDAN GELEN DİĞER MESAJLAR (ack/hata):"] + [f"  {x}" for x in s["sunucu"]]
    for i, o in enumerate(s["ornek"], 1):
        r += ["", f"HAM ÖRNEK {i}:", f"  {o}"]

    liman = sum(len(s["sayac"][b[0]]["gemi"]) for b in t.BOLGELER[:2])
    aisstream_var = any("aisstream" in k.lower() for k in s["kaynak"])
    r += ["", "YORUM:"]
    if s["hata"]:
        r.append("  Sunucu hata döndürdü. Token'ı ve adresi kontrol edin; kapsama hakkında sonuç çıkmaz.")
    elif s["toplam"] == 0:
        r.append("  Hiç mesaj gelmedi (bağlantı/token sorunu olabilir). Kapsama hakkında sonuç çıkmaz.")
    elif KONTROL and s["kontrol"]["mesaj"] > 0 and ist_mesaj == 0:
        r.append("  Rotterdam'dan veri geliyor ama İSTANBUL bölgesinden hiç mesaj yok:")
        r.append("  bu kaynakta İstanbul kapsaması görünmüyor.")
    elif liman > 0:
        r.append("  Liman çevresinden veri GELİYOR.")
    elif ist_mesaj > 0:
        r.append("  Boğaz/Marmara/kıyıdan veri var ama liman çevresinden gelmiyor.")
    else:
        r.append("  İstanbul bölgesinden mesaj yok (kontrol kutusu kapalıysa kesin sonuç sayılmaz).")
    if ist_mesaj > 0 and aisstream_var:
        r.append("  UYARI: Kaynak etiketlerinde 'aisstream' görünüyor. Bu veri 31 Aralık 2026'dan")
        r.append("  sonra kaybolacak; kalıcı olup olmadığını kaynak dağılımına bakarak değerlendirin.")
    elif ist_mesaj > 0 and not s["kaynak"]:
        r.append("  NOT: Mesaj kaynağı belirtilmediği için verinin AISStream'den gelip gelmediği anlaşılamıyor.")
    return "\n".join(r)


def main():
    s = asyncio.run(dinle())
    metin = rapor(s)
    print(metin)
    t.mail_gonder("[TEŞHİS] Open Waters kapsama testi", metin)


if __name__ == "__main__":
    main()
