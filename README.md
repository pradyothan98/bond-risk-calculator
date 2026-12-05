# Bond Risk Calculator

Calculate a regular fixed-rate bond's price, Macaulay duration, modified duration, DV01, and convexity. Compare exact repricing after a yield shock with first- and second-order estimates.

```sh
python bond_risk.py
python bond_risk.py --face 1000000 --coupon 0.05 --years 10 --ytm 0.045 --frequency 2 --shift-bp 25
```

Rates are decimals (`0.04` = 4%); shocks are basis points (`100` = 1 percentage point). Face is the redemption amount and sets the units of price, DV01, and P&L. Coupons and quoted yield are nominal annual rates with the chosen payment frequency. Defaults: face 100, coupon 4%, maturity 5 years, yield 4%, semiannual payments, +100 bp shock.

The default bond prices at 100. A +100 bp shock reprices it to approximately 95.623968; duration alone estimates 95.508707 and duration plus convexity estimates 95.626202. These are synthetic illustrations, not market quotes.

## Setup

Python 3.11 or later; no external dependencies or API keys.

```sh
git clone https://github.com/pradyothan98/bond-risk-calculator.git
cd bond-risk-calculator
python bond_risk.py
python -m unittest discover -v
```

On Windows, use `py` in place of `python` if installed through the Python launcher.

## Documentation

Read [REPORT.md](REPORT.md) for formulas, assumptions, theory references, and validation. [sample_output.json](sample_output.json) is generated from the default example. Tests run through GitHub Actions on pushes and pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Intended use and license

Educational analytics using synthetic examples; not investment advice. Independently validate calculations before relying on results. Do not upload private financial information. MIT license applies to the original code and documentation; third-party course materials are excluded and not included in this repository.
