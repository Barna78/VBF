# Roboto Font Integráció - VBF Alkalmazás

## 🎨 Áttekintés
A VBF alkalmazás most már támogatja a Roboto fontokat a jobb tipográfia és magyar karakterek megjelenítése érdekében.

## 📁 Font Fájlok Elhelyezése

### 1. Font fájlok másolása
Másolja a következő font fájlokat a megfelelő helyre:

```
/home/barna/BraunVBFMaster/src/Roboto-Bold.ttf → public/fonts/Roboto-Bold.ttf
/home/barna/BraunVBFMaster/src/Roboto-Regular.ttf → public/fonts/Roboto-Regular.ttf
```

### 2. Könyvtár struktúra
```
public/
├── fonts/
│   ├── Roboto-Regular.ttf
│   └── Roboto-Bold.ttf
├── Braunlogo4.png
└── manifest.json
```

## 🔧 Technikai Implementáció

### Font Betöltés
```javascript
// Automatikus font betöltés az alkalmazás indításakor
useEffect(() => {
  fontLoader.loadFonts().then(() => {
    console.log('Roboto fontok előzetesen betöltve');
  });
}, []);
```

### PDF Generálásban
```javascript
const generatePDF = async () => {
  const doc = new jsPDF();
  
  // Roboto fontok hozzáadása
  await fontLoader.addRobotoFonts(doc);
  
  // Fejléc Roboto Bold fonttal
  pdfHelpers.writeHeaderText(doc, 'VILLAMOS BIZTONSÁGI FELÜLVIZSGÁLAT', 105, 15, 18);
  
  // Szöveg Roboto Regular fonttal
  pdfHelpers.writeBodyText(doc, 'Megrendelő: ' + vbfData.megrendelo, 20, 40, 10);
};
```

## 🎯 Új Funkciók

### 1. Fejléc Szöveg (Bold)
```javascript
pdfHelpers.writeHeaderText(doc, text, x, y, fontSize);
```

### 2. Törzsszöveg (Regular)
```javascript
pdfHelpers.writeBodyText(doc, text, x, y, fontSize, maxWidth);
```

### 3. Automatikus Fallback
Ha a Roboto fontok nem elérhetők, automatikusan Helvetica-ra vált át.

## 📋 Magyar Karakterek Támogatása

### Támogatott karakterek Roboto fonttal:
- **Kisbetűk**: á, é, í, ó, ö, ő, ú, ü, ű
- **Nagybetűk**: Á, É, Í, Ó, Ö, Ő, Ú, Ü, Ű
- **Speciális**: -, _, ., számok, szóközök

### Példa használat:
```javascript
// Magyar szöveg helyes megjelenítése
pdfHelpers.writeBodyText(doc, 'Villamos biztonsági felülvizsgálat - Győr', 20, 50);
pdfHelpers.writeHeaderText(doc, 'JEGYZŐKÖNYV', 105, 20, 16);
```

## 🚀 Előnyök

### 1. Jobb Tipográfia
- Modern, olvasható Roboto font
- Professzionális megjelenés
- Konzisztens karakterköz

### 2. Magyar Karakterek
- Tökéletes ékezetes karakterek megjelenítése
- UTF-8 kompatibilitás
- Hibamentes szövegek

### 3. Teljesítmény
- Előzetes font betöltés
- Gyorsabb PDF generálás
- Automatikus fallback

## ⚠️ Fontos Megjegyzések

### 1. Font Fájlok
- A font fájlokat a `public/fonts/` mappába kell helyezni
- Csak TTF formátum támogatott
- Fájlnevek pontosan egyezzenek: `Roboto-Regular.ttf`, `Roboto-Bold.ttf`

### 2. Böngésző Kompatibilitás
- Modern böngészők támogatják
- Régebbi böngészőkben Helvetica fallback

### 3. Fájlméret
- Font fájlok növelik az alkalmazás méretét
- Első betöltés lassabb lehet
- Utána gyorsabb PDF generálás

## 🧪 Tesztelés

### Font betöltés ellenőrzése:
```javascript
// Konzolban ellenőrizze:
fontLoader.checkHungarianSupport(doc, 'Roboto');
```

### Magyar karakterek tesztelése:
```javascript
const testText = "Villamos biztonsági felülvizsgálat - Győr, Pécs, Debrecen";
pdfHelpers.writeBodyText(doc, testText, 20, 50);
```

## 📞 Hibaelhárítás

### 1. Font nem töltődik be
- Ellenőrizze a fájl elérési utat
- Konzol hibaüzenetek ellenőrzése
- Böngésző cache törlése

### 2. Magyar karakterek hibásak
- Font fájl sérülés ellenőrzése
- UTF-8 kódolás ellenőrzése
- Fallback Helvetica használata

### 3. PDF generálás lassú
- Font előzetes betöltés ellenőrzése
- Hálózati kapcsolat ellenőrzése
- Böngésző teljesítmény optimalizálás

---

*Ez a dokumentáció a Roboto font integráció használatához készült a VBF Jegyzőkönyv Kitöltő alkalmazásban.*