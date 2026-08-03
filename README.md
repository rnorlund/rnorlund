# Roger D. Newman-Norlund

**Cognitive neuroscientist working at the intersection of brain imaging, machine learning, and rehabilitation.** I build clinical ML end to end: segmentation and prediction models, the imaging pipelines that feed them, and the interactive tools that make the results legible to clinicians and researchers.

Research Associate Professor at the University of South Carolina, where I direct the USC **Aging Brain Cohort (ABC) Study** and am a core investigator at the **SC Alzheimer's Disease Research Center**. PhD, Dartmouth (Cognitive Neuroscience); postdoc, Donders Institute.

🌐 **[rnorlund.github.io](https://rnorlund.github.io)** (full portfolio, publications, blog) · 📫 rnorlund@mailbox.sc.edu

---

### 🧠 Medical imaging & neuro-ML

- **Brain-metastasis segmentation: MICCAI BraTS 2025 / 2026 (METS).** nnU-Net autosegmentation pipeline over **1,296 multi-modal MRI cases** (T1, T1c, T2, FLAIR), 4-label tumor sub-regions (NETC / SNFH / ET / RC). Patient-grouped cross-validation to prevent leakage on longitudinal cases; the central challenge is highly multifocal disease (up to ~69 small metastases per case). Challenge-aligned **lesion-wise Dice ≈ 0.73 (enhancing tumor) / 0.77 (tumor core)** on held-out validation. Config-selectable label schemes make the pipeline disease-agnostic (mets + glioma).

- **Longitudinal lesion-expansion prediction in chronic stroke: Aphasia Recovery Cohort (ARC / POLAR)** (OpenNeuro `ds004884`). Built the full analysis: fixed-topology peri-lesional sampling of perfusion (CBF) and naming-task fMRI around each lesion, mixed-effects modeling of subsequent growth across imaging sessions, and a 3D shape-morph viewer of every subject's lesion trajectory over time. *(IRB-restricted cohort; findings in prep, code private.)*

- **End-to-end imaging pipelines and ground-truth labeling.** The hands-on data work most ML pipelines quietly depend on: structural and functional MRI preprocessing (contributor to the `nii_preprocess` pipeline), white-matter-hyperintensity segmentation with TrueNet, brain-age estimation, and automated volBrain volumetrics, with QA across all of it. I **hand-traced the lesion masks for the entire Aphasia Recovery Cohort**, the gold-standard labels that downstream lesion-symptom mapping and prediction models train on.

- **Aging Brain Cohort (ABC, USC): data steward for a large multimodal cohort.** I manage the ABC data repository spanning MRI, behavioral/clinical measures, EEG, and genetics (DNA methylation + SNP), and build the analysis pipelines on top of it: EWAS, Horvath methylation-age clocks, brain-age vs. cognition, PLINK QC and polygenic scores across **570+ participants**.

- **Clinical-NLP aphasia phenotyping: Stroke Outcome Optimization Project (SOOP).** Recover NIHSS aphasia severity directly from acute-stroke clinical narratives: **1,227 admission notes from 1,173 patients**, TF-IDF + regularized logistic regression (one classifier per severity level), patient-grouped 5-fold CV with a formal leakage audit. Cross-validated **ROC-AUC up to 0.86** for severe aphasia, with clinically coherent top features. Turns unstructured EHR text into cohort-scale language phenotypes. *(SNL 2026.)*

- **Aphasia subtyping with LLMs.** Perturb a vision-language model's weights to simulate anterior vs. posterior aphasia subtypes, as a computational model of how language breaks down.

### 🔬 Interactive imaging tools (in the browser, no install)

- **[brainWhiz](https://rnorlund.github.io/brainWhiz/)** 🧠: multi-atlas "exploding-brain" viewer. 16 bundled atlases (JHU, AAL, Harvard-Oxford, …), drag-and-drop NIfTI / GIFTI / tractography, and it builds a cortical surface straight from a T1 with no Python. Publication-ready 3D figures in the browser.
- **[molWhiz](https://rnorlund.github.io/molWhiz/)**: an original in-browser small-molecule visualizer (name to 3D, PDB active sites, color-by-data) sharing brainWhiz's rendering engine.
- **[tessala](https://rnorlund.github.io/tessala/)**: Escher-style tessellation studio (81 isohedral tile types) with an AI-fill workflow.

### 🖥️ Research computing & MLOps

I manage **Axon**, a shared multi-GPU cluster (NVIDIA L40S) that serves LLM training, model inference, and large-scale data processing and storage for labs across USC's Arnold School of Public Health. I also built the Python/Bash toolkit that lets researchers dispatch GPU jobs, auto-select the least-loaded node, and move data straight from their laptops, so the cluster is usable without anyone needing to be a sysadmin.

### ⚙️ ...and I ship production ML products, not just notebooks

To keep the research honest about deployment, I also run a few consumer ML products end to end: a **live iOS app** ([Card Cameo](https://apps.apple.com/us/app/card-cameo/id6771605438)) doing on-device image recognition with Apple Vision, and a nightly **market-signal system** ([mtg-buy-signal](https://github.com/rnorlund/mtg-buy-signal)) validated on a sealed 15-year hold-out, serving real users across three deployed sites. Notebook to App Store, by myself.

### 🧰 Tooling

`Python` · `PyTorch` · `nnU-Net / MONAI` · `Hugging Face / transformers` · `scikit-learn` · `nibabel / FSL / SPM / FreeSurfer` · `nii_preprocess · TrueNet · volBrain` · `polars / pandas / pyarrow` · `Swift + Vision` · `JS / TypeScript / three.js` · `C++` · `Linux · CUDA · multi-GPU · Docker · Cloudflare · Fly.io · Supabase`
