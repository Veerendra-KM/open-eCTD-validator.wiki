# Open eCTD Validator

Open eCTD Validator is an independent, offline-first desktop application for
inspecting electronic Common Technical Document (eCTD) submission packages and
running transparent, profile-driven checks.

> **Project status:** version 0.4.0 development milestone. This project is not
> affiliated with or endorsed by FDA, EMA, Health Canada, ICH, or any other
> regulator. It is not a substitute for official validation tools and does not
> claim complete regulatory coverage or authority acceptance.

## Get started

1. Install Python 3.11 or later.
2. Clone the [repository](https://github.com/Veerendra-KM/open-eCTD-validator).
3. Install the project and development dependencies:

   ```bash
   python -m pip install -e ".[dev,documents]"
   ```

4. Start the desktop application:

   ```bash
   open-ectd-validator
   ```

The application works locally. Select the schema, DTD, or regulatory profile
appropriate to the package and version you are checking; the application does
not download official validation packages automatically.

## What it can do

- Inspect submission folders and report XML and package-structure findings.
- Run selected eCTD v3.2.2 structural and lifecycle pre-checks.
- Run selected eCTD v4.0 ICH and regional checks when the required local
  schemas, packages, and evidence are supplied.
- Review findings, maintain separate reviewer decisions, and export JSON, CSV,
  and self-contained HTML reports.
- Analyze validation history and change-impact candidates without modifying
  source submission packages.

## Important limitations

Validation coverage is incremental and varies by profile and criterion. A
successful check or test run is engineering evidence, not regulatory
certification. Operator-provided schemas, validation reports, application
mapping, and completeness attestations may require independent review.
Conditional or unimplemented rules must not be interpreted as passed.

## Project documentation

- [README and installation details](https://github.com/Veerendra-KM/open-eCTD-validator/blob/main/README.md)
- [Master feature register](https://github.com/Veerendra-KM/open-eCTD-validator/blob/main/docs/MASTER_FEATURE_REGISTER.md)
- [Regulatory profile registry and support matrix](https://github.com/Veerendra-KM/open-eCTD-validator/blob/main/docs/REGULATORY_PROFILE_REGISTRY.md)
- [ICH eCTD v4.0 Appendix 2 coverage](https://github.com/Veerendra-KM/open-eCTD-validator/blob/main/docs/ICH_V4_0_V1_7_APPENDIX_2_COVERAGE.md)
- [Report an issue or request a feature](https://github.com/Veerendra-KM/open-eCTD-validator/issues)
