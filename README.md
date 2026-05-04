# 📈 Quantitative Trading Portfolio: Mean Reversion Strategy

## 📝 Descripción General
Este repositorio contiene la implementación en Python de un modelo algorítmico de reversión a la media (*Mean Reversion*) diseñado para identificar y explotar anomalías de liquidez y volatilidad dentro de macro-tendencias alcistas. 

El código ha sido refactorizado y optimizado para garantizar un nivel cuantitativo institucional. Se han eliminado sesgos predictivos (como el *look-ahead bias* y el *overfitting*) y se ha incorporado una simulación estricta de fricción de mercado (comisiones y *slippage* del 0.1% por operación). El motor de backtesting es completamente dinámico y permite evaluar la misma lógica de forma lineal sobre activos fraccionados como Bitcoin, Ethereum, Solana y Dogecoin.

## 📊 Origen de los Datos (Data Sources)
Los datos utilizados para este proyecto son series históricas de precios diarios (OHLCV - Open, High, Low, Close, Volume) extraídas del periodo **2020 - 2026**.
* **Sets de Datos Disponibles**: `bitcoin_data_2020_2026.csv`, `ethereum_data.csv`, `solana_data.csv`, `dogecoin_data.csv`.
* **Procesamiento Técnico**: Los indicadores y métricas de volatilidad intrínseca se construyen en tiempo de ejecución de manera vectorizada utilizando *Feature Engineering* mediante `pandas` y `numpy`.

## ⚙️ Arquitectura de la Estrategia (Metodología)

El sistema se basa en cuatro componentes algorítmicos fundamentales:

1. **Filtro Macro-Tendencial**: 
   Únicamente se habilitan entradas largas (long) cuando el precio se encuentra cotizando por encima de la Media Móvil Exponencial de 200 periodos (EMA 200). Esto garantiza operar a favor de la tendencia estructural e inercia a largo plazo.
   
2. **Entrada Cuantitativa (Mean Reversion)**:
   La señal de compra se activa cuando los rendimientos logarítmicos diarios caen al menos 1 Desviación Estándar por debajo de su propia media móvil (Z-Score $\le$ -1.0). El cálculo de retornos utiliza datos pasados retardados (`shift(1)`) para prevenir cualquier tipo de *look-ahead bias*.
   
3. **Gestión de Salida Dinámica (Take Profit y Trailing Stop)**:
   * **Take Profit Rápido**: Se toma liquidez cerrando la posición ante un rebote parabólico violento (Z-Score $\ge$ 2.0).
   * **Invalidación Estructural**: La posición se corta automáticamente (limitando la exposición) si se rompe la inercia del impulso a corto plazo (Precio de Cierre < SMA 20).

4. **Gestión de Riesgo Institucional**:
   Cada orden (compra/venta) asume de forma inyectada un costo del **0.1%** de fricción transaccional. La salud del portafolio se reporta midiendo exclusivamente el *Closed-Trade Equity* (Capital en operaciones cerradas) permitiendo medir el verdadero *Maximum Drawdown* real.

## 🚀 Resultados Clave (Ejemplo: Bitcoin 2020-2026)
Aplicando la estrategia a BTC bajo las restricciones mencionadas (y operando sin interés compuesto inicializado o warmup bias), se obtuvieron las siguientes métricas de rendimiento:
- **Retorno Neto Total**: `+176.99%`
- **Máximo Drawdown**: `-23.47%`
- **Total de Operaciones**: `114`
- **Tasa de Acierto (Win Rate)**: `51.75%`

*(Las métricas de rendimiento se pueden recalcular de manera modular al cambiar el activo en la primera celda del entorno)*

## 🛠️ Tecnologías del Stack
* **Python 3**
* **Pandas**: Estructuración y limpieza de DataFrames. Generación de retornos logarítmicos.
* **NumPy**: Cálculos vectoriales de precisión matemática.
* **Matplotlib**: Motor de gráficos para la visualización de la *Equity Curve* y la profundidad de los *Drawdowns*.

## 💻 Instrucciones de Reproducción / Visualización

> 👁️ **Visualización Rápida en GitHub:** No es necesario ejecutar el código para evaluar los resultados. El notebook `nueva_version.ipynb` ya contiene todas las salidas pre-renderizadas, incluyendo las gráficas de *Equity Curve* y las métricas detalladas de *Drawdown*. Puedes leer y analizar todo el flujo directamente haciendo clic en el archivo desde la interfaz de GitHub.

**Para reproducir el código localmente o probar otros activos:**
1. Asegúrate de contar con el entorno virtual listo instalando los requerimientos estadísticos:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
2. Ejecuta la plataforma Jupyter y abre el notebook central: `nueva_version.ipynb`.
3. Para testear diferentes activos de forma individual y modular, ve a la celda "1. SELECCIÓN DE MERCADO".
4. Modifica la variable de carga:
   ```python
   archivo_mercado = 'ethereum_data.csv'  # Opcional: solana_data.csv, dogecoin_data.csv
   ```
5. Ejecuta las celdas ('Run All') para que el motor de simulación calcule los resultados instantáneos sobre el nuevo instrumento.
