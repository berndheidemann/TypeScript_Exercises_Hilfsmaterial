# TypeScript Exercises - Hilfsmaterial für alle Übungen

## 📚 Inhaltsverzeichnis

1. [Übung 1: Grundlegende Typisierung](#übung-1-grundlegende-typisierung)
2. [Übung 2: Union Types](#übung-2-union-types)
3. [Übung 3: Type Narrowing](#übung-3-type-narrowing)
4. [Übung 4: Type Predicates](#übung-4-type-predicates)
5. [Übung 5: Utility Types (Partial)](#übung-5-utility-types-partial)
6. [Übung 6: Function Overloads](#übung-6-function-overloads)
7. [Übung 7: Generics](#übung-7-generics)
8. [Übung 8: Intersection Types](#übung-8-intersection-types)
9. [Übung 9: Generic API Response Type](#übung-9-generic-api-response-type)
10. [Übung 10: Promise Wrapper (Promisify)](#übung-10-promise-wrapper-promisify)
11. [Übung 11: Type Declarations (Ambient Modules)](#übung-11-type-declarations-ambient-modules)
12. [Übung 12: Complex Type Declarations](#übung-12-complex-type-declarations)
13. [Übung 13: Module Augmentation](#übung-13-module-augmentation)
14. [Übung 14: Advanced Curried Functions](#übung-14-advanced-curried-functions)
15. [Übung 15: Generic Classes](#übung-15-generic-classes)

---

# Übung 1: Grundlegende Typisierung

## 🎯 Ziel
Definiere ein Interface `User` basierend auf den vorhandenen Daten und verwende es korrekt.

## 💡 Konzepte
- **Interface Definition**: Struktur von Objekten beschreiben
- **Type Annotations**: Typen für Variablen und Parameter festlegen

## 🔍 Hinweise

### 1. Interface Grundlagen
```typescript
// Ein Interface beschreibt die Form eines Objekts
interface BeispielInterface {
    // Hier definierst du Eigenschaften und ihre Typen
    // eigenschaftsName: typ;
}
```

### 2. Datenanalyse
- Schaue dir die vorhandenen User-Objekte genau an
- Welche Eigenschaften haben sie alle gemeinsam?
- Welche TypeScript-Typen passen zu den Werten?

### 3. Denkanstöße
- Was muss anstelle von `unknown` stehen?
- Wie definiert man ein Array von einem bestimmten Typ?
- Wie sagt man TypeScript welche Eigenschaften ein Parameter haben soll?

### 4. Experimentiere
```typescript
// Probiere verschiedene Ansätze:
// 1. Definiere dein Interface
// 2. Ersetze 'unknown' durch deinen Typ
// 3. Schaue was der TypeScript-Compiler sagt
```

## ⚠️ Häufige Fehler
- `unknown` als Typ lassen - ersetze es durch dein Interface!
- Vergessen, das Interface auch zu exportieren
- Tippfehler in Eigenschaftsnamen

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)

---

# Übung 2: Union Types

## 🎯 Ziel
Erstelle einen Typ `Person`, der sowohl `User` als auch `Admin` Objekte repräsentieren kann.

## 💡 Konzepte
- **Union Types**: Ein Typ der mehrere Möglichkeiten zulässt
- **Type Aliases**: Eigene Typnamen definieren

## 🔍 Hinweise

### 1. Union Types Konzept
- Ein Union Type kann **mehrere verschiedene Typen** repräsentieren
- Syntax: Verwende das `|` Symbol zwischen Typen
- Beispiel: `string | number` kann entweder string oder number sein

### 2. Das Problem verstehen
- Du hast bereits `User` und `Admin` Interfaces
- Du brauchst einen Typ der **beide** beschreiben kann
- Schaue dir die `persons` Array-Daten an - was siehst du?

### 3. Schrittweise Lösung
1. **Analysiere**: Welche zwei Typen soll `Person` kombinieren?
2. **Experimentiere**: Was passiert wenn du `Person = User | ???` probierst?
3. **Teste**: Ändere den Array-Typ und schaue was TypeScript sagt
4. **Anpassen**: Die `logPerson` Funktion braucht auch einen neuen Parameter-Typ

### 4. Hinweise
- `export type` nicht vergessen!
- Das `persons` Array enthält gemischte Daten
- Die logPerson Funktion wird **zunächst** Fehler zeigen (das ist normal!)

## ⚠️ Häufige Fehler
- `unknown` nicht durch Union Type ersetzen
- Pipe-Symbol `|` vergessen oder falsch platzieren
- Array-Typ nicht angepasst

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Union Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)

---

# Übung 3: Type Narrowing

## 🎯 Ziel
Nutze Type Narrowing um in der `logPerson` Funktion auf spezifische Eigenschaften zuzugreifen.

## 💡 Konzepte
- **Type Narrowing**: TypeScript helfen zu verstehen welcher Typ gerade verwendet wird
- **Property Existence Checks**: Prüfen ob Eigenschaften existieren
- **`in` Operator**: Elegant prüfen ob Property in Objekt vorhanden ist

## 🔍 Hinweise

### 1. Das Problem verstehen
```typescript
// TypeScript weiß nicht, ob person.role oder person.occupation existiert
if (person.role) {  // ❌ Fehler: Property 'role' existiert nicht auf Person
    // ...
}
```

### 2. Der `in` Operator erklärt
- **Zweck**: Prüfen ob eine Eigenschaft in einem Objekt existiert
- **Syntax**: `'eigenschaftsName' in objekt`
- **Magic**: TypeScript versteht danach welcher Typ es ist!

### 3. Strategische Fragen
- Welche Eigenschaft ist **nur** bei Admin-Objekten vorhanden?
- Welche Eigenschaft ist **nur** bei User-Objekten vorhanden?
- Wie kannst du diese Unterschiede nutzen?

### 4. Schritt-für-Schritt Denken
1. **Identifiziere** die einzigartigen Eigenschaften jedes Typs
2. **Prüfe** mit `in` Operator ob die Eigenschaft existiert
3. **Zugriff** innerhalb des if-Blocks auf die spezifische Eigenschaft
4. **Beide Fälle** abdecken (Admin UND User)

### 5. Debugging-Tipp
- Schaue welche Fehlermeldung TypeScript gibt
- Die Lösung steht oft schon im Fehlertext!

## ⚠️ Häufige Fehler
- Direkter Zugriff ohne Type Guard: `person.role` 
- Vergessen dass beide Branches abgedeckt werden müssen
- Anführungszeichen bei `in` Operator vergessen: `'role'` nicht `role`

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: The `in` operator narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#the-in-operator-narrowing)

---

# Übung 4: Type Predicates

## 🎯 Ziel
Nutze Type Predicates um TypeScript zu helfen, die Typen in den `isAdmin` und `isUser` Funktionen zu verstehen.

## 💡 Konzepte
- **Type Predicates**: Funktionen die TypeScript sagen "dieser Parameter ist von diesem Typ"
- **Discriminated Unions**: Union Types mit gemeinsamer Eigenschaft zur Unterscheidung
- **Type Guards**: Funktionen die zur Laufzeit Typen prüfen

## 🔍 Hinweise

### 1. Type Predicate Syntax
```typescript
// Eine Funktion die TypeScript mitteilt: "parameter ist vom Typ SpecificType"
function isSpecificType(parameter: GeneralType): parameter is SpecificType {
    return /* boolean check */;
}
```

### 2. Discriminated Union verstehen
- Beide Interfaces haben eine `type` Eigenschaft
- Diese hat **unterschiedliche Werte** für User vs Admin
- Das ist dein Schlüssel zur Unterscheidung!

### 3. Type Predicate Magie
- Normale Funktion: `return boolean`
- Type Predicate: `return parameter is SpecificType`
- Der Unterschied: TypeScript **lernt** vom Ergebnis!

### 4. Experimentiere
1. Was ist der `type` Wert für Admin? Für User?
2. Wie prüfst du diese Werte in den Funktionen?
3. Was muss anstelle von `boolean` in der Signatur stehen?

### 4. Warum Type Predicates?
```typescript
// Ohne Type Predicate:
function checkAdmin(person: Person): boolean {
    return person.type === 'admin';
}

if (checkAdmin(person)) {
    person.role;  // ❌ TypeScript weiß immer noch nicht dass person Admin ist
}

// Mit Type Predicate:
function isAdmin(person: Person): person is Admin {
    return person.type === 'admin';
}

if (isAdmin(person)) {
    person.role;  // ✅ TypeScript weiß: person ist Admin
}
```

## ⚠️ Häufige Fehler
- Type Predicate Syntax vergessen: `person is Admin` statt nur `boolean`
- Falsche Prüfung: `person.type === 'user'` für `isAdmin` 
- Return-Statement vergessen

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Using type predicates](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates)

---

# Übung 5: Utility Types (Partial)

## 🎯 Ziel
Modifiziere die `filterUsers` Funktion um nur benötigte Kriterien zu akzeptieren, nicht das komplette User-Objekt.

## 💡 Konzepte
- **Utility Types**: Vorgefertigte TypeScript Typen für häufige Transformationen
- **Partial<T>**: Macht alle Eigenschaften eines Typs optional
- **Exclude<T, K>**: Entfernt bestimmte Eigenschaften aus einem Typ (Bonus)

## 🔍 Hinweise

### 1. Das Problem verstehen
```typescript
// Aktuell muss ein komplettes User Objekt übergeben werden:
filterUsers(persons, {
    type: 'user',        // Immer erforderlich 
    name: 'Max',         // Immer erforderlich
    age: 23,             // Immer erforderlich  
    occupation: 'xyz'    // Immer erforderlich
});

// Gewünscht: Nur benötigte Kriterien
filterUsers(persons, { age: 23 }); // Nur nach Alter filtern
```

### 2. Partial<T> verstehen
- **Zweck**: Macht alle Eigenschaften eines Typs **optional**
- **Syntax**: `Partial<DeinTyp>`
- **Resultat**: Alle Properties werden zu `eigenschaft?: typ`

### 3. Das Problem lösen
- **Aktuell**: Funktion erwartet komplettes User-Objekt
- **Gewollt**: Nur die Kriterien die tatsächlich gebraucht werden
- **Lösung**: Welcher Utility Type macht Properties optional?

### 4. Implementierung
- Die Logik in der Funktion muss **nicht** geändert werden
- Nur der **Parameter-Typ** muss angepasst werden
- Probiere verschiedene Utility Types aus!

## ⚠️ Häufige Fehler
- `Partial` falsch geschrieben oder vergessen zu importieren
- Den Generic-Parameter vergessen: `Partial<User>` nicht nur `Partial`
- Denken, dass die Implementierung geändert werden muss (tut sie nicht!)

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Utility Types - Partial](https://www.typescriptlang.org/docs/handbook/utility-types.html#partialtype)
- [TypeScript Handbook: Utility Types - Omit](https://www.typescriptlang.org/docs/handbook/utility-types.html#omittype-keys)

---

# Übung 6: Function Overloads

## 🎯 Ziel
Implementiere Function Overloads für `filterPersons` um verschiedene Rückgabetypen je nach `personType` zu haben.

## 💡 Konzepte
- **Function Overloads**: Mehrere Typsignaturen für eine Funktion
- **Conditional Return Types**: Rückgabetyp abhängig von Parametern
- **Generic Constraints**: Einschränkung von Generic-Typen

## 🔍 Hinweise

### 1. Function Overload Syntax
```typescript
// Mehrere Signaturen definieren:
function meineFunktion(param: 'typeA'): TypeA[];
function meineFunktion(param: 'typeB'): TypeB[];
// Implementierung (breiteste Signatur):
function meineFunktion(param: string): (TypeA | TypeB)[] {
    // Implementierung hier
}
```

### 2. Deine Aufgabe
- **Ziel**: Verschiedene Rückgabetypen je nach `personType`
- **Problem**: `filterPersons('user', ...)` soll `User[]` zurückgeben
- **Problem**: `filterPersons('admin', ...)` soll `Admin[]` zurückgeben

### 3. Overload Strategie
1. **Erste Signatur**: Was passiert wenn `personType` gleich `'user'` ist?
2. **Zweite Signatur**: Was passiert wenn `personType` gleich `'admin'` ist?
3. **Implementierung**: Muss beide Fälle abdecken können

### 4. Criteria-Typ Überlegung
- Soll `'type'` Eigenschaft in criteria erlaubt sein? (Hinweis: Nein!)
- Welcher Utility Type entfernt Properties?
- Welcher Utility Type macht Properties optional?

## ⚠️ Häufige Fehler
- Overload-Signaturen und Implementierung in falscher Reihenfolge
- `any` oder `unknown` in der Implementierung, aber spezifische Typen in Overloads erwarten
- Vergessen, dass die Implementierung alle Overloads abdecken muss

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Function Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-overloads)

---

# Übung 7: Generics

## 🎯 Ziel
Implementiere die `swap` Funktion mit Generics um beliebige Typen zu vertauschen.

## 💡 Konzepte
- **Generics**: Funktionen die mit verschiedenen Typen arbeiten können
- **Tuple Types**: Array mit fester Länge und bekannten Typenreihenfolge
- **Generic Function Syntax**: `<T>` und `<T, U>` für mehrere Typen

## 🔍 Hinweise

### 1. Generic Function Syntax
```typescript
// Eine Generic-Funktion mit einem Typ-Parameter
function meineFunktion<T>(param: T): T {
    return param;
}

// Mit mehreren Typ-Parametern
function meineFunktion<T, U>(param1: T, param2: U): [U, T] {
    return [param2, param1];
}
```

### 2. Tuple Konzept
- **Tuple**: Array mit **fester Länge** und **bekannten Typen** an jeder Position
- **Syntax**: `[Typ1, Typ2]` statt `Array<Typ>`
- **Reihenfolge**: Wichtig! `[A, B]` ≠ `[B, A]`

### 3. Generic Denkanstöße
- Die Funktion soll mit **beliebigen** Typen funktionieren
- **Eingabe**: `(wert1: ???, wert2: ???)`
- **Ausgabe**: `[wert2, wert1]` - beachte die **Reihenfolge**!
- **Typsicherheit**: Rückgabe soll exakte Typen behalten

### 4. Experimentiere
1. Was passiert wenn du zwei Generic-Parameter definierst?
2. Welche Reihenfolge haben die Parameter vs. Rückgabe?
3. Teste mit verschiedenen Typen: `swap(123, 'hello')`

## ⚠️ Häufige Fehler
- Generic-Parameter vergessen: `<T, U>`
- Falsche Tuple-Reihenfolge: `[T, U]` statt `[U, T]`
- `any` verwenden statt Generics
- Parameter-Typen nicht als Generic deklarieren

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook: Tuple Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#tuple-types)

---

# Übung 8: Intersection Types

## 🎯 Ziel
Definiere `PowerUser` als Intersection Type, der alle Eigenschaften von `User` und `Admin` kombiniert (außer `type`).

## 💡 Konzepte
- **Intersection Types**: Typen kombinieren mit `&`
- **Utility Types**: `Omit<T, K>` um Eigenschaften auszuschließen
- **Type Composition**: Bestehende Typen wiederverwenden

## 🔍 Hinweise

### 1. Intersection Type Syntax
```typescript
// Kombiniert alle Eigenschaften von TypeA UND TypeB
type CombinedType = TypeA & TypeB;
```

### 2. Das Problem verstehen
```typescript
// User hat: type, name, age, occupation
// Admin hat: type, name, age, role
// PowerUser soll haben: name, age, occupation, role, type: 'powerUser'
```

### 3. Omit Utility Type
```typescript
// Entfernt spezifische Eigenschaften aus einem Typ
type UserWithoutType = Omit<User, 'type'>;
// Resultat: { name: string; age: number; occupation: string; }

type AdminWithoutType = Omit<Admin, 'type'>;  
// Resultat: { name: string; age: number; role: string; }
```

### 4. Kombinationsstrategie
- **Schritt 1**: Entferne `type` von beiden Interfaces
- **Schritt 2**: Kombiniere die bereinigten Versionen
- **Schritt 3**: Füge neuen `type: 'powerUser'` hinzu
- **Operator**: `&` für Intersection, nicht `|` für Union!

### 5. Erwartetes Resultat
PowerUser sollte haben:
- Alle User-Properties (außer type)
- Alle Admin-Properties (außer type)  
- Einen neuen type: 'powerUser'
- **Gemeinsame** Properties (name, age) sind OK!

## ⚠️ Häufige Fehler
- `|` (Union) statt `&` (Intersection) verwenden
- `type` Eigenschaft nicht korrekt setzen oder vergessen
- `Omit` nicht verwenden → `type` Konflikte zwischen User/Admin
- Duplicated properties nicht berücksichtigen (name, age kommen doppelt vor, ist aber OK)

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Intersection Types](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

---

# Übung 9: Generic API Response Type

## 🎯 Ziel
Erstelle einen generischen `ApiResponse<T>` Typ und ersetze die spezifischen Response-Typen.

## 💡 Konzepte
- **Generic Types**: Wiederverwendbare Typen mit Parametern
- **Union Types in Generics**: Success/Error Pattern
- **Type Parameter Substitution**: `T` durch konkrete Typen ersetzen

## 🔍 Hinweise

### 1. Pattern Erkennung
- Schaue dir `AdminsApiResponse` und `UsersApiResponse` an
- Was ist **gleich**? Was ist **unterschiedlich**?
- Der unterschiedliche Teil ist der **Generic-Parameter**!

### 2. Generic Design
- **Erfolg-Fall**: `status: 'success'` + `data: ???`
- **Fehler-Fall**: `status: 'error'` + `error: string`
- **Variable**: Der Typ von `data` ändert sich je nach Anwendung

### 3. Ersetzen, nicht duplizieren
- Definiere **einen** generischen Typ
- **Ersetze** alle spezifischen Response-Typen
- **Lösche** die alten duplizierten Definitionen

## ⚠️ Häufige Fehler
- Generic-Parameter vergessen: `ApiResponse` statt `ApiResponse<T>`
- Union Structure falsch: `&` statt `|` verwenden
- `unknown` nicht durch konkrete Generic-Instanzen ersetzen
- Alte spezifische Typen nicht entfernen

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

---

# Übung 10: Promise Wrapper (Promisify)

## 🎯 Ziel
Implementiere eine `promisify` Funktion die callback-basierte Funktionen in Promise-basierte umwandelt.

## 💡 Konzepte
- **Promise Konstruktor**: `new Promise<T>((resolve, reject) => ...)`
- **Callback Pattern**: `(response: ApiResponse<T>) => void`
- **Generic Functions**: `promisify<T>(...)`
- **Type Extraction**: Datentyp aus ApiResponse extrahieren

## 🔍 Hinweise

### 1. Promise Konstruktor verstehen
- **Syntax**: `new Promise<T>((resolve, reject) => { ... })`
- **resolve**: Rufe auf wenn erfolgreich
- **reject**: Rufe auf bei Fehlern
- **Generic**: `<T>` ist der Typ des resolved values

### 2. Transformation verstehen
**Vorher (Callback)**:
```javascript
requestAdmins((response) => {
  // Handle response...
})
```

**Nachher (Promise)**:
```javascript
const admins = await requestAdmins(); // Direkt die Daten!
```

### 3. Deine Aufgabe
- Wrapper-Funktion die callback-Funktion in Promise umwandelt
- Bei Success: resolve mit **data**, nicht mit ganzer response
- Bei Error: reject mit **Error-Objekt**

## ⚠️ Häufige Fehler
- `response` statt `response.data` resolven
- String statt Error-Objekt rejecten
- Generic-Parameter vergessen oder falsch setzen
- Promise-Konstruktor Syntax falsch verwenden

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [MDN: Promise Constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)

---

# Übung 11: Type Declarations (Ambient Modules)

## 🎯 Ziel
Erstelle Type Declarations für das externe `str-utils` Modul in `declarations/str-utils/index.d.ts`.

## 💡 Konzepte
- **Ambient Module Declarations**: Typen für externe Module definieren
- **Module Augmentation**: Bestehende Module erweitern
- **Type Aliases**: Wiederverwendbare Typ-Namen
- **Function Type Signatures**: Funktionstypen definieren

## 🔍 Hinweise

### 1. Schau dir das externe Modul an
```bash
# Untersuchung der str-utils Library:
# node_modules/str-utils/index.js
# node_modules/str-utils/README.md
```

### 2. Declaration Struktur
- **Datei**: `declarations/str-utils/index.d.ts`
- **Syntax**: `declare module 'modulename' { ... }`
- **Inhalt**: Alle exportierten Funktionen definieren

### 3. Funktionsanalyse
- Schaue welche Funktionen importiert werden
- Alle nehmen `string` und geben `string` zurück
- **Tipp**: Type Alias kann Duplikation reduzieren!

### 4. Validierung
Nach erfolgreicher Definition sollten die Import-Fehler verschwinden!

## ⚠️ Häufige Fehler
- Datei im falschen Pfad erstellen
- `declare module` Syntax vergessen
- Funktionsnamen falsch schreiben (case-sensitive!)
- Export statements vergessen
- Falsche Funktionssignaturen (alle nehmen string und geben string zurück)

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Ambient Modules](https://www.typescriptlang.org/docs/handbook/modules.html#ambient-modules)
- [TypeScript Handbook: Module Resolution](https://www.typescriptlang.org/docs/handbook/module-resolution.html)

---

# Übung 12: Complex Type Declarations

## 🎯 Ziel
Erstelle Type Declarations für das `stats` Modul mit verschiedenen Funktionstypen in `declarations/stats/index.d.ts`.

## 💡 Konzepte
- **Function Overloads in Declarations**: Verschiedene Parameter-Kombinationen
- **Generic Functions in Declarations**: `<T>` Parameter
- **Callback Function Types**: `(a: T, b: T) => number`
- **Optional Parameters**: Funktionen die verschiedene Arität haben

## 🔍 Hinweise

### 1. Untersuchung des stats Moduls
```bash
# Schaue in:
# node_modules/stats/index.js  
# node_modules/stats/README.md
```

### 2. Pattern der stats-Funktionen
```typescript
// Basierend auf der Nutzung im Code können wir ableiten:

// Funktionen die Indizes zurückgeben:
getMaxIndex(array, compareFn) // → number
getMinIndex(array, compareFn) // → number  
getMedianIndex(array, compareFn) // → number

// Funktionen die Elemente zurückgeben:
getMaxElement(array, compareFn) // → T | null
getMinElement(array, compareFn) // → T | null
getMedianElement(array, compareFn) // → T | null

// Funktion für Durchschnittswerte:
getAverageValue(array, extractorFn) // → number
```

### 3. Funktions-Kategorien
**Index-Funktionen** (geben number zurück):
- getMaxIndex, getMinIndex, getMedianIndex

**Element-Funktionen** (geben T | null zurück):
- getMaxElement, getMinElement, getMedianElement

**Spezial-Funktionen**:
- getAverageValue: extractor-Funktion statt comparator

### 4. Parameter-Muster
- **Array**: Immer `T[]` (Generic)
- **Comparator**: `(a: T, b: T) => number`
- **Extractor**: `(item: T) => number`

### 5. Warum `T | null`?
Element-Funktionen können bei leeren Arrays `null` zurückgeben!

## ⚠️ Häufige Fehler
- Generic-Parameter vergessen: `<T>`
- Falsche Rückgabetypen: `T` statt `T | null` für Element-Funktionen
- Comparator-Signatur falsch: `(T, T) → number`
- Extractor-Signatur falsch: `T → number`
- Datei im falschen Pfad

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Ambient Modules](https://www.typescriptlang.org/docs/handbook/modules.html#ambient-modules)
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

---

# Übung 13: Module Augmentation

## 🎯 Ziel
Erweitere das bestehende `date-wizard` Modul um fehlende Typen in `module-augmentations/date-wizard/index.d.ts`.

## 💡 Konzepte
- **Module Augmentation**: Bestehende Module erweitern statt komplett neu definieren
- **Interface Merging**: Interfaces mit gleichem Namen werden kombiniert
- **Namespace Augmentation**: Namespaces erweitern

## 🔍 Hinweise

### 1. Bestehende Deklarationen untersuchen
```typescript
// Schaue in: node_modules/date-wizard/index.d.ts
// Was ist bereits definiert?
// Was fehlt basierend auf den Fehlermeldungen?
```

### 2. Augmentation vs. Neudefinition
- **Nicht**: Komplettes Modul neu schreiben
- **Sondern**: Nur **fehlende** Teile ergänzen
- **Syntax**: `declare module 'date-wizard' { ... }`

### 3. Was fehlt?
- Schaue welche Fehler TypeScript zeigt
- `dateDetails(...).hours` → welche Property fehlt?
- `dateWizard.pad(...)` → welche Funktion fehlt?

### 4. Interface Merging
Interfaces mit gleichem Namen werden **automatisch kombiniert**!

## ⚠️ Häufige Fehler
- Komplette Neudefinition statt Augmentation
- Datei im falschen Pfad erstellen
- Bestehende Eigenschaften duplizieren
- `declare module` Statement vergessen
- Export/Import der Augmentation-Datei vergessen

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Module Augmentation](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#module-augmentation)
- [TypeScript Handbook: Declaration Merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html)

---

# Übung 14: Advanced Curried Functions

## 🎯 Ziel
Erstelle korrekte Typisierung für Curried Functions die flexibel mit 0-N Argumenten umgehen können.

## 💡 Konzepte
- **Curried Functions**: Funktionen die schrittweise Argumente entgegennehmen
- **Function Overloads**: Verschiedene Aufruf-Signaturen
- **Conditional Types**: Typen basierend auf Anzahl der Argumente
- **Rest Parameters**: `...args` Syntax

## 🔍 Hinweise

### 1. Currying Pattern verstehen
```typescript
// 0 Args: Gibt sich selbst zurück
map() === map

// 1 Arg: Gibt Funktion zurück die auf zweites Argument wartet  
const mapWithMapper = map((x) => x * 2);
mapWithMapper([1, 2, 3]) // [2, 4, 6]

// 2 Args: Führt direkt aus
map((x) => x * 2, [1, 2, 3]) // [2, 4, 6]
```

### 2. Overload-Muster verstehen
**0 Argumente**: Gib die Funktion selbst zurück
**1 Argument**: Gib eine neue Funktion zurück (partial application)
**2 Argumente**: Führe sofort aus

### 3. Typisierungs-Herausforderung
- Jede Argumentanzahl = andere Rückgabe
- **Implementation**: Muss alle Overloads abdecken
- **Reihenfolge**: Spezifischste Overloads zuerst!

### 4. Schritt-für-Schritt
1. Analysiere das Verhalten jeder Funktion
2. Definiere Overloads für 0, 1, 2+ Argumente
3. Implementation bleibt unverändert (verwendet `any`)

## ⚠️ Häufige Fehler
- Overload-Reihenfolge: Spezifischste zuerst, Implementation zuletzt
- Generic-Parameter nicht korrekt zwischen Overloads koordiniert
- `typeof functionName` für Selbst-Referenz vergessen
- Implementation Signature zu restriktiv (muss alle Overloads abdecken)
- Return-Types von partial applications falsch

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Function Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-overloads)
- [TypeScript Handbook: Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

---

# Übung 15: Generic Classes

## 🎯 Ziel
Typisiere die `ObjectManipulator` Klasse mit Generics um Type-Safety für beliebige Objekttypen zu gewährleisten.

## 💡 Konzepte
- **Generic Classes**: `class MyClass<T>`
- **Mapped Types**: `{ [K in keyof T]: T[K] }`
- **Conditional Types**: Typen basierend auf Bedingungen
- **Utility Types**: `Omit<T, K>` zum Entfernen von Properties

## 🔍 Hinweise

### 1. Generic Class Syntax
```typescript
export class ObjectManipulator<T extends object> {
    constructor(protected obj: T) {}
    
    // Weitere Methoden...
}
```

### 2. Type-Flow verstehen
```typescript
const manipulator = new ObjectManipulator({ name: "John", age: 30 });
// Typ: ObjectManipulator<{ name: string; age: number }>

const withEmail = manipulator.set("email", "john@example.com");
// Typ: ObjectManipulator<{ name: string; age: number; email: string }>
```

### 3. Methodenlogik
- **set**: Fügt Property hinzu → Rückgabe erweitert T
- **get**: Liest Property → Rückgabe ist Typ der Property
- **delete**: Entfernt Property → Rückgabe ohne diese Property
- **getObject**: Gibt aktuelles Objekt zurück

### 4. Utility Types nutzen
- **Intersection**: `T & { newProp: Type }`
- **Omit**: `Omit<T, 'removedProp'>`
- **keyof**: `keyof T` für existierende Properties

## ⚠️ Häufige Fehler
- Generic-Parameter auf der Klasse vergessen: `<T extends object>`
- Falsche Return-Types: Neue ObjectManipulator-Instanzen zurückgeben
- `keyof T` vs `string` für Key-Parameter verwechseln
- Intersection-Types (`&`) vs Union-Types (`|`) verwechseln
- `Omit` Utility Type nicht verwenden für delete

## 📚 Weiterführende Ressourcen
- [TypeScript Handbook: Generic Classes](https://www.typescriptlang.org/docs/handbook/2/generics.html#generic-classes)
- [TypeScript Handbook: Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [TypeScript Handbook: Mapped Types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html)

---

## 📝 Hinweise zur Nutzung

Dieses Dokument enthält **Hilfestellungen und Hinweise** für alle TypeScript-Übungen. Die Hinweise sind bewusst **nicht als Copy&Paste-Lösungen** konzipiert, sondern sollen zum eigenständigen Denken und Experimentieren anregen.

### 🚀 Empfohlenes Vorgehen:
1. **Lies die Aufgabenstellung** im entsprechenden `index.ts` 
2. **Verstehe das Problem** durch die Fehlermeldungen
3. **Nutze die Hinweise** als Denkanstoß
4. **Experimentiere** mit verschiedenen Ansätzen
5. **Lerne aus Fehlern** - sie sind Teil des Lernprozesses!

### 💡 Lernphilosophie:
- **Verstehen** ist wichtiger als **Kopieren**
- **Experimentieren** führt zu tieferem Verständnis
- **Fehler machen** ist ein natürlicher Teil des Lernens
- **TypeScript-Compiler** ist dein bester Lehrer - höre auf seine Hinweise!

Viel Erfolg beim Lernen! 🎓