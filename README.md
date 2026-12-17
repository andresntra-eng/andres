# Setup 15m/3m — Dirección + Confirmación

Indicador de TradingView (Pine Script v6) para operar oro (XAUUSD) con dirección en 15 minutos y entrada en 3 minutos.

## Instalación

1. En TradingView abrí el **Editor de Pine** (abajo del gráfico).
2. Pegá el contenido de `indicador_15m_3m.pine`.
3. Tocá **Guardar** y luego **Añadir al gráfico**.
4. Usalo con el gráfico en **3m**.

## Reglas

**Dirección (15m)**, solo con velas cerradas, sin repintado:
- Manipulación: una vela barre el último swing low/high y cierra de vuelta adentro.
- Order block: última vela contraria antes de un impulso que rompe el rango; se activa al retestearlo.
- La dirección dura 8 velas de 15m (ajustable).

**Confirmación y entrada (3m)**, al cierre de la vela y a favor de la dirección:
- BOS: cierre por encima del último swing high (o por debajo del último swing low).
- IFVG: cierre al otro lado de un FVG.

**Gestión**
- SL por ATR (0,8 × ATR de 3m), por estructura (último swing + margen de spread) o fijo en pips.
- No entra si el SL supera 1,5 × ATR.
- TP 2R · BE al llegar a 1R · aviso de salida anticipada en 1,8R.

**Lotes**: lotes = riesgo en $ ÷ (distancia del SL en $ × 100), redondeado a 0,01 y limitado por el máximo de margen. Por defecto: saldo $25.706, riesgo 0,5%, máximo 0,71 lotes.

**Horario**: entradas solo de 08:00 a 10:00, hora de Costa Rica (ajustable).

## Panel y alertas

El panel muestra la dirección, el horario, el SL y los lotes del momento, el ATR y las estadísticas (TP / SL / BE).
Alertas: Compra, Venta, Mover a BE, Salida anticipada, TP, SL/BE y Nueva dirección 15m.

> Las estadísticas del panel son una referencia sobre datos pasados, sin spread ni deslizamiento. No es un backtest.
