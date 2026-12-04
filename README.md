
# 🤖 Minipa | Robótica Fixa

## Desafio Mini Container com Peças e Paletização

Projeto acadêmico desenvolvido na disciplina de Introdução à
Robótica Fixa, do curso de Engenharia de Robótica da PUC Minas,
em parceria com a Minipa.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Robótica](https://img.shields.io/badge/Robótica-Automação-blue)
![PUC Minas](https://img.shields.io/badge/PUC-Minas-blue)

<div align="center">
  <img src="bancada.jpeg" alt="Banner" width="50%">
</div>

## Sobre o projeto

O projeto consiste em uma linha de produção automatizada
em escala reduzida, utilizando dois braços robóticos
Magician Lite, uma esteira transportadora e um sistema
de visão computacional.

O sistema realiza a identificação, montagem, fechamento
e paletização de mini contêineres de acordo com as cores
das etiquetas.

## Objetivos

- Integrar dois manipuladores robóticos.
- Automatizar a movimentação dos contêineres.
- Implementar o reconhecimento de cores.
- Realizar a montagem e o fechamento das embalagens.
- Organizar os produtos finalizados por meio da paletização.

##  Arquivos do repositório

O repositório reúne os arquivos utilizados no desenvolvimento,
na execução e na documentação do projeto.

| Arquivo | Descrição |
|---|---|
| `README.md` | Documento de apresentação do repositório, contendo os objetivos, funcionamento, tecnologias utilizadas e informações sobre os integrantes. |
| `bancada.jpeg` | Representação esquemática da bancada robótica |
| `camerafinal.json` | Arquivo que armazena os dados utilizados pelo sistema de visão computacional para o reconhecimento das cores das etiquetas dos contêineres. |
| `linha_producao_minipa.py` | Código principal desenvolvido em Python, responsável pelo controle dos dois braços robóticos, movimentação da esteira, seleção dos blocos, fechamento dos contêineres e paletização. |

## Funcionamento

1. Coleta do contêiner vazio pelo robô da garra.
2. Posicionamento sobre a esteira.
3. Reconhecimento da etiqueta pela câmera.
4. Transporte até o robô da ventosa.
5. Seleção e inserção dos blocos coloridos.
6. Colocação da tampa.
7. Inversão do sentido da esteira.
8. Coleta e paletização do produto finalizado.

##  Padrão de cores

| Etiqueta | Primeiro bloco | Segundo bloco |
|----------|----------------|---------------|
| 🔵 Azul | Azul | Vermelho |
| 🔴 Vermelha | Amarelo | Verde |
| 🟡 Amarela | Verde | Azul |
| 🟢 Verde | Vermelho | Amarelo |
| ⚪ Cinza | Azul | Verde |

##  Tecnologias e equipamentos

- Python
- Visão computacional
- Dois robôs Magician Lite
- Garra mecânica
- Ventosa
- Sistema de reconhecimento de cores
- Base de dados JSON

##  Execução

O código foi desenvolvido para o ambiente de programação
da bancada robótica Minipa.

Sua execução depende das bibliotecas de controle dos
manipuladores, da configuração da câmera e da conexão
com os equipamentos físicos.

##  Integrantes

- Arthur Artiaga
- Daniel Reis
- Laila Marques

##  Informações acadêmicas

- Instituição: PUC Minas
- Curso: Engenharia de Robótica
- Disciplina: Introdução à Robótica Fixa
- Professor: Cláudio Dias Campos
- Parceria: Minipa
- Ano: 2026

---

Projeto desenvolvido para fins acadêmicos e educacionais.
