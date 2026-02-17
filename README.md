# NE565 Phase Locked Loop (PLL) Model for LTspice

A custom behavioral SPICE model and symbol for the **NE565 / LM565 Phase Locked Loop IC**.

Since the legacy NE565 is not included in the standard LTspice library, this repository provides a working `.sub` (subcircuit) and `.asy` (symbol) file that mimics the physical **14-pin DIP package**, including the correct pinout and "No Connect" (NC) pins.

## 🚀 Features
* **14-Pin DIP Layout:** Accurately maps pins 1-14, including the 4 NC pins found on the physical chip.
* **Behavioral Model:** Uses math-based blocks (Multipliers, VCOs) instead of transistor-level simulation for faster, more stable performance in LTspice.
* **Plug-and-Play:** No complex library compilation required; just drop the files in your project folder.
* **Error-Free:** Includes internal dummy loads to prevent "Floating Node" errors common in PLL simulations.

## 📂 Files Included
1.  **`NE565.sub`**: The SPICE directive file containing the behavioral logic.
2.  **`NE565.asy`**: The graphical symbol file for the LTspice schematic editor.

## 📥 Installation

### Method 1: Project-Specific (Easiest)
1.  Download `NE565.sub` and `NE565.asy`.
2.  Place both files in the **same folder** as your LTspice project file (`.asc`).
3.  Restart LTspice.

### Method 2: Global Library (Advanced)
1.  Copy `NE565.sub` to your LTspice library subfolder:
    * *Windows:* `Documents\LTspiceXVII\lib\sub`
2.  Copy `NE565.asy` to your symbol folder:
    * *Windows:* `Documents\LTspiceXVII\lib\sym\Misc` (or create a custom folder).

## 🛠 Usage
1.  Open LTspice and start a new schematic.
2.  Click the **Component** button (or press `F2`).
3.  Select the directory where you saved the files (Top Directory dropdown).
4.  Select **NE565** and place it on the schematic.

**Note:** Ensure your SPICE simulation command is set correctly (e.g., `.tran 10m` for a transient analysis).

## 🔌 Pinout Configuration

This model uses the standard 14-pin DIP configuration:

| Pin | Name | Function |
| :--- | :--- | :--- |
| **1** | **V-** | Negative Supply Voltage |
| **2** | **IN** | Signal Input |
| **3** | **IN_REF** | Signal Reference / Bias |
| **4** | **VCO_OUT** | VCO Square Wave Output |
| **5** | **PC_IN** | Phase Comparator VCO Input |
| **6** | **REF** | Reference Voltage Output |
| **7** | **DEMOD** | Demodulated Output / Loop Filter |
| **8** | **RT** | External Timing Resistor |
| **9** | **CT** | External Timing Capacitor |
| **10** | **V+** | Positive Supply Voltage |
| **11-14**| **NC** | No Connect (Internally Floating) |

## ⚠️ Troubleshooting

* **"Unknown subcircuit called in: x1..."**:
    * Ensure `NE565.sub` is in the same folder as your schematic.
    * Check that the symbol attributes are set to `Prefix: X` and `ModelFile: NE565.sub`.
* **"Time step too small"**:
    * PLL simulations can be tricky. Try adding `.options plotwinsize=0` or slightly relaxing tolerances if the simulation stalls.

## 👨‍💻 Author
**Designed by Girisudhan V**

This model was created to facilitate the simulation of legacy PLL circuits in modern SPICE environments.
