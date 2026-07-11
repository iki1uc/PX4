# PX4 – Achsen-Einheit (iki1uc)

PX4 ist die 4er-Achse im PX-System.  
Sie verbindet Orbit (PX9) und Fusion (PX12) mit der stationären Achse.

PX4 bildet die NC-Achse:

AH – Q1 – NC – Q2 – HA  
ÄH – Q4 – NC – Q3 – HÄ

PX4 erzeugt:
- 4D-Achse
- Zustand / Winkel / Raum / Zeit
- Stationäre Stabilität
- Achsen-Bindung für PX12

-----------------------------------------
# FUNKTION

PX4(x):
    return {
        zustand: x,
        winkel: x * 4,
        raum: x + 4,
        zeit: x / 4
    }

-----------------------------------------
# SYSTEM-CYCLE

PX3 → PX6 → PX9 → PX12 → PX4 → PX3 …

PX4 ist die Achse nach der Fusion (PX12).

-----------------------------------------
# MODULE

PX3  – Bildung  
PX6  – Supervisor  
PX9  – Orbit  
PX12 – Fusion  
PX4  – Achse  

-----------------------------------------
# STATUS

PX4 ist aktiv, eigenständig und vollständig iki1uc.
