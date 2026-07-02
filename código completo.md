# 🧩 Código Completo (estatisticas.py)
```bash
# 📊 Projeto: Estatísticas Básicas com Python
# 👑 Autora: Queen
# 🧠 Descrição: Calcula média, máximo, mínimo, mediana e variância, e exibe gráficos de barras, linha e histograma.

import statistics
import matplotlib.pyplot as plt

# 🧮 Entrada de dados
numeros = input("Digite uma lista de números separados por espaço: ")
lista = [int(x) for x in numeros.split()]

# 📈 Cálculos estatísticos
media = sum(lista) / len(lista)
maximo = max(lista)
minimo = min(lista)
mediana = statistics.median(lista)
variancia = statistics.variance(lista)

# 🖥️ Exibição dos resultados
print("📊 Média:", media)
print("🔝 Máximo:", maximo)
print("🔻 Mínimo:", minimo)
print("➗ Mediana:", mediana)
print("📈 Variância:", variancia)

# 🎨 Gráfico de Barras
valores = [media, maximo, minimo, mediana, variancia]
nomes = ["Média", "Máximo", "Mínimo", "Mediana", "Variância"]

plt.figure(figsize=(15,5))

plt.subplot(1,3,1)
plt.bar(nomes, valores, color=["skyblue","lightgreen","salmon","violet","orange"], edgecolor="black")
plt.title("📊 Gráfico de Barras", fontsize=12, fontweight="bold")
plt.xlabel("Medidas Estatísticas")
plt.ylabel("Valor")
for i, v in enumerate(valores):
    plt.text(i, v + 0.5, str(round(v,2)), ha="center", fontsize=9)

# 📈 Gráfico de Linha
plt.subplot(1,3,2)
plt.plot(nomes, valores, marker="o", color="blue", linewidth=2)
plt.title("📈 Gráfico de Linha", fontsize=12, fontweight="bold")
plt.xlabel("Medidas Estatísticas")
plt.ylabel("Valor")
for i, v in enumerate(valores):
    plt.text(i, v + 0.5, str(round(v,2)), ha="center", fontsize=9)

# 📉 Histograma
plt.subplot(1,3,3)
plt.hist(lista, bins=5, color="purple", edgecolor="black")
plt.title("📉 Histograma dos Números", fontsize=12, fontweight="bold")
plt.xlabel("Intervalos")
plt.ylabel("Frequência")

plt.tight_layout()
plt.show()

```
