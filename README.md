# Metro Parser

A Python parser for the Metro online store.

The script collects product information from all pages of a selected category and exports the data into an Excel file.

## Features

- Parses all category pages automatically
- Collects product names
- Collects prices
- Collects discounts
- Collects ratings
- Collects image URLs
- Handles missing values safely
- Exports data to Excel (.xlsx)

## Technologies

- Python
- requests
- lxml (XPath)
- openpyxl

## Project structure

```
metro-parser/
│
├── parser.py
├── config.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/metro-parser.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

## Configuration

Create a `config.py` file:

```python
headers = {
    ...
}

cookies = {
    ...
}
```

The file is ignored by Git for security reasons.

## Usage

Run

```bash
python parser.py
```

After completion the script creates

```
Butcher_shop_parser.xlsx
```

containing:

- Product name
- Price
- Discount
- Rating
- Image URL

## Example output

| Name | Price | Discount | Rating | Image |
|------|-------|----------|--------|-------|
| Product | 349 RUB | 34% | 4.8/5 | URL |

## Notes

This project is intended for educational purposes.
