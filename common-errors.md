# 🚨 Errores Comunes en DAX y Soluciones

## 1. Error: Contexto de Fila No Disponible

### ❌ Error típico

```dax
// En una medida
Nombre Cliente := RELATED(Clientes[Nombre])
// Error: "No hay contexto de fila"
```

### 📌 Causa
Las medidas no tienen contexto de fila automáticamente. Solo las columnas calculadas tienen contexto de fila.

### ✅ Soluciones

**Opción 1: Convertir a columna calculada**
```dax
// En la tabla Ventas
Nombre Cliente := RELATED(Clientes[Nombre])
```

**Opción 2: Usar CALCULATE si es posible**
```dax
// Si necesitas en una medida
Primer Cliente := 
CALCULATE(
    SELECTEDVALUE(Clientes[Nombre]),
    TOPN(1, ALL(Clientes), Clientes[ClienteID])
)
```

---

## 2. Error: División por Cero

### ❌ Error típico

```dax
Margen % := SUM(Ventas[Margen]) / SUM(Ventas[Monto])
// Si no hay ventas: #DIV/0!
```

### ✅ Solución

```dax
Margen % := DIVIDE(
    SUM(Ventas[Margen]),
    SUM(Ventas[Monto]),
    0  // Valor a retornar si error
)
```

---

## 3. Error: Referencias Circulares

### ❌ Error típico

```dax
// Medida A usa Medida B
Medida_A := [Medida_B] + 100

// Medida B usa Medida A
Medida_B := [Medida_A] - 50
// Error: Referencia circular
```

### ✅ Solución
- Revisar dependencias entre medidas
- Usar RETURN en lugar de referencias cruzadas
- Crear una medida base sin dependencias

```dax
Base := SUM(Ventas[Monto])
Medida_A := [Base] + 100
Medida_B := [Base] - 50
```

---

## 4. Error: BLANK() en Cálculos

### ❌ Error típico

```dax
Total := 100 + SUM(Tabla[Columna])
// Si SUM retorna BLANK: resultado es BLANK, no 100
```

### ✅ Solución

```dax
Total := 100 + IFERROR(SUM(Tabla[Columna]), 0)

// O mejor
Total := 100 + IF(ISBLANK(SUM(Tabla[Columna])), 0, SUM(Tabla[Columna]))

// O más limpio
Total := 
VAR suma = SUM(Tabla[Columna])
RETURN 100 + IF(ISBLANK(suma), 0, suma)
```

---

## 5. Error: ALL Sin CALCULATE

### ❌ Error típico

```dax
// Directamente
Total := SUM(Ventas[Monto]) / SUM(ALL(Ventas[Monto]))
// Error: ALL retorna tabla, no se suma directamente
```

### ✅ Solución

```dax
Total := DIVIDE(
    SUM(Ventas[Monto]),
    CALCULATE(SUM(Ventas[Monto]), ALL(Ventas)),
    0
)

// O con REMOVEFILTERS (más moderno)
Total := DIVIDE(
    SUM(Ventas[Monto]),
    CALCULATE(SUM(Ventas[Monto]), REMOVEFILTERS(Ventas)),
    0
)
```

---

## 6. Error: FILTER Lento o No Funciona

### ❌ Problema

```dax
// Lento: itera todas las filas
Ventas_2024 := CALCULATE(
    SUM(Ventas[Monto]),
    FILTER(Ventas, YEAR(Ventas[Fecha]) = 2024)
)
```

### ✅ Solución

```dax
// Si tienes tabla de fechas con año
Ventas_2024 := CALCULATE(
    SUM(Ventas[Monto]),
    Fechas[Año] = 2024
)

// O con DATESBETWEEN
Ventas_2024 := CALCULATE(
    SUM(Ventas[Monto]),
    DATESBETWEEN(Fechas[Fecha], DATE(2024,1,1), DATE(2024,12,31))
)
```

---

## 7. Error: Tipo de Dato Incorrecto

### ❌ Error típico

```dax
Total := SUM(Productos[Código])  // Código es texto
// Error o resultado incorrecto
```

### ✅ Solución

```dax
// Verificar tipo antes de usar
Total := IF(
    ISNUMBER(Productos[Código]),
    SUM(Productos[Código]),
    0
)

// O convertir
Total := SUM(VALUE(Productos[Código]))
```

---

## 8. Error: Medida Sencilla vs Medida de Contexto

### ❌ Confusión típica

```dax
// ¿Qué pasa si no hay filtro?
Venta Categoría := CALCULATE(
    SUM(Ventas[Monto]),
    Categorías[Nombre] = "Electrónica"
)
```

### ✅ Claridad

