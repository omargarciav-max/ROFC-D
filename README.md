# ROFC-D: Sistema de Apoyo para la Gestión de una Cartera de Inversión usando Machine Learning

## Descripción del proyecto

ROFC-D es una herramienta de apoyo para la gestión de una cartera de inversión mediante modelos de Machine Learning. El sistema analiza activos financieros a partir de datos históricos de mercado y clasifica su nivel de riesgo futuro en tres categorías: bajo, medio y alto.

El proyecto utiliza variables financieras como rendimiento diario, medias móviles, cambio porcentual en volumen y volatilidad histórica. Posteriormente, compara tres modelos de clasificación: Random Forest, Red Neuronal y KNN.

## Objetivo

Desarrollar un sistema que permita clasificar el riesgo futuro de activos financieros y generar una señal básica de inversión: comprar, mantener o vender/evitar.

## Datos utilizados

Los datos fueron obtenidos mediante la librería `yfinance` de Yahoo Finance. Los activos analizados fueron:

- AAPL
- MSFT
- NVDA
- TSLA
- AMZN

El periodo de análisis fue de 2020 a 2025.

## Variables financieras

Las principales variables utilizadas fueron:

- Retorno diario
- Media móvil de 20 días
- Media móvil de 50 días
- Cambio porcentual en volumen
- Volatilidad móvil de 20 días para construir la variable de riesgo

## Modelos utilizados

Se entrenaron y evaluaron tres modelos de Machine Learning:

- Random Forest
- Red Neuronal
- K-Nearest Neighbors

## Resultados principales

El modelo con mejor desempeño fue Random Forest, con un accuracy aproximado de 73.2%. Por esta razón, fue seleccionado como modelo final para el programa de recomendación financiera.

## Programa ROFC-D

El programa permite ingresar el ticker de un activo financiero y genera una recomendación básica de inversión.

