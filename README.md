# CSV-to-PDF Bulk Invoice Generator

Bulk CSV-to-PDF invoice generator built in Python using `fpdf2` with `config.json` customization.

## Features
- Converts batch CSV data into formatted PDF invoices
- Customize branding, layout, and invoice settings via `config.json`
- Runs locally in Python without external paid cloud dependencies

- ## Sample Output

![Sample Invoice Output](<Sample Invoice Output.png>)


## Quick Configuration (`config.json`)
```json
{
  "company_name": "Your Business Name",
  "currency": "$",
  "invoice_prefix": "INV-",
  "output_folder": "invoices"
}
