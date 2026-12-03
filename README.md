# Autótípus felismerő modell

**Szabó Adrián Csaba (BZ8PAM)**

A program egy feltöltött kép alapján megpróbálja felismerni, hogy a három autótípus közül (**SUV**, **sedan**, **sport**) melyikre hasonlít a legjobban. A modell **YOLOv8** (Ultralytics) alapú, az adathalmaz **Roboflow**-ban készült, a felhasználói felület pedig **Streamlit**-tel.

- Dokumentáció: [Dokumentacio_Szabo_Adrian_Csaba.pdf](Dokumentacio_Szabo_Adrian_Csaba.pdf)
- Bemutató: [output/Autotipus_felismero_bemutato.pptx](output/Autotipus_felismero_bemutato.pptx)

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
| `output/Autotipus_felismero_bemutato.pptx` | A projekt bemutatója |
| `beadando.sln`, `beadando.pyproj` | Visual Studio projektfájlok |

## Használati útmutató

### 1. Telepítés

Szükség van egy Python verzióra (pl. 3.10), majd parancssorban (cmd) telepíteni kell a két csomagot:

```
pip install ultralytics
pip install streamlit
```

Ha a `pip` parancsot nem találja a gép, ez a forma általában működik: `py -m pip install ultralytics streamlit`

A projekt megnyitható Visual Studio-ban is (`beadando.sln`).

### 2. A felület indítása

A betanított modell (`runs/detect/train/weights/best.pt`) benne van a repóban, ezért a felület tanítás nélkül is elindítható. A projekt mappájában add ki ezt a parancsot:

```
streamlit run beadando.py
```

Fontos, hogy a parancsot a projekt mappájában add ki, különben nem találja meg a fájlt. A weboldal az alapértelmezett böngészőben nyílik meg, és addig érhető el, amíg a parancssori ablak nyitva van. Bezárás után újra el kell indítani.

### 3. Tesztelés

A weboldalon egy `.jpg`, `.png` vagy `.jpeg` képet lehet feltölteni. A program megjeleníti a képet, és ha hasonlóságot talál, alá kiírja az osztályt és a bizonyosságot (0–1 között), például:

```
Osztály: sport, Bizonyosság: 0.96
```

Ha a kép egyik típusra sem hasonlít, nem ír ki semmit. A `kepek/` mappában előre letöltött tesztképek vannak, a fájlnevük jelzi az autó típusát.

A feltöltött kép a felismerés előtt `.jpg`-vé konvertálódik, mert e nélkül nem minden kép feltöltése volt sikeres.

### Hibaelhárítás

Ha a kép megjelenítésénél hiba vagy figyelmeztetés jelenik meg, a `beadando.py` 24. sorát kell módosítani. A telepített Streamlit verziójától függ, hogy a `use_container_width` vagy a `use_column_width` paraméter működik, ezért ha az egyik problémát okoz, a másikra kell átírni:

```python
st.image(image, caption='Feltöltött kép', use_container_width=True)   # eredeti
st.image(image, caption='Feltöltött kép', use_column_width=True)      # alternatíva
```

## A modell újratanítása (opcionális)

Erre csak akkor van szükség, ha a modellt újra be szeretnéd tanítani. A felület működéséhez nem kell.

1. A `%appdata%` (Roaming) mappában az `Ultralytics\settings.json` fájlban a `datasets_dir` értékének végéről ki kell törölni a `\\datasets` részt, hogy a végén ennyi maradjon:

   ```
   "datasets_dir": "<a projekt elérési útja>\\Car_types_Yolo",
   ```

   Az elérési út eleje attól függ, hova mentetted a projektet.

2. Futtasd le a `betanitas.py` fájlt. Ez eltarthat néhány percig:

   ```python
   from ultralytics import YOLO

   # Modell betöltése
   model = YOLO('yolov8n.pt')

   # Tanítás
   model.train(data='./Car_types_Yolo/data.yaml', epochs=50, imgsz=640)
   ```

3. Az Ultralytics az új eredményt egy új mappába menti (pl. `runs/detect/train2`). Ilyenkor a `beadando.py`-ban a modell elérési útját is át kell írni az új `best.pt` fájlra.

## Az adathalmaz (Roboflow)

A képek a Roboflow oldalon lettek feltöltve és felcímkézve: minden képen be lett keretezve az autó, és hozzá lett rendelve a megfelelő osztályhoz (pl. az SUV-ok a `suv` osztályba kerültek). Az exportált adatok a `Car_types_Yolo` mappában vannak.

- **Osztályok:** `sedan` (0), `sport` (1), `suv` (2)
- **Képek száma:** 51 tanító, 5 validációs és 2 teszt kép
- **Előfeldolgozás:** automatikus tájolás, átméretezés 640×640-re, fekete-fehér (grayscale)
- **Augmentáció:** minden forrásképből 3 változat készült vízszintes/függőleges tükrözéssel, ±15°-os forgatással és ±25%-os fényerő-változtatással

A `data.yaml` tartalmazza a tanításhoz szükséges adatokat (mappák, osztályok) és a Roboflow projekt linkjét.

Minden képhez tartozik egy label (`.txt`) fájl, ami leírja, hogy a bekeretezett objektum melyik osztályba tartozik, hol van a középpontja, és mekkora a szélessége és magassága. Az értékek a kép méretéhez viszonyított arányok (0–1). Például:

```
2 0.50625 0.4682080924855491 0.934375 0.8670520231213873
```

Itt a `2` azt jelenti, hogy az objektum az SUV osztályba tartozik. A következő két szám a középpont x és y koordinátája (a kép szélességéhez, illetve magasságához viszonyítva). Az utolsó kettő szerint az objektum szélessége a kép szélességének 93%-a, a magassága pedig a kép magasságának 87%-a.

## Tanítási eredmények

A tanítás 50 epochig futott, 640 px-es képmérettel, a `yolov8n.pt` alapmodellből. Az utolsó epoch után a validációs halmazon mért értékek:

| Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|
| 0.81 | 0.99 | 0.995 | 0.953 |

A validációs halmaz csak 5 képből áll, ezért ezek az értékek csak tájékoztató jellegűek. A részletes grafikonok a `runs/detect/train/` mappában vannak:

![Tanítási görbék](runs/detect/train/results.png)

![Konfúziós mátrix](runs/detect/train/confusion_matrix.png)
