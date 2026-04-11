# Scraping UNMSM - Admission Exam Results

## Task 1: SCRAPING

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

## Task 2: API REST — RAWG Video Games Database

### What does it do?
Consumes the RAWG Video Games Database API to extract, analyze and compare video game data using Python.

### How to install the dependencies?
```bash
pip install requests pandas
```

### How to run the script?
1. Open `api/tarea_rawg_api.ipynb` in Jupyter Notebook or VS Code
2. Replace `API_KEY` with your own RAWG API key
3. Run all cells in order
4. The result will be saved in `api/output/top20_rawg.csv`

### What does the output contain?
A CSV file with the top 20 games of all time containing: name, rating, metacritic, release_date, main_genre.