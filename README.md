# MicroscopyHackathonProblem2026_UCMerced
# Raw C-AFM Data (IBW): Machine Learning for Microscopy Hackathon 3

This folder contains the raw conductive atomic force microscopy (C-AFM) data for the challenge **Defect-Induced Electronic States in MoS2 Using Conductive Atomic Force Microscopy**. It holds four datasets of defects on MoS2. Each dataset has the raw Igor Binary Wave (`.ibw`) files you will analyze and a set of reference images extracted from those files.

---

## 1. What is in this folder

```
ML-SPM Hackathon 3 (2026)/
├── Set 1/
│   ├── IBW/        # raw .ibw files (use these for the challenge)
│   └── Images/     # reference images from the Current Trace channel (not for analysis)
├── Set 2/
├── Set 3/
└── Set 4/
```

**[TO FILL: replace with the actual folder and file layout.]**

| Item | Description |
|---|---|
| `.ibw` files | Raw instrument data. These are the **input for the challenge**. |
| Reference images | Renderings of the **Current Trace** channel from the raw IBW files, one per scan. They are for quick visual inspection only. They are not the data you should analyze. |

---

## 2. Experiment summary

- **Sample:** Exfoliated flakes from flux-grown MoS2 onto a gold substrate, with atomic-scale defects
- **Technique:** Conductive AFM (C-AFM), contact mode. The local current is mapped at fixed bias.
- **Bias range:** −2.0 V to +2.0 V in 0.1 V steps (**41 bias values**)
- **Repeats:** 2 complete scans per bias voltage (**82 scans per dataset**)
- **Scan pixels:** 256 × 256 px
- **Scan rate / tip:** 15.62 Hz, Conductive Diamond coated AFM probes
- **Bias convention:** **[TO FILL: bias applied to tip or sample, and the sign convention]**

The four datasets are four separate regions or sessions on MoS2 with different defects. **[TO FILL: note any differences in scan size, tip or conditions between datasets.]**

---

## 3. File naming and ordering

**[TO FILL: file naming convention.]** For example:

```
Dataset1_<index>_<bias>V.ibw
```

State clearly:
- Whether each `.ibw` file is **one scan** (all channels, one bias) or **a stack** of many scans.
- How the file name or wave note encodes the bias voltage and the scan number (scan 1 or scan 2 at that bias).
- The order in which the scans were acquired (for example, sweeping −2.0 V → +2.0 V, or interleaved). This affects how drift builds up over the series.

Do not assume the file index is ordered by voltage. Read the bias from the metadata or file name, as described in Section 4.

---

## 4. Structure of the IBW files

IBW is the native binary format of Igor Pro. Asylum Research instruments save each image as a **3D wave** with shape `(rows, columns, channels)`. Each layer is one channel, such as height, current or amplitude. The layer names are stored in the wave's dimension labels. The acquisition settings are stored as text in the **wave note**.

**Channels:** **[TO FILL: list the channels in each file, in layer order.]** For example:

| Layer | Channel | Units |
|---|---|---|
| 0 | Height (Trace) | m |
| 1 | Height (Retrace) | m |
| 2 | Current (Trace) | A |
| 3 | Current (Retrace) | A |

**Things to check in the data:**
- **Trace and retrace** are acquired in opposite scan directions. They can differ because of hysteresis, tip-sample dynamics and lateral offset.
- **Current** is stored in amperes. The values may be small, on the order of pA to nA, and may saturate at the amplifier limit at high bias. **[TO FILL: amplifier gain and saturation level.]**
- **Spatial drift** is present between consecutive scans and across the series. This is intended, and correcting it is part of the challenge.
- **Defect contrast depends on bias.** Some defects may be invisible in the current images at some voltages.
- **Scan size and offset** are in the wave note and the wave scaling. Use them to convert pixels to real-space units.

---

## 5. Reading the files in Python

The [`igor2`](https://pypi.org/project/igor2/) package reads IBW files:

```bash
pip install igor2 numpy matplotlib
```

```python
import numpy as np
import matplotlib.pyplot as plt
from igor2 import binarywave

path = "Dataset_1/IBW/example.ibw"  # [TO FILL: actual file name]
ibw = binarywave.load(path)
wave = ibw["wave"]

data = wave["wData"]                 # shape: (rows, cols, channels)
note = wave["note"].decode("latin-1")   # acquisition metadata as text
labels = wave["labels"]              # dimension labels (channel names are in the layer labels)

print(data.shape)
print(labels)
print(note[:500])

# Example: show one channel (verify the index against the labels first)
current_trace = data[:, :, 2]        # [TO FILL: Current Trace layer index]
plt.imshow(current_trace, cmap="inferno")
plt.colorbar(label="Current (A)")
plt.show()
```

Notes:
- Wave note keys vary by instrument and software version. Print the note first. The bias voltage, scan size, scan rate and setpoint are usually stored there as `Key: Value` lines.
- Some Igor versions return the axes in a different order. Check `data.shape` against the pixel count in the wave note before you rely on an axis order.
- Igor tools (Igor Pro, Gwyddion, SPIEPy and similar) can also open IBW files.

---

## 6. Reference images

The images in each `Images/` folder were exported from the **Current Trace** channel of the raw IBW files. They are provided so you can quickly check that your own IBW reading gives the same contrast. Their color scale and orientation are for display and may not match the raw data exactly, so use the IBW data itself for all quantitative work. **[TO FILL: naming of images and whether they use a fixed or auto color scale.]**

---

## 7. How this data relates to the challenge

The challenge is to build a machine learning framework that, for each dataset and with no prior knowledge of defect locations or characteristic voltages:

1. Corrects spatial drift between consecutive images.
2. Detects and tracks individual defects across the full voltage range, including voltages where defect contrast is indistinguishable from the surrounding surface.
3. Generates I-V and dI/dV-V curves for individual defects, and compares them with the surrounding surface.
4. Classifies defects from their topography image and I-V and dI/dV-V curves.
5. Determines the voltage ranges associated with mid-gap states.
6. Is general enough to apply to other semiconducting materials and other bias-dependent scanning probe microscopy datasets.

Because each bias is scanned twice, you can use the repeat scans to estimate noise and reproducibility.

---

## 8. Contact

Kevin Sutherland, Ph.D. :: ksutherland6@ucmerced.edu


If you find anything unclear or inconsistent in the data, please report it so we can fix it.
