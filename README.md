# Prontuário Psicológico

**Sistema web para organização de pacientes, registros de evolução, agendamentos e rotinas administrativas de profissionais de Psicologia.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![License](https://img.shields.io/badge/status-em_desenvolvimento-orange)]()

O **Prontuário Psicológico** é uma aplicação web desenvolvida para centralizar informações e rotinas relacionadas ao acompanhamento psicológico. O projeto reúne recursos de gestão de pacientes, registros de evolução, agendamentos, serviços configuráveis e administração da identidade da aplicação.

Além da organização dos atendimentos, o sistema contempla recursos para gerenciamento de consentimentos, documentos em PDF e operações administrativas relacionadas à privacidade e aos dados cadastrados.

> **Status:** projeto em desenvolvimento. Consulte as funcionalidades disponíveis na versão atual antes de considerar o uso em um ambiente profissional.

## Funcionalidades

### Gestão de pacientes e atendimentos

- Cadastro e gerenciamento de pacientes.
- Registro de evoluções com editor de texto rico.
- Organização de agendamentos.
- Configuração de serviços oferecidos.

### Consentimento e documentos

- Gerenciamento de consentimentos.
- Registro de snapshots dos consentimentos, preservando o conteúdo associado ao registro.
- Fluxo de revogação de consentimento.
- Geração de documentos em PDF.
- Modelos de documentos e textos relacionados à LGPD configuráveis pelo painel administrativo.

### Painel administrativo

- Configuração da identidade da aplicação.
- Personalização de marca, logotipo e cores.
- Gerenciamento de textos globais.
- Administração de modelos relacionados à LGPD.
- Gerenciamento da equipe.
- Recursos de backup e restauração.
- Limpeza seletiva de dados.

### Validações e integridade

- Validações para operações da aplicação.
- Tratamento de erros relacionados à quota de armazenamento.
- Rollback em operações que falham por limite de armazenamento, conforme os fluxos implementados.

## Tecnologias

| Tecnologia | Utilização |
|---|---|
| React 19 | Interface da aplicação |
| TypeScript 6 | Tipagem estática |
| Vite 8 | Desenvolvimento e build |
| React Router 7 | Navegação |
| Zustand 5 | Gerenciamento de estado |
| Tailwind CSS 4 | Estilização |
| Lucide React | Ícones |
| date-fns 4 | Manipulação de datas |
| js-cookie | Gerenciamento de cookies |
| Playwright | Testes automatizados |
| Oxlint | Análise estática e lint |

## Demonstração

Acesse a aplicação:

**[psipront.vercel.app](https://psipront.vercel.app/)** · Página no portal: **[tyagoalves.github.io/projetos/prontuario-para-psicologos](https://tyagoalves.github.io/projetos/prontuario-para-psicologos/)**

![Painel principal do Prontuário Psicológico com dados fictícios](screenshots/painel.png)

> Captura gerada com dados 100% fictícios em ambiente local no navegador. Na demo, clique em **Cadastrar-se** para criar um perfil fictício e explorar o painel.

## Executando localmente

### Pré-requisitos

- Node.js compatível com as dependências do projeto.
- npm.
- Git.

### Instalação

```bash
git clone https://github.com/TyagoAlves/Prontuario-para-Psiclogos.git

cd Prontuario-para-Psiclogos

npm install
```

### Ambiente de desenvolvimento

```bash
npm run dev
```

O Vite exibirá no terminal o endereço local para acessar a aplicação.

### Build de produção

```bash
npm run build
```

Os arquivos gerados serão disponibilizados no diretório `dist/`.

### Verificações e testes

```bash
# Verificação de tipos
npm run typecheck

# Análise estática
npm run lint

# Testes automatizados
npm test

# Testes do painel administrativo
npm run test:admin

# Pipeline local de qualidade
npm run ci
```

O script `ci` executa verificação de tipos, lint e build. Os testes automatizados são executados separadamente.

## Privacidade e proteção de dados

O projeto contempla funcionalidades relacionadas ao gerenciamento de consentimentos, documentos e operações administrativas de dados, considerando a importância da privacidade no contexto da Psicologia.

Entretanto, a existência desses recursos **não representa, por si só, uma certificação ou garantia de conformidade integral com a LGPD**.

A utilização de sistemas que armazenam informações pessoais e dados sensíveis exige avaliação técnica, organizacional e jurídica. Antes de utilizar a aplicação com dados reais, é necessário verificar os mecanismos de armazenamento, controle de acesso, autenticação, proteção de dados, backups, retenção e descarte.

**Não utilize dados reais de pacientes em ambientes de teste ou demonstração.**

## Objetivos do projeto

Este projeto também funciona como aplicação prática de desenvolvimento de software, explorando:

- Construção de interfaces com React e TypeScript.
- Organização de fluxos de gestão e administração.
- Gerenciamento de estado em aplicações web.
- Validação e integridade de operações.
- Automação de testes com Playwright.
- Recursos de documentação e geração de PDF.
- Implementação de funcionalidades relacionadas à privacidade e ao consentimento.

## Licença

Consulte as informações de licenciamento disponíveis no repositório antes de reutilizar, distribuir ou modificar o projeto.

---

Desenvolvido por **[Tyago Alves](https://github.com/TyagoAlves)**.