```dax
// Versión segura con contexto explícito
Venta Electrónica := CALCULATE(
    SUM(Ventas[Monto]),
    Categorías[Nombre] = "Electrónica"
)

// Versión sensible a contexto (mejor)
Venta Categoría := 
CALCULATE(
    SUM(Ventas[Monto]),
    SELECTEDVALUE(Categorías[Nombre]) = "Electrónica"
)
```

---

## 9. Error: Variables No Inicializadas

### ❌ Error típico

```dax
Resultado := 
VAR x = 10
VAR y = 20
// Falta RETURN
```

### ✅ Corrección

```dax
Resultado := 
VAR x = 10
VAR y = 20
RETURN x + y
```

---

## 10. Error: Mal Uso de RELATED

### ❌ Error típico

```dax
// RELATED solo funciona en relaciones 1:M desde el lado M
Cliente Región := RELATED(Clientes[Región])
// Esto funciona en tabla Ventas

// En tabla Clientes:
Venta Cliente := RELATED(Ventas[Monto])
// ❌ Error: relación es Ventas -> Clientes, no al revés
```

### ✅ Corrección

```dax
// En tabla Clientes para obtener venta
Venta Cliente := CALCULATE(
    SUM(Ventas[Monto]),
    RELATED(Ventas[ClienteID]) = Clientes[ClienteID]
)

// Mejor: usar medida desde Ventas
```

---

## 11. Error: Expresiones Anidadas Complejas

### ❌ Difícil de leer

```dax
Resultado := IF(SUM(Ventas[Monto]) > 1000, IF(COUNT(Clientes[ID]) > 10, "Alto", "Medio"), "Bajo")
```

### ✅ Usar VAR para claridad

```dax
Resultado := 
VAR total_monto = SUM(Ventas[Monto])
VAR total_clientes = COUNT(Clientes[ID])
VAR es_alto = total_monto > 1000 && total_clientes > 10
VAR es_medio = total_monto > 1000
RETURN
    IF(es_alto, "Alto", IF(es_medio, "Medio", "Bajo"))
```

---

## 12. Error: Confundir SUMX con SUM

### ❌ Rendimiento pobre

```dax
// Recalcula para cada cliente
Total_Ventas := SUMX(
    Clientes,
    CALCULATE(SUM(Ventas[Monto]))
)
```

### ✅ Más eficiente

```dax
Total_Ventas := SUM(Ventas[Monto])
```

---

## 13. Error: No Manejar Blancos

### ❌ Problema

```dax
Promedio := AVERAGE(Tabla[Columna])
// Si hay valores en blanco, pueden afectar
```

### ✅ Solución

```dax
Promedio := AVERAGEA(
    FILTER(Tabla, NOT(ISBLANK(Tabla[Columna]))),
    Tabla[Columna]
)

// O más simple
Promedio := AVERAGE(
    FILTER(Tabla, Tabla[Columna] <> BLANK())
)
```

---

## 14. Error: Lógica de Período Incorrecta

### ❌ Error tipic

```dax
// ¿Cuál es el contexto actual?
Mes_Anterior := CALCULATE(
    SUM(Ventas[Monto]),
    DATEADD(Fechas[Fecha], -1, MONTH)
)
// Puede no funcionar como esperas sin tabla de fechas
```

### ✅ Corrección

```dax
Mes_Anterior := CALCULATE(
    SUM(Ventas[Monto]),
    DATEADD(Fechas[Fecha], -1, MONTH),
    ALL(Fechas)  // Limpia contexto primero
)

// O con CALENDAR
Mes_Anterior := CALCULATE(
    SUM(Ventas[Monto]),
    FILTER(
        CALENDAR(DATE(2024,1,1), TODAY()-30),
        [Fecha] >= EOMONTH(TODAY(), -1)
    )
)
```

---

## 15. Error: Nombres Ambiguos

### ❌ Error típico

```dax
Tabla[Valor] + Tabla[Valor]  // ¿Cuál tabla?
```

### ✅ Ser explícito

```dax
Tabla_Ventas[Valor] + Tabla_Costos[Valor]

// O en contexto
VAR venta = Tabla_Ventas[Valor]
VAR costo = Tabla_Costos[Valor]
RETURN venta - costo
```

---

## Checklist de Validación

Antes de usar una medida, verifica:

- ✅ ¿Todas las referencias están en CALCULATE?
- ✅ ¿Hay divisiones por cero protegidas con DIVIDE?
- ✅ ¿Las variables están inicializadas correctamente?
- ✅ ¿Se manejan valores en blanco?
- ✅ ¿No hay referencias circulares?
- ✅ ¿El contexto de fila es apropiado?
- ✅ ¿El rendimiento es aceptable?
- ✅ ¿Está bien documentado?

---

**Recuerda:** Prueba siempre tus medidas con diferentes contextos de filtro para asegurar comportamiento correcto.