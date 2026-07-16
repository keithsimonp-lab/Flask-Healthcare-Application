# README - Healthcare Survey Analysis

## Overview
This project extracts data from a MongoDB Atlas instance, cleanses and flattens nested JSON objects into a flat CSV structure, and provides visual insights using R's `ggplot2` library.

## Requirements
- **Environment:** Google Colab
- **Kernel:** Native R Kernel
- **System Packages:** `libssl-dev`, `libsasl2-dev` (for `mongolite` support on Linux/Colab environments).
- **R Packages:** `mongolite`, `jsonlite`, `ggplot2`, `dplyr`, `tidyr`.

## Setup and Usage
1. **Environment Setup:** Run the installation cells in Google Colab to ensure system dependencies and R libraries are present.
2. **Authentication:** The notebook uses a connection string to MongoDB Atlas. Ensure your IP is whitelisted in Atlas or that the credentials provided are valid.
3. **Data Flattening:** The script automatically handles the conversion of nested MongoDB fields (like `expenses.utilities`) into standard columns.
4. **Outputs:**
    - `users_data.csv`: A flattened version of the raw database records.
    - **Highest Income by Age:** Line plot showing income trends across different demographics.
    - **Average Spending:** Grouped bar chart comparing expenses across categories by gender.

## Notes
- The extraction is currently set to pull all available records (511 records) from a private MongoDB database.
```