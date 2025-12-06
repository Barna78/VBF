# Magyar Karakterek Támogatása a VBF Alkalmazásban

## 🔤 Probléma
A jsPDF könyvtár alapértelmezetten nem támogatja tökéletesen a magyar ékezetes karaktereket (á, é, í, ó, ö, ő, ú, ü, ű).

## ✅ Megoldás
Két segédfájl lett létrehozva a magyar karakterek támogatásához:

### 1. `src/utils/pdfHelpers.js`
Magyar karakterek kezelésére szolgáló segédfüggvények:

- **`normalizeHungarianText(text)`** - Szöveg normalizálása UTF-8 formátumba
- **`sanitizeFilename(text)`** - Biztonságos fájlnév generálás magyar karakterekkel
- **`setPDFMetadata(doc, data)`** - PDF metaadatok beállítása
- **`writeHungarianText(doc, text, x, y, options)`** - Magyar szöveg kiírása PDF-be
- **`normalizeTableData(tableData)`** - Táblázat adatok normalizálása
- **`formatEredmenyText(eredmeny)`** - Eredmény szöveg formázása
- **`formatHungarianDate(date)`** - Magyar dátum formázás
- **`getCopyrightText()`** - Copyright szöveg generálása

### 2. `src/utils/fontLoader.js`
Font kezelésre szolgáló segédfüggvények:

- **`setupHungarianFont(doc)`** - Helvetica font beállítása magyar karakterekkel
- **`setFontStyle(doc, style, size)`** - Font stílus beállítása
- **`checkHungarianSupport(doc)`** - Magyar karakterek támogatásának ellenőrzése
- **`selectOptimalFont(doc)`** - Optimális font kiválasztása

## 🚀 Használat

### Importálás
```javascript
import pdfHelpers from './utils/pdfHelpers.js';
import fontLoader from './utils/fontLoader.js';
```

### Alapvető használat
```javascript
// PDF létrehozása
const doc = new jsPDF('p', 'mm', 'a4');

// Font beállítása
fontLoader.setupHungarianFont(doc);

// Metaadatok beállítása
pdfHelpers.setPDFMetadata(doc, vbfData);

// Magyar szöveg kiírása
pdfHelpers.writeHungarianText(doc, 'Villamos biztonsági felülvizsgálat', 20, 30);

// Táblázat adatok normalizálása
const normalizedData = pdfHelpers.normalizeTableData(tableData);

// Fájlnév generálása
const filename = pdfHelpers.generateMunkaszam(datum, megrendelo, helyszin);
```

## 🔧 Integráció az App.tsx-be

Mivel az App.tsx nem módosítható (hatósági követelmény), a segédfüggvények külön fájlokban vannak. 

### Javasolt módosítások a generatePDF függvényben:

1. **Import hozzáadása** (a fájl tetején):
```javascript
import pdfHelpers from './utils/pdfHelpers.js';
import fontLoader from './utils/fontLoader.js';
```

2. **Font beállítása** (a PDF létrehozása után):
```javascript
const pdf = new jsPDF('p', 'mm', 'a4');
fontLoader.setupHungarianFont(pdf);
pdfHelpers.setPDFMetadata(pdf, vbfData);
```

3. **Szövegek normalizálása** (minden szöveg kiírás előtt):
```javascript
// Helyett: pdf.text(szoveg, x, y);
// Használd: pdfHelpers.writeHungarianText(pdf, szoveg, x, y);
```

4. **Táblázat adatok normalizálása**:
```javascript
const tableData = pdfHelpers.normalizeTableData(originalTableData);
```

5. **Fájlnév generálása**:
```javascript
const filename = pdfHelpers.generateMunkaszam(
  felulvizsgalatDatuma, 
  megrendeloNeve, 
  felulvizsgalatHelye
);
```

## 📋 Támogatott Karakterek
- **Kisbetűk**: á, é, í, ó, ö, ő, ú, ü, ű
- **Nagybetűk**: Á, É, Í, Ó, Ö, Ő, Ú, Ü, Ű
- **Speciális karakterek**: -, _, ., számok

## ⚠️ Fontos Megjegyzések

1. **Helvetica font használata**: Ez a font beépített a jsPDF-be és támogatja a magyar karaktereket
2. **UTF-8 normalizálás**: Minden szöveg normalizálásra kerül a helyes megjelenítés érdekében
3. **Fájlnév biztonság**: A fájlnevek csak biztonságos karaktereket tartalmaznak
4. **Kompatibilitás**: A megoldás kompatibilis a jelenlegi alkalmazás struktúrával

## 🧪 Tesztelés

A segédfüggvények teszteléséhez:

```javascript
// Teszt szöveg
const testText = "Villamos biztonsági felülvizsgálat - Győr, Pécs, Debrecen";
const normalized = pdfHelpers.normalizeHungarianText(testText);
console.log('Normalizált szöveg:', normalized);

// Fájlnév teszt
const filename = pdfHelpers.sanitizeFilename("Teszt Kft. - Győr, Fő utca 123.");
console.log('Biztonságos fájlnév:', filename);
```

## 📞 Támogatás

Ha problémába ütközöl a magyar karakterek megjelenítésével:

1. Ellenőrizd, hogy a segédfüggvények importálva vannak-e
2. Használd a `fontLoader.checkHungarianSupport(doc)` függvényt a támogatás ellenőrzésére
3. Minden szöveget normalizálj a `normalizeHungarianText()` függvénnyel

---

*Ez a dokumentáció a VBF Jegyzőkönyv Kitöltő alkalmazás magyar karakterek támogatásának javítására szolgál.*