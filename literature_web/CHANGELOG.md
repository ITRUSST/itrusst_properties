# Changelog

Database versions follow `MAJOR.MINOR.PATCH` (rules from 0.2.3; earlier versions bumped MINOR for additions and PATCH for value corrections):

- **MAJOR**: changes that break downstream readers (removing or renaming columns, vocabulary terms or units); applied only after the first stable release (1.0.0). Before 1.0.0, such changes bump MINOR and are flagged in the entry.
- **MINOR**: changes to existing values, bounds or row status, and renamed or removed columns, rows, vocabulary terms or units
- **PATCH**: additions that leave every existing value and name unchanged (new columns, files, rows, references or vocabulary terms), and corrections to citations, tags or notes
- **Pre-release label** (`X.Y.Z-alpha`, `-beta`): data still being checked; values and bounds may change before `X.Y.Z`

Each release bumps `data/meta.json` and `version`/`date-released` in `CITATION.cff` (repository root), replaces `data/bounds.csv` and `data/setups.csv` with its own bounds and setups (earlier versions are in the git tags and selectable on the site), adds an entry here and is tagged `vX.Y.Z` in git.

## 0.2.3 — 2026-12-22

No value or bound changed; values are identical to 0.2.2.

- Notes in `bounds.csv` shortened; citations moved to `ref`.
- New column `ref` in `bounds.csv`: the `references.csv` key(s) of the source(s) of each value (`;`-separated); for rows with an `id`, the ref of that row. The reference benchmarks now cite their origin: skull and brain sound speed, density and attenuation follow Aubry et al. (2022, Table I; skull: mean of cortical and trabecular bone); the thermal references cite the included studies they are computed from, and their notes list the rows. Empty only for brain absorption HIGH (physical limit).
- New reference: Aubry et al. (2022).
- New file `setups.csv`: the bound each tissue property takes in the combined setups Temp-H/Temp-L (columns `temp_h`, `temp_l`) and Trans-H/Trans-L (`trans_h`, `trans_l`) of the manuscript; `n/a` where a Trans setup does not specify a property, as used in the simulations (PRESTUS_itrusst `data/tissue_setups.csv`).
- `validate.py` checks the `ref` keys and `setups.csv`; release bundles, version snapshots and the site's bounds export include them.

## 0.2.2 — 2026-12-02

- Brain absorption bounds now given as a fraction of brain attenuation, as in Table 1 of the paper: LOW 0.29, reference 0.77, HIGH 1.00. The fraction is applied to whichever brain attenuation is simulated, so absorption never exceeds attenuation. Earlier versions (0.1.0–0.2.1) list the same bounds in dB/cm at 0.5 MHz (0.045, 0.231, 0.492); those values are the fractions applied to particular attenuation levels and give absorption above attenuation when combined one at a time with other attenuation values (for example HIGH 0.492 with the reference attenuation 0.30). Use 0.2.2 or later for brain absorption. The fraction bounds cite no defining row (`id` empty), since no measurement is a fraction; their notes name the rows they are derived from.
- `bounds.csv` now holds only the current version; earlier versions are in the git tags (for example `git show v0.2.1:literature_web/data/bounds.csv`) and on the site's version switcher.
- New column `unit` in `bounds.csv`: the property unit, or `fraction` (a fraction of the attenuation of the same tissue at the same frequency).
- Property `absorption_coefficient` renamed `absorption` in `bounds.csv`, since its value is a coefficient (dB/cm, skull) or a fraction (brain); `measurements.csv` keeps `absorption_coefficient` for the measured coefficients.
- Skull absorption stays in dB/cm: its HIGH (4.02) equals the skull attenuation LOW, so every combination is feasible.
- Site: fraction bounds are shown as percentages of attenuation and not drawn on the dB/cm axis; downloaded bounds include the unit.

## 0.2.1 — 2026-12-01

Hotfix: skull perfusion reference corrected from 20 to 19 mL/min/kg. The stated basis, the mean of cortical bone (0) and cancellous bone (38.4 mL/min/kg; Kubo et al., 2001, adults aged 55 years or younger), gives 19.2; v0.2.0 kept the v0.1.0 value of 20. No other value, bound or row changed.

## 0.2.0 — 2026-12-01

Inclusion rules made explicit and applied to all properties; corresponds to the revised Supplementary Table S1 and Table 1 of Kosciessa et al. (in preparation). The simulations of the article still use the 0.1.0 bounds until they are rerun.

