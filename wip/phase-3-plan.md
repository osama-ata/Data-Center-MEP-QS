# Phase 3 Remaining Plan: Calculators, CI Gates & Reconciliation

Owner: `antigravity` · Status: `staged` · Coordinated with [wip/enrichment-plan.md](enrichment-plan.md)

---

## 1. Reconciling What Already Landed on `main` (`5ae41b4` & `a732191`)

Before promoting items from [wip/enrichment-plan.md](enrichment-plan.md) (`S1`–`S6`), note the anchors and files already committed to `book/`:

1. **Phase 1 (`5ae41b4`)**:
   - Wired `@sec-*`, `@tbl-*`, and `@eq-*` cross-references across `book/intro-commercial-architecture.qmd` and Chapters 1–22.
   - Added `book/glossary.yml` (`86` cited terms, `11` symbols, `6` SI/Imperial conversion rows), `book/glossary-filter.lua` (`at: pre-quarto`), `book/abbreviations-and-units.qmd` (`#tbl-abbreviations`, `#tbl-math-symbols`, `#tbl-unit-conversions`), and `book/glossary.qmd` (`#gls-*`).
2. **Phase 2 (`a732191`)**:
   - Enabled `lof: true` in `book/_quarto.yml` and achieved `86/86` in-prose `.gls` coverage.
   - Added the **5 previously missing chapter `#tbl-*` matrices** (update/enrich these existing IDs during `S1`/`S4` rather than duplicating them):
     - Ch 14: `#tbl-fire-detection-vesda-boq`
     - Ch 15: `#tbl-plumbing-leak-detection-boq`
     - Ch 16: `#tbl-elv-security-cabling-boq`
     - Ch 19: `#tbl-fidic-claims-governance`
     - Ch 22: `#tbl-handover-spares-closeout`
   - Added **4 Mermaid `#fig-*` diagrams** (lines $\le 58$ chars; during `S3`, Ch 2, 7, and 8 can either be retained as Mermaid or replaced in-place under the same `#fig-*` IDs with `schemdraw` blocks):
     - Ch 2: `#fig-ofci-cfci-demarcation`
     - Ch 7: `#fig-fws-cdu-tcs-loop`
     - Ch 8: `#fig-dc-electrical-hierarchy`
     - Ch 20: `#fig-five-level-cx-gates`

---

## 2. Remaining Phase 3 Workstream (Non-Overlapping with `S1`/`S4`/`S5`/`S6`)

To avoid duplicating bibliography (`S1`), prose/market-data enrichment (`S4`–`S6`), and `schemdraw`/`matplotlib` figure tracks (`S2`–`S3`) in [wip/enrichment-plan.md](enrichment-plan.md), this remaining plan covers three distinct technical items:

### 2.1 CI Workflow Hardening (`.github/workflows/deploy.yml`)
Currently `.github/workflows/deploy.yml` only validates `book/_quarto.yml` and `CITATION.cff`, does not install Quarto's headless Chrome shell (needed in CI for PDF/EPUB Mermaid rendering now that `lof: true` and 4 Mermaid figures are live), and does not run the `AGENTS.md` Section 5 source lint or post-render `?@` check.

**Proposed `.github/workflows/deploy.yml` additions** (verified against Quarto `1.11.9` CLI via `quarto install --help`):

```yaml
      - name: Install Chrome Headless Shell for Mermaid PDF/EPUB figures
        run: quarto install chrome-headless-shell --no-prompt

      - name: Validate YAML metadata and glossary schema
        run: |
          ruby -ryaml -e "
            ['book/_quarto.yml', 'CITATION.cff', 'book/glossary.yml'].each do |f|
              YAML.load_file(f)
            end
            puts 'YAML valid!'
          "

      - name: Run AGENTS.md Section 5 source lint
        run: |
          python3 - <<'CHECK'
          import glob, re, sys
          gls = set(re.findall(r"^  - key: (\w+)", open("book/glossary.yml", encoding="utf-8").read(), re.M))
          files = [f for f in glob.glob("book/**/*.qmd", recursive=True) if "/_book/" not in f]
          defs, refs, bad = set(), [], []
          for f in sorted(files):
              code = False
              for i, line in enumerate(open(f, encoding="utf-8"), 1):
                  loc = f"{f}:{i}"
                  if line.startswith("`" * 3):
                      code = not code; continue
                  defs.update(re.findall(r"\{#((?:sec|tbl|eq|fig)-[\w-]+)", line))
                  defs.update(re.findall(r"#\| label: ((?:tbl|fig)-[\w-]+)", line))
                  if code:
                      if not line.startswith("#|") and len(line.rstrip("\n")) > 72:
                          bad.append(f"{loc}: code line > 72 chars")
                      continue
                  refs += [(loc, r) for r in re.findall(r"@((?:sec|tbl|eq|fig)-[\w-]+)", line)]
                  if line.lstrip().startswith("#") and re.search(r"@\w|\]\(|\{\.gls", line):
                      bad.append(f"{loc}: link, cross-ref, or .gls inside a heading")
                  if line.lstrip().startswith(":") and "{.gls" in line:
                      bad.append(f"{loc}: .gls inside a table caption")
                  for m in re.finditer(r"\[([^\]]+)\]\{\.gls(?:\s+key=\"(\w+)\")?\}", line):
                      raw = m.group(2) or m.group(1).lower()
                      k = raw[:-1] if raw not in gls and raw.endswith("s") else raw
                      if k not in gls:
                          bad.append(f"{loc}: unknown glossary key '{raw}'")
                  s = re.sub(r"\$\$.*?\$\$|\$[^$]*\$|`[^`]*`|https?://\S+", "", line)
                  s = re.sub(r"\[[^\]]*@[^\]]*\]|@[\w:-]+|\{[^}]*\}", "", s)
                  for m in re.finditer(r"[a-z)][0-9]{1,2}(?=[.,;:]?(\s|$))", s):
                      bad.append(f"{loc}: possible bare footnote '{m.group()}'")
          bad += [f"{loc}: unknown target @{r}" for loc, r in refs if r not in defs]
          if bad:
              print("\n".join(bad)); sys.exit(1)
          print(f"OK ({len(defs)} labels, {len(refs)} refs, {len(gls)} gls terms)")
          CHECK
