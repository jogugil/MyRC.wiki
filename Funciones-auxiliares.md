<p align="right">
     <a href="https://github.com/jogugil/MyRC/wiki">
       <!-- Enlace de vuelta al índice con una imagen, alineado a la derecha --> <img src="https://github.com/user-attachments/assets/a5a69b1d-cb34-484f-8bbe-5d327e7bd379" alt="Home" width="26" height="26">
    </a>
</p>
<hr class="custom-hr">

# `ClusteringAndVisualization` Módulo

## Descripción General

El módulo `ClusteringAndVisualization` proporciona varias funciones para la evaluación de clustering, reducción de dimensionalidad y visualización de datos de alta dimensión. Incluye métodos para la visualización con t-SNE, evaluación del k-means, visualización con PCA y métricas de calidad del clustering.

## Funciones

### `evaluate_tsne(representations, labels)`

Evalúa y visualiza datos de alta dimensión utilizando t-SNE.

**Parámetros:**
- `representations` (np.ndarray): Los datos de alta dimensión a visualizar.
- `labels` (list de int): Las etiquetas verdaderas para cada punto de datos.

**Retorna:**
- Ninguno

**Descripción:**
- Aplica t-SNE para reducir las dimensiones a 2D y grafica el resultado.
- Calcula métricas de calidad del clustering: Silhouette Score, Homogeneity Score, Completeness Score y V-Measure Score.

### `visualize_tsne(representations, labels)`

Visualiza datos de alta dimensión utilizando t-SNE.

**Parámetros:**
- `representations` (np.ndarray): Los datos de alta dimensión a visualizar.
- `labels` (list de int): Las etiquetas verdaderas para cada punto de datos.

**Retorna:**
- Ninguno

**Descripción:**
- Aplica t-SNE para reducir las dimensiones a 2D y grafica el resultado.

### `evaluate_kmeans(representations, true_labels, n_clusters=3)`

Evalúa el rendimiento del clustering k-means.

**Parámetros:**
- `representations` (np.ndarray): Los datos a agrupar.
- `true_labels` (list de int): Las etiquetas verdaderas para cada punto de datos.
- `n_clusters` (int, opcional): El número de clusters para k-means. Por defecto es 3.

**Retorna:**
- `ari` (float): Índice de Rand Ajustado (ARI).
- `silhouette` (float): Silhouette Score.

**Descripción:**
- Realiza el clustering k-means.
- Calcula métricas de calidad del clustering: Índice de Rand Ajustado (ARI) y Silhouette Score.

### `evaluate_pca(representations, true_labels)`

Visualiza datos utilizando PCA y evalúa la varianza explicada.

**Parámetros:**
- `representations` (np.ndarray): Los datos de alta dimensión a visualizar.
- `true_labels` (list de int): Las etiquetas verdaderas para cada punto de datos.

**Retorna:**
- Ninguno

**Descripción:**
- Aplica PCA para reducir las dimensiones a 2D y grafica el resultado.
- Muestra la varianza explicada para los componentes principales.

### `silhouette_score_custom(data, labels)`

Calcula el Silhouette Score para la evaluación de la calidad del clustering.

**Parámetros:**
- `data` (np.ndarray): Los datos utilizados para el clustering.
- `labels` (list de int): Las etiquetas de los clusters.

**Retorna:**
- `float`: Silhouette Score.

### `davies_bouldin_score_custom(data, labels)`

Calcula el Davies-Bouldin Score para la evaluación de la calidad del clustering.

**Parámetros:**
- `data` (np.ndarray): Los datos utilizados para el clustering.
- `labels` (list de int): Las etiquetas de los clusters.

**Retorna:**
- `float`: Davies-Bouldin Score.

### `dunn_index(data, labels)`

Calcula el Dunn Index para evaluar la calidad del clustering.

**Parámetros:**
- `data` (np.ndarray): Los datos utilizados para el clustering.
- `labels` (list de int): Las etiquetas de los clusters.

**Retorna:**
- `float`: Dunn Index.

**Descripción:**
- Mide la proporción de la distancia mínima entre clusters y la distancia máxima dentro de un cluster.

### `calinski_harabasz_score_custom(data, labels)`

Calcula el Calinski-Harabasz Score para la evaluación de la calidad del clustering.

**Parámetros:**
- `data` (np.ndarray): Los datos utilizados para el clustering.
- `labels` (list de int): Las etiquetas de los clusters.

**Retorna:**
- `float`: Calinski-Harabasz Score.

## Ejemplo de Uso

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score, adjusted_rand_score

# Cargar datos de ejemplo
data = load_iris()
X = data.data
y = data.target

# Estandarizar los datos
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Visualizar datos usando PCA
def visualize_pca(X, y):
    pca = PCA(n_components=2)
    X_pca = pca.fit_transform(X)
    plt.scatter(X_pca[:, 0], X_pca[:, 1], c=y, cmap='viridis', s=50)
    plt.title('Visualización PCA')
    plt.show()

visualize_pca(X_scaled, y)

# Evaluar k-means clustering
def evaluate_kmeans(X, y, n_clusters=3):
    kmeans = KMeans(n_clusters=n_clusters, random_state=0)
    y_kmeans = kmeans.fit_predict(X)
    ari = adjusted_rand_score(y, y_kmeans)
    silhouette = silhouette_score(X, y_kmeans)
    print(f"Índice de Rand Ajustado (ARI): {ari:.3f}")
    print(f"Silhouette Score: {silhouette:.3f}")

evaluate_kmeans(X_scaled, y)

# Evaluar t-SNE
def evaluate_tsne(X, y):
    tsne = TSNE(n_components=2, perplexity=30, n_iter=300)
    X_tsne = tsne.fit_transform(X)
    plt.scatter(X_tsne[:, 0], X_tsne[:, 1], c=y, cmap='viridis', s=50)
    plt.title('Visualización t-SNE')
    plt.show()
    
    silhouette_avg = silhouette_score(X, y)
    print(f"Silhouette Score: {silhouette_avg:.3f}")

evaluate_tsne(X_scaled, y)
