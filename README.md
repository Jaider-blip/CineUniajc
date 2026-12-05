# 🎬 CineUniajc
> Sistema en consola para controlar la **cartelera**, la **ocupación de asientos** y los **ingresos** de un cine.

## 📖 Descripción

**CineUniajc** es una empresa con una única sala de cine que hoy vende sus entradas de forma manual. Este sistema, hecho en **Java**, automatiza el proceso:

- 🎞️ Cada función tiene una sala de **5 filas × 5 columnas (25 asientos)**, representada con una **matriz**.
- 💺 Cada asiento se muestra como `D` (disponible) u `O` (ocupado).
- 🚫 Un asiento vendido **no puede ofrecerse de nuevo**.
- 📄 Al finalizar la jornada se genera un archivo **TXT** con las ventas.

## 📋 Menú principal

```text
=== CINE UNIAJC ===
1. Registrar película
2. Ver cartelera
3. Comprar entrada
4. Ver estado de la sala
5. Consultar ingresos
6. Generar respaldo TXT
7. Salir
```

## 💺 Ejemplo de la sala

```text
     1  2  3  4  5
F1   D  D  O  D  D
F2   D  D  D  D  D
F3   D  O  O  D  D
F4   D  D  D  D  D
F5   D  D  D  D  D
```

## 💰 Valor de la entrada

| Concepto | Valor |
|----------|-------|
| Entrada estándar | **$12.000 COP** |
