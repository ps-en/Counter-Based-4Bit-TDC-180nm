# Counter-Based 4-Bit Time-to-Digital Converter (TDC) — 180nm CMOS

Custom transistor-level schematic, full-custom physical layout, parasitic extraction (`av_extracted`), Assura LVS verification, PVT corner sweep, and 100-point Monte Carlo yield analysis of a **Counter-Based 4-Bit TDC** in **180nm CMOS (`gpdk180`)** using **Cadence Virtuoso IC6.1.4**, **Assura 4.1**, and **Spectre / ADE XL**.

---

## Design Blocks (`virtuoso_lib/`)

- **`tdc`**: Top-level 4-bit counter-based TDC (schematic, symbol, layout, `av_extracted`, Assura LVS clean)
- **`counter`**: 4-bit synchronous/ripple counter stage (schematic, symbol)
- **`dff_transmission`**: Transmission-gate D Flip-Flop (schematic, symbol, layout, Assura LVS clean)
- **`and3`**: 3-input AND gate (schematic, symbol, layout, Assura LVS clean)
- **Testbenches**: `tb_tdc` (Spectre + ADE XL), `tb_dff_transmission`, `tb_and3`

---

## Verification & Simulation Results

| Verification Check | Result | Source |
| :--- | :--- | :--- |
| **Assura LVS (`tdc`)** | **Schematic and Layout Match** | `virtuoso_lib/tdc/tdc.lvsdb/status` |
| **Assura LVS (`dff_transmission`)** | **Schematic and Layout Match** | `virtuoso_lib/dff_transmission/dff_tran.lvsdb/status` |
| **Assura LVS (`and3`)** | **Schematic and Layout Match** | `virtuoso_lib/and3/and3.lvsdb/status` |
| **PVT Corner Sweep** | 45 corners (`FF/FS/SF/SS/stat` × `-40°C / 27°C / 125°C` × `1.62V / 1.8V / 1.98V`) | `results/Interactive.7.csv` |
| **Monte Carlo Yield** | **100% Yield (`100 passed / 100 pts`)** on `Final_Count = 8` (`sigma = 18.49e-6`) | `results/MonteCarlo.3.csv` |
| **DNL Characterization** | Differential Non-Linearity sweep CSV | `results/dnl.csv` |

---

## Layout, Schematics & Simulation Results

### Full-Custom 4-Bit TDC Layout (`180nm gpdk180`)
![4-Bit TDC Layout](images/tdc_layout.png)

### Top-Level TDC Schematic
![4-Bit TDC Schematic](images/tdc_schematic.png)

### Transient Simulation & Quantization Curve
![TDC Transient Waveform](images/tdc_transient_waveform.png)
![TDC Quantisation Curve](images/tdc_quantisation.png)

### 100-Point Monte Carlo Power Histograms
![TDC Monte Carlo Power Histograms](images/tdc_monte_carlo_power.png)

---

## Repository Structure

```text
├── virtuoso_lib/               # Cadence Virtuoso OA library (schematics, layouts, av_extracted, LVS, ADE XL states)
├── results/
│   ├── MonteCarlo.3.csv        # 100-point Monte Carlo yield summary (100% pass)
│   ├── Interactive.7.csv       # 45-corner PVT simulation summary
│   └── dnl.csv                 # DNL measurement data
└── docs/
    ├── 4_Bit_TDC_180nm_Report.pdf
    └── 4_Bit_TDC_180nm_Report.docx
```

> **Note:** Foundry `gpdk180` PDK files and raw Spectre transient `psf`/`.rdb` databases are excluded to keep the repository lightweight and portable.
