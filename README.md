# fMRI Brain Dynamics During Flow Experiences

A Python and Google Colab neuroimaging pipeline analyzing whole-brain functional connectivity, network modularity, Default Mode Network (DMN) suppression, and neural efficiency across **Flow**, **Boredom**, and **Frustration** states using the OpenNeuro `ds003358` dataset (*Huskey et al.*).

---

## Dataset Architecture (`ds003358`)

* **Participants:** 35 subjects (`sub-005` onward) completing a within-subject video game paradigm (*Asteroid Impact*) calibrated to three difficulty levels (`boredom`, `flow`, `frustration`).
* **Storage & File Inventory (~41.04 GB):**
  * **140 uncompressed NIfTI volumes (`*_defaced.nii`):** 35 anatomical `T1w` scans and **105 functional `BOLD` time series** (3 runs per participant).
  * **282 JSON sidecars** and **141 BIDS `.tsv` logs** (`participants.tsv`, `*_scans.tsv`, `*_events.tsv`).
* **Task & Event Timing (`*_events.tsv`):**
  * Columns: `onset`, `duration`, `condition_type`.
  * Each functional run starts with a **20.0s pre-task resting baseline**, followed by a **240.0s continuous gameplay block** (`[20s : 260s]`). *(Note: Secondary-task reaction times are not stored inside the BIDS `events.tsv` files.)*

---

## Key Neurobiological Findings

Parcellating functional BOLD scans across **39 canonical regions in the MSDL Functional Brain Atlas** (pilot sample $N = 8$ subjects; 24 runs) reveals distinct network signatures across states:

| Mental State | Network Modularity | Control–Attention Sync | DMN Suppression | Signal Stability |
| :--- | :---: | :---: | :---: | :---: |
| **Boredom** | `0.459` | `0.081` | `-0.260` | `0.369` |
| **Flow** | `0.461` | `0.044` | `-0.196` | `0.351` |
| **Frustration** | `0.473` | `0.118` | `-0.199` | `0.383` |

### 1. Neural Efficiency & Transient Hypofrontality (`Control–Attention Sync`)
Executive control systems (**Frontoparietal** and **Salience** networks) exhibit **~2.7× stronger coupling** with dorsal attention and visual networks during **Frustration (`0.118`)** than during **Flow (`0.044`)**, with **Boredom (`0.081`)** in between. When task challenge matches player skill in Flow, sensorimotor execution operates with streamlined autonomy rather than heavy top-down executive control.

### 2. Quieting Mind-Wandering (`DMN Suppression`)
Defined as $-\text{mean}(\text{FC}_{\text{DMN, Task}})$, the more negative score in **Boredom (`-0.260`)** reflects heightened intrusion of self-referential Default Mode Network activity into task-positive circuits. Transitioning into **Flow (`-0.196`)** reduces DMN–task interference by **~25%**.

### 3. Baseline Trimming & Physiological Arousal Confounds
In un-denoised full-run scans, **Frustration** displays elevated raw modularity (`0.473`) and spectral stability (`0.383`), a known signature of physiological arousal and head motion during high-difficulty gameplay. Slicing the exact `[20s : 260s]` gameplay window and applying high-pass filtering and confound regression across all **35 subjects** isolates pure task-evoked Flow dynamics.

---

## 4-Panel Dashboard Overview

1. **Panel A — Task BOLD Engagement:** Distribution of regional signal dynamics across Boredom, Flow, and Frustration.
<img width="1937" height="1267" alt="download" src="https://github.com/user-attachments/assets/8c4ea212-a8f1-422e-bd2f-970b0c96d9b4" />
2. **Panel B — Standardized Neuro-Dynamical Factors:** Z-scored comparison across Network Modularity, Control–Attention Sync, DMN Suppression, and Signal Stability.
<img width="1937" height="1267" alt="download (1)" src="https://github.com/user-attachments/assets/24326f94-802a-4132-a13f-14081277d46e" />
3. **Panel C — Network Rewiring Heatmap:** Functional connectivity shifts (`Flow − Frustration`) aggregated across canonical MSDL networks (`DMN`, `DorsAttn`, `Frontoparietal`, `Salience`, `Motor`, `Vis`).
<img width="1937" height="1267" alt="download (2)" src="https://github.com/user-attachments/assets/095a6f4f-a5f1-4817-ab8b-87a270b56e68" />
4. **Panel D — 3D Glass Brain Connectome:** Anatomical projection of the top 8% Flow-enhanced functional pathways.
<img width="1937" height="1267" alt="download (3)" src="https://github.com/user-attachments/assets/1a1c2e4a-012c-4c7a-98d2-ea696bb647e3" />

---

## Quickstart (Google Colab)

1. Install neuroimaging dependencies:
   ```bash
   pip install -q nilearn nibabel kagglehub seaborn pandas matplotlib
   ```
2. Download the dataset via `kagglehub`:
   ```python
   import kagglehub
   path = kagglehub.dataset_download("albertozorzetto/fmri-brain-dynamics-during-flow-experiences")
   ```
3. Run the single-cell extraction and visualization pipeline to generate the summary metrics table and 4-panel dashboard.

---

## Dataset Reference

* **OpenNeuro Accession:** `ds003358` — *Brain Dynamics During Flow Experiences* (Huskey et al.)