```

And immediately after `quarto render book`:

```yaml
      - name: Verify zero unresolved cross-references in HTML output
        run: |
          if grep -rlE '\?@(sec|tbl|eq|fig)-' book/_book --include='*.html'; then
            echo "UNRESOLVED REFS FOUND"; exit 1
          fi
```

---

### 2.2 Three Staged Executable Python Calculators (`wip/chapters/`)
Drafted and verified to $\le 72$ characters per line in both Python source and printed stdout, following the [wip/README.md](README.md) front-matter convention:

1. **[wip/chapters/05-central-chilled-water-plants-heat-rejection/tes-calculator.qmd](chapters/05-central-chilled-water-plants-heat-rejection/tes-calculator.qmd)**
   - Label: `#| label: tbl-tes-ride-through-calculator`
   - Evaluates `#eq-tes-volume` across IT loads ($10\text{–}40\text{ MW}$), ride-through windows ($5\text{–}15\text{ min}$), and chilled-water $\Delta T_{\text{chw}}$ ($6\text{ K}$ vs. $10\text{ K}$) at $\eta_{\text{stratification}} = 0.88$ [@uptime2018tier; @ashrae2021tc99].
2. **[wip/chapters/09-standby-generation-emergency-power/fuel-autonomy-calculator.qmd](chapters/09-standby-generation-emergency-power/fuel-autonomy-calculator.qmd)**
   - Label: `#| label: tbl-generator-fuel-autonomy-calculator`
   - Evaluates net burn volume and gross tank volume (including $10\%$ ullage + suction dead-bottom margin) across $24\text{ h}$, $48\text{ h}$, and $72\text{ h}$ autonomy at $0.26\text{ L/kWh}$ [@iso8528_1; @uptime2018tier; @sbc801_fire].
3. **[wip/chapters/19-variation-governance-change-control-claims/dual-ld-npv-calculator.qmd](chapters/19-variation-governance-change-control-claims/dual-ld-npv-calculator.qmd)**
   - Label: `#| label: tbl-dual-ld-calculator`
   - Evaluates `#eq-dual-liquidated-damages` combining RFS schedule delay LDs and capitalized multi-year $\Delta\text{PUE}$ performance LDs against a $10\%$ contract cap [@fidic2017silver].

*(Per `AGENTS.md` §6.2, `window.DataCenterMEPQS` / WebMCP in `book/_quarto.yml` is left unchanged unless explicitly requested.)*

---

### 2.3 Bibliography Upgrade Coordination (`S1`)
All primary standard replacements researched for our Phase 3 bibliography item (`NFPA 2001`, `NFPA 72`, `NFPA 76`, `ISO 14520-1`, `EN 54-20`, `IEC 61439-2`, `IEC 62271-200`, `IEC 62040-3`, `IEC 62305-1`, `TIA-942-C`, `TIA-607-E`, `SCL Protocol`, `Incoterms 2020`, `ISO 19650-4`, `RICS Cost Prediction`, `RICS WLCA`) are already staged in [wip/sources.bib](sources.bib). When promoting `S1`:
- Also replace any `[REVIEW-SOURCE]` keys (`@ref01_projectassure`, `@ref14_cxplanner`, `@ref15_irecruit_qs`, `@ref28_koenig_5dbim`, `@ref34_scribd_hk1_boq`) inside the 5 Phase 2 `#tbl-*` matrices added in `a732191`.

---

### 2.4 Optional Reference Benchmark BOQ Schedule (Requires File-Tree Approval)
If a complete end-to-end worked BOQ template (e.g., for a reference $20\text{ MW}_{\text{IT}}$ Tier III hybrid air + DTC liquid-cooled facility) is desired after `S6` market-data refresh:
- **Zero-New-File Option**: Add as a closing section inside Chapter 3 (`03-pre-contract-cost-planning-estimating-benchmarking.qmd`).
- **Appendix Option**: Add `appendices: [appendix-reference-boq.qmd]` in `book/_quarto.yml` only after explicit maintainer approval and matching tree updates in `AGENTS.md` Section 4 and `README.md`.
