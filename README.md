# Boyan Dong

**AI Product Builder & Biosignal / Bio-AI Researcher**  
Undergraduate in Biomedical Engineering, Chien-Shiung Wu College, Southeast University (Expected 2028)

I build end-to-end AI products—spanning real-time voice agents, Bio-AI micro-SaaS, and local-first research workflows—and conduct reproducible machine learning research on wearable biosignals and computational peptides. My work emphasizes shipping usable prototypes fast, grounding systems in strong baselines, and maintaining auditable evaluation pipelines.

---

## Featured Products & Systems

| Product | What it does | Stack & highlights | Status / Access |
| --- | --- | --- | --- |
| **PeptiX / Upep** | Bio-AI micro-SaaS for functional peptide screening, batch CSV scoring, variant optimization, and modification prediction | **17 deployed models** (13 core activity directions + 4 XGBoost/Ridge→JSON modification predictors); zero-ML-dep pure NumPy+JSON runtime (6 MB); React/TS 5-language web app, Capacitor Android APK, SQLite accounts/quotas/leads, PDF & Excel reports, HTTPS (`Nginx` + `systemd`) | Private / Demo available on request · Companion open repo: [protein-microplastic-binding](https://github.com/boyandong/protein-microplastic-binding) |
| **Earbud (`Walk`)** | Real-time streaming Voice AI companion with live translation, speaking coaching, and free-form dialogue | Node.js WebSocket + Deepgram Nova-3 + Gemini 3.1 Flash Lite + ElevenLabs; barge-in & turn-taking control; native Java Android APK (`Walk-0.7`) with Bluetooth LE/SCO routing; 3-model Chinese ASR benchmark | Private / Demo available on request |
| **Rema** | Local-first AI desktop workbench for scientific data analysis (`read table → minimal clarification → versioned plan editing`) | WebView2 + PyInstaller (**9 Windows preview builds**, v0.2.2–v0.2.10); Windows DPAPI credential encryption; reproducible local SciPy executor; **222 passing regression tests** | Private / Demo available on request |
| **CamRadar** | Automated campus information pipeline, push notification service, and WeChat DDL extraction MVP | Multi-source incremental crawler, 4 `systemd` cloud timers, automated Xiaohongshu content kit, OCR/LLM DDL extraction with consensus checks (**38 tests**), Windows PyQt5 desktop client; **81 Python modules & 36 test files** tracked in Git | Private / Demo available on request |
| **[NameMap](https://github.com/boyandong/metaboanalyst-name-matching)** | Browser workflow automation for repetitive MetaboAnalyst metabolite name verification | Python + Playwright; candidate review, website confirmation, checkpoint recovery, audit exports, and user guide | Public · Open source |
| **[Course Material Review Tool](https://github.com/boyandong/course-material-review-tool)** | Local Windows intake workbench for document QA, privacy checks, and human-in-the-loop review | RapidOCR, `pypdfium2`, conservative PII scanning & redaction previews, cross-pack dedup, pricing drafts, optional DeepSeek API (**36 acceptance tests**) | Public · Open source |

### Interface Previews

<table>
  <tr>
    <td rowspan="2" align="center" width="230">
      <img src="assets/earbud-mobile.png" width="190" alt="Earbud / Walk live streaming Voice AI mobile UI" /><br />
      <sub><b>Earbud (Walk)</b> — Live Voice AI</sub>
    </td>
    <td align="center">
      <img src="assets/peptix-workbench.png" width="540" alt="PeptiX / Upep peptide screening platform home" /><br />
      <sub><b>PeptiX / Upep</b> — Peptide Screening Micro-SaaS</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/rema-plan-card.png" width="540" alt="Rema local-first scientific analysis workbench" /><br />
      <sub><b>Rema</b> — Local-First Scientific Workbench</sub>
    </td>
  </tr>
</table>

---

## Featured Research & Benchmarks

| Project | Focus | Status & Artifacts |
| --- | --- | --- |
| **[CommonPose](https://github.com/boyandong/common-pose)** | Decision consistency when EMG-predicted hand pose replaces measured pose across 6 frozen classifiers (`N = 80`) | First-author manuscript ready (targeting IEEE EMBC 2027); 1.87–4.65 pp median disagreement reduction at 30% retention; **51 API contract tests** & SHA-256 repro pack |
| **[EEG Vigilance Reliability](https://github.com/boyandong/eeg-vigilance-reliability)** | Cross-subject EEG modeling, functional-performance prediction, and test-time adaptation (TTA) stability | National SRTP lead (`202610286155`); **68-subject LOSO** source trunk & **816 RTX 4090 TTA audit units** (105 verifier checks); negative PVT branch archived cleanly |
| **[Protein–Microplastic Binding](https://github.com/boyandong/protein-microplastic-binding)** | Sequence-based peptide–polymer candidate ranking using frozen ESM-2 (35M) and material-conditioned FiLM heads | **2.32M-row PepBD audit** & Hamming≤2 split firewall; held-out Spearman **ρ = 0.7648** (100k split); patent application draft in preparation |
| **[HumanEngine](https://github.com/boyandong/emg-representation-learning)** | Protected residual EMG representation architecture (`H = [S, stopgrad(R)]`) and preregistered stop/go protocols | Active research; 48-recording disjoint-user protocol & V01/V02 Teacher health gates executed; core S/R future-task transfer pending |

---

## Also Explore

- **[EMG–IMU Music Interaction](https://github.com/boyandong/emg-imu-music-interaction)** — 8-channel sEMG + 6-axis IMU acquisition, human-state estimation, and real-time musical feedback (earlier backend archived in [emg-imu-state-estimator](https://github.com/boyandong/emg-imu-state-estimator)).
- **[CoCanvas Validation Prototype](https://github.com/boyandong/campus-team-matching-validation)** — fake-door demand-testing prototype with simulated listings and interaction logging (archived app repo: [campus-team-matching-app](https://github.com/boyandong/campus-team-matching-app)).

---

## How I Work

- **Ship end-to-end systems:** move from ambiguous user or lab friction to deployed web/desktop/mobile prototypes with clear operating boundaries.
- **Evaluate rigorously:** benchmark against simple, strong baselines (e.g., no-EEG, length-only, composition controls) and run disjoint-user / homology-guarded splits.
- **Keep auditable records:** bind artifacts with SHA-256 hashes, preserve negative findings alongside positive results, and test live integrations rather than assuming configs work.
