# NeuroLab Center 🧠

Sistema web para clínica neurológica com site público, área do paciente, agendamento online, painel administrativo, API em Flask e banco de dados MySQL.

---

## 📁 Estrutura de Arquivos

```
NeuroLabCenter/
│
├── index.html                 ← Entrada rápida (redireciona para o site)
│
├── site/                      ← Páginas HTML do site público
│   └── paginas/
│       └── index.html         ← Página inicial real do site
│
├── recursos/                  ← Assets do frontend
│   ├── css/                   ← Estilos
│   ├── js/                    ← Scripts do site e da área do paciente
│   ├── imagens/                ← Imagens e ícones
│   └── bootstrap/              ← Bootstrap local (sem CDN)
│
├── servidor/                   ← API Flask
│   ├── app.py                  ← Ponto de entrada da aplicação
│   ├── requirements.txt        ← Dependências Python
│   └── banco_de_dados/
│       └── criar_banco.py      ← Script de criação do schema MySQL
│
├── api-do-chatbot/              ← Microserviço Node.js do chatbot
│
├── documentacao/                ← Guias de instalação, manutenção e apresentação
│
└── scripts/                     ← Scripts auxiliares
```

---

## 🚀 Como rodar

### Site (frontend estático)
Abra o arquivo `index.html` na raiz — ele redireciona automaticamente para:
```text
site/paginas/index.html
```

### Servidor Flask (API)
```bash
python -m pip install -r servidor/requirements.txt
python -m servidor.banco_de_dados.criar_banco
python -m servidor.app
```

### Chatbot (opcional)
```bash
cd api-do-chatbot
npm install
npm start
```

---

## 🧩 Módulos do sistema

| Módulo | Descrição |
|---|---|
| Site público | Páginas institucionais e informativas da clínica |
| Área do paciente | Acesso a agendamentos e dados pessoais |
| Agendamento | Marcação de consultas integrada à API |
| Painel administrativo | Gestão de pacientes, horários e conteúdo |
| API (Flask) | Backend e regras de negócio |
| Chatbot | Atendimento automatizado (Node.js) |

---

## 🔧 Stack

| Camada | Tecnologia |
|---|---|
| Backend | Python / Flask |
| Banco de dados | MySQL |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Chatbot | Node.js |

---

## 📦 Pré-requisitos

- Python 3.10+
- MySQL 8+
- Node.js 18+ (apenas para o chatbot)

---

## 📐 Regra de manutenção

Nenhum arquivo principal deve ultrapassar **550 linhas**. Quando um arquivo crescer demais, divida por responsabilidade, seguindo a separação de camadas já existente (site / recursos / servidor / chatbot).

---

## 📚 Documentação

Guias detalhados de instalação, manutenção e apresentação estão em [`documentacao/`](./documentacao).

---

## 📄 Licença

Defina aqui a licença do projeto (ex.: MIT, uso interno, proprietário).
