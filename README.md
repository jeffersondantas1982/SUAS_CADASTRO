# 📋 SUAS_CADASTRO — Sistema de Cadastro SCFV (CRAS / SUAS)

![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue.svg)
![Foco SUAS](https://img.shields.io/badge/Foco-CRAS%20e%20Unidades%20do%20SUAS-009739.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933.svg)
![Armazenamento](https://img.shields.io/badge/Dados-Excel%20Local%20(.xlsx)-217346.svg)
<!-- Após vincular a release v1.0.0 ao Zenodo, substitua XXXXXXX pelo número do seu DOI e descomente a linha abaixo:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

O **SUAS_CADASTRO** é um sistema web **gratuito e de código aberto** para cadastro e gestão de participantes do **Serviço de Convivência e Fortalecimento de Vínculos (SCFV)** no âmbito do **Sistema Único de Assistência Social (SUAS)**.

Implantado em produção no **CRAS da cidade de Santo Amaro do Maranhão**, o sistema foi projetado para ser extremamente leve e de implantação imediata — operando **100% em rede local** com armazenamento direto em planilhas Excel (`.xlsx`), sem exigir servidor de banco de dados dedicado, licenças pagas ou conexão permanente com a internet — permitindo replicação gratuita em qualquer CRAS ou Secretaria Municipal de Assistência Social do país.

---

## 🎯 Principais Funcionalidades

- ✅ **5 Formulários Especializados do SCFV**: Hitbox, Ballet, Karatê, Grupo de Idosos e Treino Funcional, com campos condicionais (responsável legal, programas sociais, deficiência, tamanho de camisa).
- ✅ **Validação e Máscaras Automáticas**: Validação matemática de **CPF** (dígitos verificadores), formato de e-mail e máscaras automáticas para **CPF**, **Telefone** e **NIS**.
- ✅ **Armazenamento Portável em Excel (`.xlsx`)**: Persistência local via `ExcelJS` (`data/cadastros.xlsx`, com uma aba por modalidade) e `SheetJS` (`data/users.xlsx`), facilitando auditoria, relatórios e backup sem SGBD complexo.
- ✅ **Painel Administrativo e Estatísticas em Tempo Real**: Totalizadores por atividade, busca rápida, edição, exclusão controlada e impressão de ficha individual pronta para PDF/papel (`views/print.html`).
- ✅ **Controle de Acesso por Perfil**: Gestão dedicada de usuários (`Administrador` com acesso total e `Operador` para cadastro, consulta e impressão).
- ✅ **Exportação Completa**: Download em 1 clique da planilha Excel consolidada para prestação de contas e gestão do CRAS.

---

## 💻 Requisitos Mínimos de Hardware, Software e Rede

### Computador Servidor (Recepção / Coordenação do CRAS)
| Item | Mínimo | Recomendado |
| :--- | :--- | :--- |
| **Processador** | Dual-Core 1.8 GHz | Dual-Core / Quad-Core 2.0 GHz+ |
| **Memória RAM** | 2 GB | 4 GB ou superior |
| **Armazenamento** | 200 MB livres | 1 GB livre |
| **Sistema Operacional** | Windows 10/11 ou Linux | Windows 10/11 ou Ubuntu LTS |
| **Software Base** | [Node.js](https://nodejs.org/) v16+ (LTS recomendada) | Node.js v18/v20 LTS |

### Estações Clientes e Rede
- **Estações de Atendimento:** Qualquer computador ou tablet na rede local com navegador moderno (Chrome, Edge ou Firefox).
- **Rede Local (LAN):** Para acesso por outros computadores do CRAS, configure IP fixo no computador servidor e libere a porta **TCP `3000`** no Firewall local. O sistema também funciona perfeitamente em modo local (*standalone*) em um único computador sem internet.

---

## 🔒 Segurança e Conformidade LGPD no CRAS / SUAS

Por tratar dados pessoais e socioassistenciais de cidadãos e famílias (incluindo menores de idade, CPF, RG, NIS, endereço, participação em programas sociais e informações sobre deficiência — **LGPD, Lei nº 13.709/2018**):

1. **Operação Exclusiva em Rede Local:** Os dados permanecem integralmente no computador/intranet do CRAS (`data/cadastros.xlsx`), sem envio a servidores externos ou nuvem de terceiros.
2. **Troca Imediata das Senhas Padrão:** Ao implantar o sistema, faça login como `admin` e altere imediatamente as credenciais padrão (`admin` / `admin123` e `operador` / `operador123`) no menu **Gerenciar Usuários**.
3. **Princípio do Menor Privilégio:** Conceda o perfil **`Operador`** aos técnicos/digitadores (apenas cadastro, consulta e impressão) e restrinja o perfil **`Administrador`** (exclusão de registros e gestão de usuários) à coordenação do CRAS.
4. **Guarda e Backup das Planilhas:** Mantenha a pasta `data/` com acesso restrito no sistema operacional e realize backups periódicos em mídia protegida do setor.

---

## 📦 Instalação Local (Passo a Passo Enxuto)

1. **Clone ou baixe o repositório:**
   ```bash
   git clone https://github.com/jeffersondantas1982/SUAS_CADASTRO.git
   cd SUAS_CADASTRO
   ```
2. **Instale as dependências** (no terminal ou dando duplo clique em `INSTALAR.BAT` no Windows):
   ```bash
   npm install
   ```
3. **Inicie o servidor** (via `START.BAT` no Windows ou comando abaixo):
   ```bash
   npm start
   ```
4. **Acesse no navegador:**
   - **Página Inicial / Formulários:** `http://localhost:3000`
   - **Login / Painel Administrativo:** `http://localhost:3000/login` (ou `http://localhost:3000/views/admin.html`)
   - **Demais estações da rede do CRAS:** substitua `localhost` pelo IP do servidor (ex.: `http://192.168.1.10:3000`).

> [!NOTE]
> Para guias detalhados de uso diário, instalação no Windows e personalização de logotipos do município/CRAS, consulte:
> - 📖 [**Manual do Usuário**](MANUAL_USUARIO.md)
> - 🛠️ [**Manual de Instalação**](MANUAL_INSTALACAO.md)
> - 🖼️ [**Instruções de Logotipos Institucionais**](INSTRUCOES_LOGOS.md)

---

## 🏗️ Estrutura do Projeto

```text
SUAS_CADASTRO/
├── data/
│   ├── cadastros.xlsx          # Planilha consolidada com abas por modalidade do SCFV
│   └── users.xlsx              # Credenciais e perfis de acesso (admin / operador)
├── public/
│   ├── css/style.css           # Estilos responsivos
│   ├── img/                    # Logotipos institucionais personalizáveis
│   └── js/form.js              # Validações (CPF, e-mail) e máscaras (CPF, NIS, telefone)
├── views/
│   ├── index.html              # Tela inicial e indicadores por modalidade
│   ├── login.html              # Autenticação
│   ├── admin.html              # Painel Administrativo (busca, edição, exportação)
│   ├── users.html              # Gerenciamento de Usuários (Administrador / Operador)
│   ├── print.html              # Ficha individual formatada para impressão/PDF
│   └── [hitbox|ballet|karate|idosos|funcional].html
├── server.js                   # Servidor Node.js / Express e rotas da API
├── INSTALAR.BAT / START.BAT    # Atalhos de instalação e execução no Windows
└── package.json                # Dependências (Express, ExcelJS, XLSX, CORS)
```

---

## 📚 Como Citar este Software

Se você utilizar ou adaptar o **SUAS_CADASTRO** em seu CRAS, Secretaria de Assistência Social ou trabalho acadêmico, utilize a referência abaixo (também disponível no botão **"Cite this repository"** do GitHub via [`CITATION.cff`](CITATION.cff)):

### Padrão ABNT (NBR 6023:2018)
> DANTAS, Jefferson Carvalho. **SUAS_CADASTRO (SCFV)**: Sistema Aberto de Cadastro e Gestão do Serviço de Convivência e Fortalecimento de Vínculos para Unidades CRAS do SUAS. Versão 1.0.0. Santo Amaro do Maranhão: CRAS; Zenodo, 2026. Software. Disponível em: https://github.com/jeffersondantas1982/SUAS_CADASTRO. DOI: `https://doi.org/10.5281/zenodo.XXXXXXX` *(substituir após emissão do DOI no Zenodo)*.

### BibTeX
```bibtex
@software{dantas_2026_suas_cadastro,
  author       = {Dantas, Jefferson Carvalho},
  title        = {{SUAS\_CADASTRO (SCFV): Sistema Aberto de Cadastro e Gestão do Serviço de Convivência e Fortalecimento de Vínculos para Unidades CRAS do SUAS}},
  version      = {1.0.0},
  year         = {2026},
  publisher    = {Zenodo},
  url          = {https://github.com/jeffersondantas1982/SUAS_CADASTRO},
  doi          = {10.5281/zenodo.XXXXXXX}
}
```

---

## 👨‍💻 Autor e Contexto Institucional

- **Desenvolvedor:** Jefferson Carvalho Dantas — ORCID: [0000-0002-1446-3896](https://orcid.org/0000-0002-1446-3896)
- **Implantação em Produção:** **CRAS — Santo Amaro do Maranhão** (Sistema Único de Assistência Social — SUAS)
- **Repositório Oficial:** [github.com/jeffersondantas1982/SUAS_CADASTRO](https://github.com/jeffersondantas1982/SUAS_CADASTRO)

---

## ⚖️ Licença

Este projeto é distribuído sob a licença **MIT** — veja o arquivo [LICENSE](LICENSE) para detalhes. Qualquer CRAS ou município pode instalar, utilizar e adaptar o sistema livremente, mantendo os créditos de autoria.
