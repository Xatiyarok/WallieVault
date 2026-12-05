# NumPy Cheat Sheet — Engineering & Signal Processing

## 1. Operaciones fundamentales

| Operación | Sintaxis | Aplicación |
|---|---|---|
| Indexación | `y[3]` | Obtener la cuarta muestra. |
| Índices negativos | `y[-1]` | Obtener la última muestra. |
| Slicing | `y[2:5]` | Extraer elementos desde el índice 2 hasta el 4. |
| Operación vectorizada | `y - 1` | Calcular el error de todas las muestras respecto a 1. |
| Máscara booleana | `y > 1.02` | Identificar sobrevoltajes mediante True/False. |
| Filtrado | `y[y > 1.02]` | Extraer los voltajes que cumplen una condición. |
| Búsqueda de índices | `np.where(y > 1.02)[0]` | Localizar los índices donde ocurre un evento. |
| Valor absoluto | `np.abs(y)` | Calcular magnitudes. |
| Máximo | `np.max(y)` | Obtener el peak voltage. |
| Índice del máximo | `np.argmax(y)` | Localizar el máximo para determinar el peak time. |
| Diferencia | `np.diff(y)` | Calcular diferencias entre muestras consecutivas. |
| Longitud | `len(y)` | Obtener el número de muestras. |
| Dimensiones | `y.shape` | Conocer la estructura del arreglo. |

## 2. Operaciones complementarias

| Operación | Sintaxis | Aplicación |
|---|---|---|
| Crear arreglo | `np.array([1, 2, 3])` | Almacenar datos numéricos. |
| Vector con paso definido | `np.arange(0, t_end, dt)` | Construir un vector temporal. |
| Vector con N muestras | `np.linspace(0, t_end, N)` | Generar muestras equidistantes. |
| Mínimo | `np.min(y)` | Detectar undershoot. |
| Índice del mínimo | `np.argmin(y)` | Localizar el instante del mínimo. |
| Promedio | `np.mean(y)` | Calcular el valor medio. |
| Desviación estándar | `np.std(y)` | Evaluar la dispersión de los datos. |
| Suma | `np.sum(y)` | Acumular valores. |
| RMS | `np.sqrt(np.mean(y**2))` | Calcular el valor eficaz de señales reales. |
| Fase | `np.angle(H, deg=True)` | Obtener la fase en grados. |
| Magnitud en dB | `20*np.log10(np.abs(H))` | Construir diagramas de Bode. |
| Condición AND | `(y >= 0.98) & (y <= 1.02)` | Identificar muestras dentro de una banda. |
| Condición OR | `(y < 0.98) \| (y > 1.02)` | Identificar muestras fuera de una banda. |
| Todas las condiciones | `np.all(condition)` | Verificar si todas las muestras cumplen. |
| Alguna condición | `np.any(condition)` | Detectar si existe algún incumplimiento. |

## 3. Diferencia fundamental: valores vs. índices

| Instrucción | Información obtenida |
|---|---|
| `np.max(y)` | Voltaje máximo. |
| `np.argmax(y)` | Posición del voltaje máximo. |
| `t[np.argmax(y)]` | Instante del voltaje máximo. |
| `y[y > 1.02]` | Voltajes que cumplen la condición. |
| `np.where(y > 1.02)[0]` | Posiciones de esos voltajes. |
| `t[np.where(y > 1.02)[0]]` | Instantes en los que ocurre el sobrevoltaje. |

---

## Engineering Rules

- Los índices permiten relacionar diferentes arreglos que representan un mismo fenómeno físico: tiempo, voltaje, corriente y energía.
- El índice de una muestra no necesariamente coincide con su valor temporal.
- Priorizar variables intermedias, legibilidad y facilidad de debugging antes que condensar múltiples operaciones en una sola línea.
- Verificar las unidades de los resultados antes de realizar interpretaciones de ingeniería.
- Comprobar que la resolución temporal y la duración de la simulación sean suficientes para medir correctamente un fenómeno.