# Autótípus felismerő modell

**Szabó Adrián Csaba (BZ8PAM)**

A program egy feltöltött kép alapján megpróbálja felismerni (kisebb-nagyobb sikerrel), hogy a három megadott autótípus (**SUV**, **sedan**, **sport**) közül melyikre hasonlít a legjobban. A modell **YOLOv8** (Ultralytics) alapú, az adathalmaz **Roboflow**-ban készült, a felhasználói felület pedig **Streamlit**-tel.

Részletes leírás: [Dokumentacio_Szabo_Adrian_Csaba.pdf](Dokumentacio_Szabo_Adrian_Csaba.pdf)

## Mappaszerkezet

| Fájl / mappa | Tartalom |
|---|---|
| `beadando.py` | A Streamlit felület: képfeltöltés és predikció |
| `betanitas.py` | A modell betanítása YOLOv8-cal |
| `yolov8n.pt` | Az előtanított YOLOv8n alapmodell, ebből indul a tanítás |
| `Car_types_Yolo/` | A Roboflow-ból exportált adathalmaz (`train`, `valid`, `test`) és a `data.yaml` |
| `runs/detect/train/` | A tanítás eredménye: a betanított modell (`weights/best.pt`) és a kiértékelő grafikonok |
| `kepek/` | Tesztképek, a fájlnév jelzi az autó típusát (pl. `suv3.jpg`) |
| `Dokumentacio_Szabo_Adrian_Csaba.pdf` | A projekt dokumentációja |
| `beadando.sln`, `beadando.pyproj` | Visual Studio projektfájlok |

## Modell tanítás (YOLO)

A YOLO-hoz az Ultralytics csomag kell, ez parancssorban telepíthető: `pip install ultralytics`

A képek a Roboflow oldalon lettek feltöltve és felcímkézve: minden képen be lett keretezve az autó, és hozzá lett rendelve a megfelelő osztályhoz (pl. az SUV-ok a `suv` osztályba kerültek). Az exportált adatok a `Car_types_Yolo` mappában vannak.

- **Osztályok:** `sedan` (0), `sport` (1), `suv` (2)
- **Képek száma:** 51 tanító, 5 validációs és 2 teszt kép
- **Előfeldolgozás:** automatikus tájolás, átméretezés 640×640-re, fekete-fehér (grayscale)
- **Augmentáció:** minden forrásképből 3 változat készült vízszintes/függőleges tükrözéssel, ±15°-os forgatással és ±25%-os fényerő-változtatással

Minden képhez tartozik egy label (`.txt`) fájl, ami leírja, hogy a bekeretezett objektum melyik osztályba tartozik, hol van a középpontja, és mekkora a szélessége és magassága. Az értékek a kép méretéhez viszonyított arányok (0–1). Például:

```
2 0.50625 0.4682080924855491 0.934375 0.8670520231213873
```

Itt a `2` azt jelenti, hogy az objektum az SUV osztályba tartozik. A következő két szám a középpont x és y koordinátája (a kép szélességéhez, illetve magasságához viszonyítva). Az utolsó kettő szerint az objektum szélessége a kép szélességének 93%-a, a magassága pedig a kép magasságának 87%-a.

A modellt a `betanitas.py` tanítja be a YOLOv8 segítségével:

```python
from ultralytics import YOLO

# Modell betöltése
model = YOLO('yolov8n.pt')

# Tanítás
model.train(data='./Car_types_Yolo/data.yaml', epochs=50, imgsz=640)
```

A `data.yaml` fájlban vannak a tanításhoz szükséges adatok (mappák, osztályok) és a Roboflow projekt linkje.

## Felhasználói felület (Streamlit)

A felülethez a Streamlit csomag kell: `pip install streamlit`

A `beadando.py` betölti a tanítás során létrejött modellt (`runs/detect/train/weights/best.pt`), majd felépíti a felületet: megjelenik egy cím, egy képfeltöltő mező és egy üzenetet megjelenítő rész. A mező csak `.jpg`, `.png` és `.jpeg` képeket fogad el. A feltöltött kép `.jpg`-vé konvertálódik, mert e nélkül nem minden kép feltöltése volt sikeres. Ezután a program megjeleníti a képet, elvégzi a predikciót, és kiírja, hogy szerinte melyik típusra hasonlít a leginkább, és milyen bizonyossággal.

## Tesztelés

A program parancssorból indítható:

```
streamlit run beadando.py
```

Ezután az alkalmazás megnyílik az alapértelmezett böngészőben. Ha a feltöltött képen hasonlóságot talál, alá kiírja az osztályt és a bizonyosságot (0–1 között), például:

```
Osztály: sport, Bizonyosság: 0.96
```

Ha a kép egyik típusra sem hasonlít, nem ír ki semmit.

## Használati útmutató

1. Töltsd le a projektet (a zöld **Code** gomb, majd **Download ZIP**), csomagold ki, és nyisd meg, pl. Visual Studio-ban (`beadando.sln`).

2. Telepíts egy Python verziót (pl. 3.10), majd parancssorban (cmd) telepítsd a következő csomagokat:

   ```
   pip install ultralytics
   pip install streamlit
   ```

   Ha a `pip` parancs nem működik, ez a forma általában segít: `py -m pip install ultralytics streamlit`

3. A `%appdata%` (Roaming) mappában az `Ultralytics` mappán belül a `settings.json` fájlból ki kell törölni a `\\datasets` részt, hogy a végén ennyi maradjon:

   ```
   "datasets_dir": "<a projekt elérési útja>\\Car_types_Yolo",
   ```

   Az elérési út eleje minden esetben más, attól függ, hova mentetted a projektet.

4. Futtasd le a `betanitas.py` fájlt. Ez eltarthat néhány percig. Amint végzett, futtasd le a `beadando.py` fájlt is.

5. Ezután a parancssorba írd be a következő parancsot:

   ```
   streamlit run beadando.py
   ```

   Fontos, hogy a projekt mappájában legyél, amikor beírod, különben nem fogja megtalálni a fájlt.

6. Megjelenik a weboldal, ahol egy kép feltöltésével már tesztelhető a program. A `kepek` mappában előre letöltött képek vannak, a fájlnév jelzi az autó típusát, ezekkel is kipróbálható a program működése.

   Ameddig a parancssori ablak nyitva van, addig fut a weboldal is. Ha bezárod, a weboldal már nem lesz elérhető, és újra el kell indítani.

**Ha probléma merül fel a kép megjelenítésénél**, vagy figyelmeztetés jelenik meg, a `beadando.py` 24. sorát kell módosítani. A `use_container_width` a telepített verziótól függően problémát okozhat, ilyenkor át kell írni `use_column_width`-re. Ez oda-vissza érvényes, verziótól függően:

```python
st.image(image, caption='Feltöltött kép', use_container_width=True)   # eredeti
st.image(image, caption='Feltöltött kép', use_column_width=True)      # alternatíva
```
