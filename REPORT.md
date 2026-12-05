# Bond Risk Calculator: How It Works

## Theory and implementation

The project applies Topic 3's interest-rate risk framework. Let `F` be face, `c` annual coupon rate, `m` payments per year, `N = m*T` periods, and `y` nominal annual YTM. Cash flow `CF_i` is `F*c/m`, plus `F` at maturity.

| Quantity | Formula |
| --- | --- |
| Present value | `PV_i = CF_i / (1+y/m)^i` |
| Price | `P = sum(PV_i)` |
| Macaulay duration, years | `sum((i/m)*PV_i)/P` |
| Modified duration | `D_mac/(1+y/m)` |
| Convexity, years squared | `sum(i*(i+1)*PV_i)/(m^2*(1+y/m)^2*P)` |
| Central-bump DV01 | `(P(y-0.0001)-P(y+0.0001))/2` |
| Derivative DV01 | `P*D_mod*0.0001` |
| Duration estimate | `P*(1-D_mod*dy)` |
| Duration plus convexity | `P*(1-D_mod*dy+0.5*C*dy^2)` |

`metrics` builds the cash flows and computes their discounted moments. `scenario` converts the shock from basis points to a decimal and compares approximate with exact prices. `main` parses inputs and prints JSON. The two DV01 outputs differ slightly because one is a finite bump and the other an infinitesimal derivative.

## Assumptions and scope

Valuation is immediately after a coupon date, so there is no accrued interest and clean and dirty prices coincide. Maturity must be an integer number of payment periods. The model covers fixed, nonnegative coupons and option-free redemption. It excludes default, embedded options, settlement calendars, odd coupon periods, fees, and taxes. Each cash flow is discounted with one YTM; curve twists and key-rate risk are not modeled. Negative yields are supported when the discounting base and both DV01 bump bases remain positive. The calculations use binary floating point.

## Validation

Eight tests cover par pricing, zero-coupon price and duration, a known semiannual example, analytic versus bumped DV01, face scaling, negative yields, invalid inputs, and improved approximation under +/-100 bp shocks. All eight passed locally. See `test_bond_risk.py`. This is an educational model, not a production pricing library.

## Connection to the Desktop notes

Concept reference: `FixedIncome_Topic3_Notes_BW.pdf`, PDF pages 5-10 (duration and DV01), 11-16 (convexity and repricing). These references identify the locally supplied study notes; the PDFs and coursework solutions are not redistributed here. Code, documentation, and synthetic examples were prepared for this project. No affiliation or endorsement is implied.

## Reproduce the output

```sh
python bond_risk.py
python -m unittest discover -v
```

The checked-in sample output records the default calculation.
