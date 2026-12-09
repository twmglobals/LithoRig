# LithoRig

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24984439.svg)](https://doi.org/10.5281/zenodo.24984439)

**Borehole logs drawn to scale, with a description builder and checks before you print.**

![The LithoRig window: project details, strata table, checks and the A4 log preview](https://geomantle.com/img/lr-app.webp)

LithoRig turns drilling records into clean A4 borehole logs. A guided builder writes the soil and rock descriptions, and the program checks the entries, and the wording against the SPT values, before the log goes into a report. It needs no coding and runs offline.

## Download
| Edition | What it includes | Where |
|---|---|---|
| **LithoRig (Free)** v1.0.0 | A4 logs to scale, description builder for soil and rock, three wording standards, checks before printing, phone layout, up to 3 boreholes per project | [Zenodo](https://doi.org/10.5281/zenodo.24984439) · [geomantle.com](https://geomantle.com/lithorig) |
| **LithoRig Pro** v1.0.0 | Everything in Free with unlimited boreholes, plus SPT corrections and a design parameter sheet, cross-section, report tables, AGS 4 and Excel import, AGS 4 export, as a Windows program | [geomantle.com](https://geomantle.com/lithorig#pricing) |

LithoRig Free is a single HTML file: save it, open it in Chrome, Edge or Firefox on a computer or a phone, and start. No installation, no account and no internet connection are needed, and your data never leaves your computer.

You can try the description builder and the wording check in your browser first: [geomantle.com/lithorig#try](https://geomantle.com/lithorig#try).

## What it does
- **Log to scale:** borehole details, strata, samples, SPT blows, core runs and groundwater drawn on A4 at 1:25, 1:50, 1:100 or 1:200, with hatch patterns, reduced levels, an SPT plot and a key; long boreholes continue on further sheets
- **Description builder:** soil type, state, colour, secondary fraction and plasticity, or rock strength, weathering and joint spacing, written in a consistent word order with a provisional group symbol
- **Wording standards:** Indian Standard terms (IS 1892, IS 1498, IS 2131), ASTM terms (D2487, D2488, D1586) or BS / EN ISO terms (BS 5930, EN ISO 14688 and 14689), chosen per project
- **Checks before printing:** gaps and overlaps in strata, depths beyond the final depth, core recovery values that cannot be right, duplicate borehole numbers, and consistency or density terms that disagree with the SPT values of the layer
- **At the rig:** a phone layout with Project, Data and Log views that works with no signal
- **Files:** project files saved on your own computer; tables can be pasted from a spreadsheet

![A LithoRig borehole log sheet](https://geomantle.com/img/lr-log.webp)

## How to use
1. Download LithoRig from Zenodo or geomantle.com, save LithoRig_Free_v1.0.0.html anywhere and open it in Chrome, Edge or Firefox.
2. Look at the built-in demo project, then start a new project and choose the log wording.
3. Fill the tables for each borehole (details, strata, samples, SPT, core runs, water). The log on the right redraws as you type.
4. Clear the points listed under Checks, then print or save the log as a PDF.

The User Guide (PDF, in the download) explains each table, the description builder, the checks and the methods, with their references.

## Validation
- 119 automated checks on the data model, depth checks, SPT results, descriptions, drawing, imports and exports pass in version 1.0.0
- SPT corrections (Pro) reproduce a hand-worked correction sheet value for value, with the factors of Skempton (1986) and Liao and Whitman (1986)
- AGS 4 export (Pro) of the sample projects passes the AGS validation library (python_ags4 1.1.0, dictionary 4.1) with no errors
- Every correlation on the design parameter sheet is listed in the User Guide with its source and its range of validity

## Limits
Descriptions, group symbols and design values are aids for the engineer. Check every log before it goes into a report, and confirm design values by testing. AGS 3 files are not supported.

## LithoRig Pro
- **SPT corrections and design parameter sheet:** N60 and (N1)60 for hammer energy, borehole diameter, sampler, rod length and overburden, then relative density, friction angle and undrained strength per layer, each with its cited correlation
- **Cross-section:** the boreholes of a project at their reduced levels on an A4 landscape sheet
- **AGS 4 and Excel:** import and export AGS 4 files, and fill a project in the Excel template
- **Report tables:** strata, SPT and groundwater tables that paste into Word
- **Windows program:** exact A4 PDF files, unlimited boreholes, and your company name and logo on the sheets

Pro features are left out of the free file itself.

[![LithoRig Pro at geomantle.com](https://img.shields.io/badge/LithoRig_Pro-geomantle.com-125c66?style=for-the-badge)](https://geomantle.com/lithorig#pricing)

Questions or issues: open an [issue](../../issues) or write to support@geomantle.com

## How to cite
GitHub's **Cite this repository** button (right-hand panel) gives the same citation in APA and BibTeX.

In text: Khan, A. (2026)

Reference: Khan, A. (2026). LithoRig: an offline borehole log maker (version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24984439

Results support, and do not replace, the judgment of a qualified engineer.

## Licence
LithoRig Free is distributed under the Creative Commons Attribution-NoDerivatives 4.0 International licence (CC BY-ND 4.0); see [LICENSE.md](LICENSE.md).

Dr. Afzal Khan (ORCID [0000-0001-8844-122X](https://orcid.org/0000-0001-8844-122X)) · Developed by an IIT alumnus and GATE UPSC qualifier
