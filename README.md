# ⚡ Electricity Bill Calculator

A free, open-source electricity bill calculator using official government rate data. No signup required.

**Live demo → [kilowattkit.com/tools/electricity/bill-calculator](https://kilowattkit.com/tools/electricity/bill-calculator)**

![Calculator Preview](https://kilowattkit.com/assets/img/og-default.png)

---

## Features

- **Official rate data** from EIA (US), Ofgem (UK), NRCan (Canada), AER (Australia)
- **Every formula shown** — fully transparent calculation
- **No signup, no email, no paywall**
- Works for US, UK, Canada, and Australia
- Custom rate support for any country
- Mobile responsive
- Single HTML file — zero dependencies

---

## Usage

Just open `index.html` in any browser. No build step, no server needed.

```bash
git clone https://github.com/kilowattkit/electricity-bill-calculator
cd electricity-bill-calculator
open index.html
```

Or embed it in your project:

```html
<iframe src="index.html" width="100%" height="700px" frameborder="0"></iframe>
```

---

## How It's Calculated

```
Monthly Bill = (kWh Usage × Rate per kWh) + Fixed Monthly Charge

Daily Cost   = Monthly Bill ÷ 30
Annual Cost  = Monthly Bill × 12
```

---

## Rate Data Sources

| Country | Source | Rate (Q1 2025) |
|---------|--------|----------------|
| 🇺🇸 United States | [EIA](https://www.eia.gov/electricity/monthly/) | $0.1745 / kWh |
| 🇬🇧 United Kingdom | [Ofgem](https://www.ofgem.gov.uk/) | £0.2450 / kWh |
| 🇨🇦 Canada | [NRCan](https://natural-resources.canada.ca/) | CA$0.1380 / kWh |
| 🇦🇺 Australia | [AER](https://www.aer.gov.au/) | A$0.3200 / kWh |

Rates are updated quarterly.

---

## More Free Calculators

Visit **[kilowattkit.com](https://kilowattkit.com)** for 29 free home energy calculators:

- Solar Payback Calculator
- EV Home Charging Cost
- Appliance Energy Calculator
- Heat Pump vs Furnace
- Phantom Load Calculator
- and more...

---

## License

MIT License — free to use, modify, and distribute.

---

## Contributing

Pull requests welcome! Please open an issue first to discuss changes.

Built by [KilowattKit](https://kilowattkit.com) — Free home energy calculators powered by official data.