Rules: (1) each row is one measurement, printed in the source or derived by a stated unit or frequency conversion, cited to the study that made it (`ref`) with any compilation as route (`via`); a range-only source enters the bound with its midpoint; each study enters once per tissue and site, with its adult mean, recomputed from the printed adult values (n stated) where the printed mean includes excluded samples, and where a study reports several methods, with time of flight (transit time), as used by the other included studies; (2) species and tissue must be stated, and perfusion values come from healthy adults aged ≤ 55 years; (3) bounds come from the closest data with at least two independent studies: adult human skull or brain, then other human bone, then non-human tissue; (4) compilation averages, duplicates, interpolated or formula-based values, estimates, untraceable values, and preliminary reports superseded by the same group's full study are excluded; further exclusions (for example air-dried samples, or perfusion of predominantly cancellous, marrow-rich sites) are annotated per row in `reason` and `notes`; (5) physical limits set a bound where no measurement does. Preparation, temperature and method are not criteria. One named exception: the brain attenuation of Lyons & Parker (1988; cow) sets LOW because it pairs with their absorption values.

- Skull density: non-skull bone excluded; layer values of Fry & Barger (1978) and Webb et al. (2021) added. Bounds 1080–1991 → 1711–1914 kg/m³.
- Skull sound speed: Webb et al. (2018) diploë and table means added (figure readout); Fry & Barger (1978) diploë: transit time (2240) used and phase speed (2190) excluded for the same specimen; both Fry & Barger full-skull averages excluded because they include an infant skull, and replaced by the mean of the printed adult values (transit time, n = 6). Bounds 2190–2871 → 2240–2903 m/s.
- Skull perfusion: Lahtinen et al. (1979), a preliminary report on 8 subjects, superseded by the same group's full study (Lahtinen et al., 1981; 45 adults); both listed but not used for bounds, as the greater trochanter is predominantly cancellous and marrow-rich, while skull is mostly cortical. HIGH 115 → 40 mL/min/kg (whole skeleton; Wootton et al., 1976).
- Skull attenuation: model-calibrated effective attenuation of Dadgar-Kiani et al. (2026) excluded (model-derived, not a measurement). Bounds unchanged.
- Skull thermal conductivity: McIntosh & Anderson (2010) femur values replaced by the printed values of Biyikli et al. (1986, fresh femora); Collins et al. (2004) values replaced by their source (Graf & Stein, 1957); rib (Bowman, 1981) and fresh cancellous bone (Bowman et al., 1979) added; dehydrated samples and non-human samples (proxy not needed) listed as excluded. Bounds 0.30–0.36 → 0.30–0.435 W/m/K.
- Skull specific heat: Henschel (1943) excluded (species and site not stated) with its two duplicates; McIntosh & Anderson (2010) femur values replaced by the printed values of Biyikli et al. (1986); human bone holds one study, so non-human bone (Morley, 1986; Lehmann & Johnson, 1958; Clattenburg et al., 1975) is added (non-human). Bounds 826–2524 → 1330–2200 J/kg/K.
- Skull perfusion: Collins et al. (2004) values excluded (not traceable); human bone perfusion measurements added (Kubo et al., 2001; Lahtinen et al., 1979; Wootton et al., 1976). Bounds 0–30 → 0–115 mL/min/kg. No cranial measurement was found for skull thermal conductivity, specific heat or perfusion.
- Skull sound speed (cont.): Pichardo et al. (2011) value at 0.836 MHz excluded as the same skulls as their 0.27 MHz value, which is closer to 0.5 MHz.
- Skull absorption (named exception: two studies only, one bovine): White et al. (1978) fresh sample 3 kept as LOW (1.05); formalin-stored samples 1 and 2 merged into their mean (1.35). Bounds unchanged (1.05–4.02 dB/cm); reference 1.40 → 1.35 dB/cm (Pinton et al., 2012; human cortical skull bone).
- Brain perfusion: the McIntosh & Anderson (2010) Table 5 ¹³³Xe values cited to their misnumbered Ref. 60 (83.6 and 20.5 mL/100 g/min) excluded as untraceable (not in Wilkinson et al. 1969 or Meyer et al. 1978). HIGH 836 → 782 mL/min/kg.
- Collins et al. (2004) skull values traced: cancellous specific heat 2238 J/kg/K = Tropea & Lee (1992) volumetric heat capacity / 1850 kg/m³; cortical perfusion 1.4 mL/100 g/min = Tropea & Lee (1992) bone perfusion, rounded. Both remain excluded.
- Brain perfusion: Muer et al. (2024) rows changed from the range of the sex-specific means to their n-weighted mean; Zhang et al. (2018) corrected to the mean of the printed group means (50 mL/100 g/min; 61 was not in the paper). Bounds unchanged.
- Perfusion restricted to healthy adults aged ≤ 55 years (individual values where printed, otherwise the study mean age): Kubo et al. (2001) 35 → 38, Wootton et al. (1976) 40 → 43 (skull HIGH), Schreiber et al. (1998) 237/671 → 247/670, Zhang et al. (2018) younger group 519; Parkes et al. (2004) rows set to n-weighted sex means (241, 580, 636). Skull ω 0–40 → 0–43; brain bounds unchanged.
- Thermal references: IT'IS database averages (Baumgartner et al., 2025) replaced by means of the included human data (skull: mean of cortical and cancellous bone, or the median of human bone values where layers are not separated; brain: mean of white and grey matter for κ, mixed grey and white matter for cp, whole-brain median for ω). Skull κ 0.316 → 0.375 W/m/K, cp 1793 → 1950 J/kg/K, ω 20 unchanged; brain κ 0.51 → 0.533 W/m/K, cp 3630 → 3682 J/kg/K (equals the HIGH), ω 559 → 540 mL/min/kg.
- Brain perfusion: McIntosh & Anderson (2010) Ref. 60 values traced to Ingvar et al. (1965): 83.6 is the precentral fast component (one region) and 20.5 the slow component of one subject; both now duplicates. The study means (7 normal young men, ¹³³Xe; grey 79.7, white 20.9 mL/100 g/min, uncorrected for pCO₂) are added. Brain ω HIGH 782 → 797 mL/min/kg.
- Cooper & Trezek (1972) "Brain, Whole" rows (κ 0.527, cp 3682) relabelled as mixed gray/white: the probe was inserted where gray and white matter appeared intermixed.
- Brain absorption: the 0.7 MHz point of Goss et al. (1979) excluded as the same data as their power-law fit. Bounds unchanged.
- Brain sound speed: non-human values and the interpolated 37 °C value excluded. Bounds 1520–1573 → 1532–1573 m/s.
- Brain thermal conductivity and specific heat: McIntosh & Anderson (2010) Table 1 averages replaced by the measurements of Cooper & Trezek (1972); duplicates via Duck (1990) and Collins et al. (2004) excluded; 37 °C values of Valvano et al. (1985) and Bowman (1981) added. Bounds 0.48–0.55 → 0.502–0.565 W/m/K and 3525–3718 → 3598–3682 J/kg/K.
- Brain perfusion: McIntosh & Anderson (2010) averages replaced by the single-study values of their Table 5. Bounds 196–809 → 187–836 mL/min/kg.
- Brain attenuation and absorption: non-human values excluded where human values exist; compilations (Bamber, 1998; ICRU, 1998) excluded. Bounds unchanged.
- Labels of excluded rows clarified (40 rows): compilation averages marked as such; values listed under skull in compilations but measured in other bone (sternum, whole skeleton, femur) relabelled as bone; duplicates name what they duplicate (e.g. one subject or one region of Ingvar et al., 1965; the 0.836 MHz value of Pichardo et al., 2011).
- New columns `site` (skull, other bone, brain, water) and `reason` (exclusion reason; required for excluded rows), with their vocabularies in `schema.json` and checks in `validate.py`. Reason "proxy not needed": a value from other bone or a non-human species, excluded because at least two independent studies of the closer tissue (adult human skull or brain, then other human bone) exist. Bounds are built by filtering on `species` and `site`: human + skull (or brain) first, adding human + other bone, then non-human, until at least two independent studies remain.
- Reference benchmarks unchanged (Aubry et al., 2022; for skull mostly the mean of their cortical and trabecular bone values).
- 17 references added.

## 0.1.0 — 2026-10-30

First release, corresponding to Supplementary Table S1 and Table 1 of Kosciessa et al. (in preparation).

- 143 values and 47 references for skull, brain and water (sound speed, density, attenuation, absorption coefficient, thermal conductivity, specific heat, perfusion), from Supplementary Table S1 and checked against the source papers.
- LOW/HIGH bounds and reference benchmark for skull and brain, and uniform values for water, from Table 1 (the values used in the simulations).
