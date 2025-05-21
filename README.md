# Spinne Werkstatt – KiCad Projekt

Dies ist ein KiCad-Projekt, das einen vollständigen Schaltplan sowie ein PCB-Layout beinhaltet. Ziel ist es, eine modulare Elektroniklösung zu entwickeln, die verschiedene Komponenten wie Sensoren, Versorgungseinheiten und Mikrocontroller-Anbindungen integriert.

## 🔧 Projektinhalt

| Datei/Ordner                  | Beschreibung                                     |
|------------------------------|--------------------------------------------------|
| `Spinne_Werkstatt.kicad_sch` | Haupt-Schaltplan des Projekts                   |
| `Spinne_Werkstatt.kicad_pcb` | PCB-Layout basierend auf dem Schaltplan         |
| `*.kicad_sch`                | Einzelne Modul-Schaltpläne (UART, USB, etc.)    |
| `gerber/`                    | Produktionsdaten (Gerber-Files)                 |
| `PDF/`                       | Dokumentation als PDF                           |

## 🧩 Modulübersicht

- **power_supply.kicad_sch** – Spannungsversorgung
- **usb_uart.kicad_sch** – USB-zu-Seriell-Wandler
- **gyro_sensor.kicad_sch** – Gyroskopsensor-Modul
- **raspberry.kicad_sch** – Raspberry Pi-Anbindung
- **servo.kicad_sch** – Servo-Steuerung
- **buttons.kicad_sch** – Tastenmodul
- **level_shifter.kicad_sch** – Logik-Pegelwandler

## 📄 Schaltplan-Vorschau

![Schaltplan](PDF/schematic/spinne_schematic.png)

👉 [Vollständige PDF-Version öffnen](PDF/schematic/Spinne_Werkstatt.pdf)

## 🛠 Voraussetzungen

- [KiCad 6+](https://www.kicad.org/) zum Bearbeiten und Exportieren
- Optional: Gerber-Viewer zur Kontrolle der Produktionsdaten

## 🚀 Erste Schritte

1. Projekt öffnen: `Spinne_Werkstatt.kicad_pro`
2. Schaltplan bearbeiten: `Spinne_Werkstatt.kicad_sch`
3. PCB-Layout anpassen: `Spinne_Werkstatt.kicad_pcb`
4. Gerber-Dateien exportieren zur Fertigung

## 📜 Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE). Du darfst es frei verwenden, verändern und weitergeben – auch kommerziell –, solange du die ursprünglichen Urheber nennst.

---

> 📌 Hinweis: Dieses Projekt befindet sich in Entwicklung. Änderungen am Schaltplan oder Layout sind möglich.

