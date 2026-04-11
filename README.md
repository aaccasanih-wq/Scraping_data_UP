# Scraping UNMSM - Admission Exam Results

## What does the project do?
Automatically extracts the admission exam results from Universidad Nacional Mayor de San Marcos (UNMSM) for all available careers using Python, Selenium and BeautifulSoup, and consolidates everything into an Excel file.

## How to install the dependencies?
```bash
pip install selenium webdriver-manager beautifulsoup4 pandas openpyxl
```

## How to run the script?
1. Open `scraper.ipynb` in Jupyter Notebook or VS Code
2. Run all cells in order
3. The result will be saved in `output/resultados_sanmarcos.xlsx`

## What does the output contain?
An Excel file with 25,000+ records containing the following columns: Carrera, Código, Apellidos y Nombres, Escuela, Puntaje, Mérito E.P, Observación.