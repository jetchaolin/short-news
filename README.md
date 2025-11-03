# Short News

<div align="left">
 <img src="https://img.shields.io/badge/Status-On Hold-yellow" alt="Status">
 <img src="https://img.shields.io/badge/Ruby-3.4.5-red" alt="Java">
 <img src="https://img.shields.io/badge/Rails-8.0.1-pink" alt="Java">
 <img src="https://img.shields.io/badge/SQLite-3-green" alt="Java">
</div>

## **Pré-requisitos**
- [`Yarn`](#modo-de-instalação)
- [`Ruby`](#modo-de-instalação)
- [`Rails`](#modo-de-instalação)
- [`Tailwind`](#modo-de-instalação)
## **Resumo**
Esse é um projeto que visava por em prática aprendizados recentes e experimentar tecnologias que era novas para mim como Tailwind.
Durante o curso do desenvolvimento vim a conhecer a gem devise que veio a se tornar um dos objetos de estudo.
Além disso, também na mesma época conheci a técnica de internacionalização I18N e aproveitei para utilizar.


## **MODO DE INSTALAÇÃO**

### Instale o `Yarn` na sua máquina

Você pode conferir o site no [link](https://classic.yarnpkg.com/lang/en/docs/install/#debian-stable) para mais informações.

Rode o seguinte comando no terminal.
```sh
npm install --global yarn # Ou npm i -g yarn
```

### **Baixe o repositório com os exercícios**

```sh
# Clone o repositório para sua máquina

git clone https://github.com/jetchaolin/short-news.git # Https

git clone https://github.com/jetchaolin/short-news.git # Ssh

# Navegue até a pasta do exercício
cd short-news/
```

## Baixando as dependências

Dentro pasta do projeto rode o seguinte comando no seu terminal.
```sh
bundle install # Ou bundle
```

## Criando o Database

Rode o seguinte comando no seu terminal.
```sh
rails db:setup
```
Para fins de demonstração o banco será populado com lorem ipsum

## Iniciando a applicação

Após seguir os passos acima.

```sh
bin/dev
```

Você pode acessar a applicação no seguinte [endereço](http://localhost:3000).
