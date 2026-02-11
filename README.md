# Redes Neuronales Convolucionales aplicadas a Fashion-MNIST

## Descripción del problema

Este proyecto tiene como objetivo analizar el uso de **capas convolucionales** como componentes
arquitectónicos en redes neuronales, entendiendo cómo las decisiones de diseño afectan el desempeño,
la complejidad y la capacidad de generalización del modelo.

En lugar de tratar a las redes neuronales como cajas negras, el trabajo se enfoca en estudiar
el **inductive bias** que introducen las convoluciones y por qué estas resultan especialmente
efectivas para datos con estructura espacial, como las imágenes.

Para ello, se implementa un modelo base sin capas convolucionales (Flatten + Dense), una red
convolucional diseñada desde cero y un experimento controlado que evalúa el impacto de una
decisión específica dentro de la capa convolucional.

---

## Descripción del dataset

Se utiliza el dataset **Fashion-MNIST**, compuesto por imágenes en escala de grises que representan
diferentes categorías de prendas de vestir y calzado.

Características del dataset:
- 60,000 imágenes de entrenamiento  
- 10,000 imágenes de prueba  
- Tamaño de imagen: 28 × 28 píxeles  
- Canales: 1 (escala de grises)  
- Número de clases: 10  

Las clases corresponden a: T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker,
Bag y Ankle boot.

Fashion-MNIST es adecuado para redes convolucionales porque presenta **estructura espacial clara**,
como bordes, contornos y formas, lo que permite evaluar de manera efectiva el impacto de las capas
convolucionales frente a modelos densos tradicionales.

---

## Arquitectura de los modelos

### Modelo base (sin convoluciones)

El modelo base ignora la estructura espacial de la imagen al aplanarla desde el inicio y utilizar
únicamente capas densas.

Arquitectura del modelo base:

Entrada (28×28)  
→ Flatten (784)  
→ Dense (256) + ReLU  
→ Dense (128) + ReLU  
→ Dense (10) + Softmax  

Este modelo se utiliza como punto de referencia para comparar desempeño y complejidad frente a
la red convolucional.

---

### Modelo convolucional (CNN)

La red convolucional fue diseñada desde cero de forma simple pero intencional, considerando
las características del dataset y evitando una profundidad innecesaria.

Arquitectura de la CNN:

Entrada (28×28×1)  
→ Conv2D (32 filtros, kernel 3×3) + ReLU  
→ MaxPooling (2×2)  
→ Conv2D (64 filtros, kernel 3×3) + ReLU  
→ MaxPooling (2×2)  
→ Flatten  
→ Dense (128) + ReLU  
→ Dense (10) + Softmax  

Las decisiones arquitectónicas (kernels pequeños, stride 1, padding "same" y pooling) permiten
capturar patrones locales manteniendo un número de parámetros controlado.

---

## Resultados experimentales

### Comparación modelo base vs CNN

La red convolucional obtuvo un mejor desempeño que el modelo base, evidenciando la importancia
de preservar la estructura espacial de las imágenes y utilizar pesos compartidos.

La CNN mostró un mejor equilibrio entre:
- capacidad de generalización,
- desempeño en clasificación,
- y eficiencia en el uso de parámetros.

---

### Experimento controlado: tamaño del kernel (3×3 vs 5×5)

Se realizó un experimento controlado modificando únicamente el **tamaño del kernel** en las capas
convolucionales, manteniendo constante el resto de la arquitectura y el proceso de entrenamiento.

Resultados obtenidos:

| Modelo | Test Loss | Test Accuracy | Parámetros |
|------|----------|---------------|------------|
| CNN Kernel 3×3 | 0.2594 | 0.9084 | 421,642 |
| CNN Kernel 5×5 | 0.2607 | 0.9087 | 454,922 |

Ambos modelos alcanzan un desempeño muy similar. Sin embargo, el kernel 3×3 logra resultados
comparables con un menor número de parámetros, lo que lo hace más eficiente.

---

## Interpretación y conclusiones

Las capas convolucionales superan al modelo base porque introducen un **inductive bias** adecuado
para datos visuales, basado en la localidad espacial, los pesos compartidos y la equivarianza
a traslaciones.

El experimento controlado demuestra que **incrementar la complejidad del modelo no garantiza
una mejora proporcional en el desempeño**, especialmente en datasets de tamaño moderado como
Fashion-MNIST.

En conclusión, este proyecto resalta la importancia de diseñar arquitecturas de redes neuronales
de manera intencional, comprendiendo la relación entre el tipo de datos, las decisiones
arquitectónicas y el rendimiento final del modelo.
