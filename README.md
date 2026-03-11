# Exemplo do uso de Docker utilizando Python + biblioteca Pandas

Este guia demonstra como executar um script Python utilizando a biblioteca Pandas dentro de um container, eliminando a necessidade de instalar Python ou dependências diretamente na sua máquina.

A única coisa necessária é ter o **Docker instalado**.

---

## Arquivos importantes

**Dockerfile**

Define como a imagem Docker será criada, incluindo a imagem base do Python, instalação das dependências e o comando que executa o script.

**requirements.txt**

Lista as bibliotecas Python necessárias para o projeto.  
Neste exemplo, ele contém apenas a biblioteca `pandas`, que será instalada automaticamente durante a criação da imagem.

---

# 📌 O que este projeto faz

Este projeto executa um script Python simples que usa **Pandas** para criar e exibir um DataFrame.

# ▶️ Como rodar o script na sua máquina

Siga os passos abaixo para executar o projeto.

---

## 1️⃣ Instalar o Docker

Primeiro instale o Docker na sua máquina:

https://www.docker.com/get-started

Depois verifique se a instalação funcionou:

```bash
docker --version 
```

## 2️⃣ Clone o repositório do projeto e entre na pasta do projeto

```bash
git clone https://github.com/DuduMiguel/docker-example

cd docker-example
```

## 3️⃣ Construir a imagem Docker

```bash
docker build -t pandas-docker-example .
```

Esse comando irá:

- baixar a imagem base do Python

- instalar a biblioteca Pandas

- copiar o script para dentro da imagem

- preparar o ambiente para execução


## 4️⃣ Executar o container

```bash
docker run --rm pandas-docker-example
```

O Docker irá iniciar um container e executar o script Python.


### 📊 Saída esperada

Ao executar o container, o terminal mostrará algo parecido com:

| index |  nome  | idade |
|-------|--------|-------|
| 0     | Ana    | 23    |
| 1     | João   | 35    |
| 2     | Carlos | 29    |


## ✔️ Pronto

O script foi executado dentro de um container Docker, sem precisar instalar Python ou Pandas na sua máquina.