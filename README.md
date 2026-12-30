# SenseFire 🌲🔥

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/5ef15558-66fd-406f-8abe-54ac4cbf7991" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Acessar_Projeto-E65100?style=for-the-badge&logo=netlify&logoColor=white)](https://alicesilva2012.github.io/projetoSTEAM/)

> Um sistema conceitual de monitoramento ambiental focado na prevenção e identificação rápida de incêndios florestais por meio de sensores inteligentes.

---

## 💻 Sobre o Projeto

O **SenseFire** é um sistema conceitual de sensores focado na prevenção e identificação rápida de incêndios florestais. O projeto propõe o monitoramento contínuo de temperatura, umidade do ar e presença de fumaça em áreas de risco ambiental, utilizando a tecnologia como aliada na preservação da natureza.

---

## 🌎 Teste meu projeto no seu navegador!

- **SenseFire:** [VEJA ESTE PROJETO NO SEU NAVEGADOR!](https://alicesilva2012.github.io/projetoSTEAM/)

> [!TIP]
> Quer rodar na sua máquina? Veja o passo a passo na seção [Como Executar o Projeto Localmente](#-como-executar-o-projeto-localmente) abaixo.

---

## ⚙️ Funcionalidades

- **Monitoramento Contínuo:** Captura de dados ambientais em tempo real através de sensores distribuídos.
- **Análise de Risco:** Sistema que cruza dados (temperatura, umidade e fumaça) para identificar possíveis focos de incêndio.
- **Sistema de Alerta (App):** Interface na qual moradores e autoridades locais podem visualizar painéis de relatórios sobre suas regiões e registrar denúncias.

---

## 📊 Painel de Monitoramento

O sistema organiza os dados recebidos de forma estruturada para facilitar a leitura dos usuários, destacando anomalias imediatamente:

| Setor Monitorado | Status do Sensor | Temperatura Registrada |
| :--- | :--- | :---: |
| **Setor Norte** | Normal 🟢 | 24°C |
| **Setor Leste** | Normal 🟢 | 26°C |
| **Setor Sul** | **Em Alerta** 🔴 | 39°C |

---

## 🛠️ Tecnologias Utilizadas

Este projeto front-end foi desenvolvido utilizando:
- **HTML5:** Estruturação semântica de todo o conteúdo e tabelas de status.
- **CSS3:** Estilização visual, layout responsivo e componentes de alerta.
- **JavaScript (Vanilla):** Interatividade da página, incluindo o funcionamento do menu de navegação mobile via *toggle*.

---

## 🏗️ Arquitetura

Por ser uma aplicação front-end estática hospedada na **Netlify**, toda a interface e interatividade operam diretamente no navegador em três arquivos principais:

- **Estrutura (`index.html`):** organiza o conteúdo semântico da proposta, as seções explicativas, o painel de monitoramento com tabela de status por setor e os blocos de alerta.
- **Estilo (`style.css`):** controla o layout responsivo, a identidade visual voltada à temática ambiental/alerta e a estilização dos componentes de status (*Normal* / *Em Alerta*).
- **Interatividade (`script.js`):** gerencia a navegação responsiva da página, incluindo a abertura e fechamento do menu mobile via *toggle*.

---

## 🧠 Fluxo da Arquitetura

```mermaid
flowchart LR
    A[🌲 Sensores Conceituais] -->|Temp, Umidade e Fumaça| B[📊 Painel de Monitoramento]
    B -->|Análise de Risco| C{Status do Setor}
    C -->|Normal| D[🟢 Sem Ocorrência]
    C -->|Anomalia| E[🔴 Em Alerta]
    D & E --> F[📱 Interface Web / SenseFire]
```

---

## 📸 Demonstração das Funcionalidades

### 1. Apresentação & Proposta do Sistema
A dobra inicial apresenta o objetivo do **SenseFire**, destacando o uso de sensores inteligentes na prevenção e detecção rápida de incêndios florestais.

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/7b029362-179d-4243-8555-5e363496c4db" />

### 2. Painel de Monitoramento por Setor
Exibe o status ambiental de cada área monitorada (*Normal* ou *Em Alerta*) junto com a temperatura registrada, destacando anomalias imediatamente.

<img width="1440" height="771" alt="image" src="https://github.com/user-attachments/assets/41869b0f-a886-4d84-8e25-bc024482f957" />

### 3. Sistema de Alerta & Navegação Responsiva
Interface adaptada para celular com menu mobile via *toggle*, permitindo que moradores e autoridades consultem informações sobre as regiões com facilidade.

<img width="720" height="1248" alt="image" src="https://github.com/user-attachments/assets/2d24a124-65ff-43e4-a822-42c69f6a5c0c" />

---

## 💡 A Origem da Ideia

A motivação principal para o desenvolvimento deste projeto surgiu do acompanhamento frequente de notícias sobre incêndios florestais. O objetivo foi aplicar os conceitos da metodologia **S.T.E.A.M.** (Ciências, Tecnologia, Engenharia, Artes e Matemática) para criar uma solução viável e de impacto positivo para o meio ambiente.

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
- Um navegador web moderno (Google Chrome, Firefox, Edge, etc.).
- [Git](https://git-scm.com) instalado na máquina.
- Um editor de código como o [VS Code](https://code.visualstudio.com/) (opcional).

### ☕ Passo a Passo

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/AliceSilva2012/projetoSTEAM.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd projetoSTEAM
   ```

3. **Execute a aplicação:**
   - Dê um duplo clique no arquivo `index.html` para abri-lo no navegador, ou
   - Clique com o botão direito no `index.html` e selecione **Open with Live Server**.
  
---

## 📁 Estrutura de Arquivos

```text
projetoSTEAM/
├── index.html   # Estrutura semântica, tabela de status e seções informativas
├── style.css    # Estilização responsiva e componentes de alerta
├── script.js    # Interatividade da página e menu mobile (toggle)
└── README.md
```

---

<div align="center">
  <p>Gostou? Deixa uma estrela no repositório! ⭐️</p>
</div>
