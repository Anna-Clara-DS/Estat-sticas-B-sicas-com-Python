# 📊  Projeto: Estatísticas Básicas com Python
## 📋  Descrição
Este projeto em Python calcula estatísticas fundamentais de uma lista de números fornecida pelo usuário:

🔹 Média

🔹 Máximo

🔹 Mínimo

🔹 Mediana

🔹 Variância

Além disso, permite gerar visualizações gráficas com a biblioteca Matplotlib, tornando os resultados mais intuitivos e visuais.

---
# 🚀  Funcionalidades
📥 Entrada de dados pelo usuário.

🧮 Cálculo automático de estatísticas.

🖥️ Exibição dos resultados no terminal.

🎨 Visualização gráfica (barras, linhas e histogramas).

## 🧰 Pré-requisitos
Antes de executar o projeto, você precisa ter instalado:

🐍 Python 3.8+

📦 pip (gerenciador de pacotes do Python)

📊 Matplotlib

---

## ⚙️ Instalação

```bash
# 🔽 Clone o repositório
git clone https://github.com/seuusuario/estatisticas-python.git

# 📂 Acesse a pasta do projeto
cd estatisticas-python

# 📦 Instale as dependências
python -m pip install matplotlib
```
## 🧩 Código Principal (estatisticas.py)
```bash
import statistics

# Programa para calcular média, máximo, mínimo, mediana e variância
numeros = input("Digite uma lista de números separados por espaço: ")
lista = [int(x) for x in numeros.split()]

media = sum(lista) / len(lista)
maximo = max(lista)
minimo = min(lista)
mediana = statistics.median(lista)
variancia = statistics.variance(lista)

print("📊 Média:", media)
print("🔝 Máximo:", maximo)
print("🔻 Mínimo:", minimo)
print("➗ Mediana:", mediana)
print("📈 Variância:", variancia)

```
## 🎨 Adicionando Gráficos
Para visualizar os resultados, insira logo abaixo dos cálculos:
```bash
import matplotlib.pyplot as plt

valores = [media, maximo, minimo, mediana, variancia]
nomes = ["Média", "Máximo", "Mínimo", "Mediana", "Variância"]

plt.figure(figsize=(8,5))
plt.bar(nomes, valores, color=["skyblue","lightgreen","salmon","violet","orange"], edgecolor="black")
plt.title("📊 Estatísticas dos Números", fontsize=14, fontweight="bold")
plt.xlabel("Medidas Estatísticas")
plt.ylabel("Valor")

for i, v in enumerate(valores):
    plt.text(i, v + 0.5, str(round(v,2)), ha="center", fontsize=10)

plt.show()

```
## 📊 Outras Visualizações

📈 Gráfico de linha:
```bash
plt.plot(nomes, valores, marker="o", color="blue")
plt.show()

```
📉 Histograma:
```bash
plt.hist(lista, bins=5, color="purple", edgecolor="black")
plt.show()

```
## ▶️ Como Executar
```bash
python estatisticas.py

```
Digite os números separados por espaço (ex.: 10 20 30 40 50) e veja os resultados no terminal e o gráfico na tela.


## 📂 Estrutura do Projeto
```bash
estatisticas-python/
│
├── estatisticas.py   # 🧩 Código principal
├── README.md         # 📖 Documentação do projeto
└── requirements.txt  # 📦 Dependências (Matplotlib)

```
## 💡 Dicas

⚡ Use ambiente virtual (venv) para organizar dependências.

📝 Documente seus testes e exemplos no GitHub.

🚫 Adicione um arquivo .gitignore para evitar subir arquivos desnecessários.



## 🏁 Próximos Passos

➕ Adicionar cálculo de desvio padrão e coeficiente de variação.

🖼️ Criar interface gráfica com Tkinter.

📸 Publicar prints dos gráficos no GitHub.

📂 Explorar datasets reais com Pandas.

## 📦 requirements.txt

Para facilitar a instalação automática das dependências, crie um arquivo chamado requirements.txt com o seguinte conteúdo:
```bash
matplotlib

```
Depois, basta rodar:
```bash
python -m pip install -r requirements.txt

```




