# Introducción a PyTorch

Una guía completa de introducción a **PyTorch** comenzando desde los fundamentos de **NumPy**. Este tutorial está diseñado para ejecutarse en **Google Colab** y cubre desde conceptos básicos hasta características avanzadas como el cálculo automático de gradientes y aceleración por GPU.

**Este tutorial ha sido desarrollado siguiendo las indicaciones del libro "Introducción a la Inteligencia Artificial con Python" de Juan Sensio.**

## Contenido

### 1. Fundamentos de NumPy

- **Creación de arrays**: zeros, ones, arange, linspace, random
- **Propiedades básicas**: shape, ndim, size, dtype
- **Indexado y slicing**: acceso a elementos y subarrays
- **Iteración**: recorrido de arrays multidimensionales
- **Guardado y carga**: formatos .npy, .csv, .npz

### 2. Programación Orientada a Arrays

- **Vectorización**: eliminación de bucles for mayor eficiencia
- **Broadcasting**: operaciones entre arrays de diferentes dimensiones
- **Funciones universales**: abs, sqrt, exp, log, trigonométricas
- **Estadísticas**: min, max, sum, mean, std por ejes

### 3. Operaciones de Álgebra Lineal

- **Transposición**: intercambio de filas y columnas (.T)
- **Suma y resta**: operaciones aritméticas básicas
- **Multiplicación matricial**: producto punto con .dot() y @
- **Producto de Hadamard**: multiplicación elemento a elemento (\*)
- **Matriz identidad e inversa**: resolución de sistemas lineales

### 4. Tensores de PyTorch

- **Transición de NumPy**: diferencias y similitudes con ndarray
- **Creación de tensores**: torch.tensor() y métodos equivalentes

### 5. Autograd - Diferenciación Automática

- **requires_grad=True**: marcado de tensores para cálculo de gradientes
- **backward()**: cálculo automático de derivadas
- **grad**: acceso a gradientes calculados
- **Ejemplo práctico**: derivadas de funciones compuestas

### 6. Aceleración por GPU

- **Verificación CUDA**: torch.cuda.is_available()
- **Creación en GPU**: device="cuda", .cuda(), .to()
- **Transferencia CPU-GPU**: métodos .cpu() y .to("cpu")
- **Comparación de rendimiento**: benchmarks entre CPU y GPU

## Cómo usar esta guía

### Opción 1: Google Colab (Recomendado)

1. Haz clic en el enlace del notebook
2. Se abrirá directamente en Google Colab
3. Ejecuta las celdas secuencialmente
4. **No necesitas instalar nada**

### Opción 2: Jupyter Local

Si prefieres ejecutarlo localmente:

```bash
pip install numpy torch jupyter
jupyter notebook introduccion_pytorch.ipynb
```

## Lo que aprenderás

Al completar esta guía, tendrás conocimientos sólidos sobre:

- Manipulación eficiente de datos multidimensionales
- Optimización de código mediante vectorización
- Fundamentos del álgebra lineal computacional
- Conceptos básicos de PyTorch para deep learning
- Cálculo automático de gradientes
- Aprovechamiento de GPU para acelerar cálculos

## Requisitos Previos

- **Conocimientos básicos de Python**
- **Conceptos matemáticos**: álgebra básica (útil pero no indispensable)

## Notas Importantes

- **Google Colab incluye todas las librerías necesarias** (NumPy, PyTorch)
- **GPU gratuita disponible**: Runtime → Change runtime type → GPU
- **Los ejemplos están probados** y listos para ejecutar
- **Progresión gradual**: cada sección se basa en la anterior

## Referencias

Este tutorial ha sido elaborado basándose en el contenido y metodología del libro:

**"Introducción a la Inteligencia Artificial con Python"**  
**Autor:** Juan Sensio
