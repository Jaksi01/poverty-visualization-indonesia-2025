# Poverty in Indonesia, 2025

A view-only 2D dashboard and an immersive companion for comparing poverty across Indonesia's 38 provinces in 2025.

## Project status

This repository is an initial project scaffold. The BPS source files have not yet been added, so charts and numerical findings are placeholders until the data is supplied and checked.

## Reader

Policy analysts and members of the public who want to compare poverty across Indonesian provinces in 2025.

## Reader questions

1. Which province had the highest and lowest poverty rate in September 2025?
2. Which province had the most people living in poverty in September 2025?
3. Which provinces had a higher or lower poverty rate in September than in March 2025?
4. Did the change in the number of people living in poverty move in the same direction as the change in the poverty rate?

## Planned deliverables

- `dashboard-2d/dashboard.png`: one static 1920 x 1080 PNG with four views.
- `immersive/`: source and evidence for a view-only immersive version of the same data and questions.
- `report/`: design report draft and final PDF.
- `data/`: source and cleaned data, with provenance notes.
- `src/`: reproducible code used to prepare data and render visualizations.

## Initial design

See [design brief](design/INITIAL_DESIGN.md) for the proposed 2D and immersive layouts and their perceptual rationale.

## Data and measures

Source: Statistics Indonesia (BPS), *Jumlah dan Persentase Penduduk Miskin Menurut Provinsi, 2025*. The supplied project brief says the table was updated 5 February 2026. Province comparisons exclude the Indonesia total.

- Poverty line: rupiah per capita per month.
- Number of people living in poverty: thousand people.
- Poverty rate: percent.
- Change: September 2025 minus March 2025; rate changes are percentage points.

Data files are pending. See [data README](data/README.md).

## Status and next steps

1. Add the BPS raw text and cleaned CSV.
2. Validate province coverage, units, and calculated changes.
3. Render the four 2D views and check readability at 1920 x 1080 and in grayscale.
4. Build the immersive layout and capture required evidence.
5. Complete the design report and submission details.

## Repository note

The course specification describes a private group repository provisioned through GitHub Classroom. Use the Classroom-provided repository and group number when connecting this scaffold to the course submission.
