# E-Commerce Data Analysis Project 🛒
## Deskripsi
Proyek ini bertujuan untuk menganalisis data E-Commerce untuk mencari insight mengenai performa penjualan produk dan perilaku pelanggan menggunakan teknik RFM Analysis.

## Setup Environment - Anaconda
conda create --name main-ds python=3.9
conda activate main-ds
pip install -r requirements.txt

## Setup Environment - Shell/Terminal
mkdir proyek_analisis_data
cd proyek_analisis_data
pipenv install
pipenv shell
pip install -r requirements.txt

## Run Steamlit App
streamlit run dashboard/dashboard.py