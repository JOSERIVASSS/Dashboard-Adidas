[dashboard_app (1).py](https://github.com/user-attachments/files/23619288/dashboard_app.1.py)import streamlit as st
import pandas as pd
import plotly.express as px

# Carga de datos
df = pd.read_csv("us_adidas_sales_processed.csv")

st.title("Adidas US Sales Dashboard")

# Filtros interactivos
region = st.selectbox("Selecciona una región:", options=["Todas"] + sorted(df["region"].unique()))
if region != "Todas":
    df = df[df["region"] == region]

st.subheader("Ventas por Mes")
df["order_date"] = pd.to_datetime(df["order_date"])
ventas_mes = df.groupby(df["order_date"].dt.to_period("M"))["total_sales"].sum().reset_index()
ventas_mes["order_date"] = ventas_mes["order_date"].astype(str)
fig1 = px.line(ventas_mes, x="order_date", y="total_sales", title="Total de Ventas por Mes")
st.plotly_chart(fig1)

st.subheader("Top 10 Productos Más Vendidos")
top_productos = df.groupby("product_name")["total_sales"].sum().sort_values(ascending=False).head(10).reset_index()
fig2 = px.bar(top_productos, x="product_name", y="total_sales", title="Top 10 Productos")
st.plotly_chart(fig2)

st.subheader("Ventas por Región")
ventas_region = df.groupby("region")["total_sales"].sum().reset_index()
fig3 = px.pie(ventas_region, names="region", values="total_sales", title="Ventas por Región")
st.plotly_chart(fig3)

st.write("Fuente de datos: us_adidas_sales_processed.csv")
