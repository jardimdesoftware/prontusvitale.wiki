# Guia de Testes de Usuário 

> Este documento descreve os testes do sistema do ponto de vista do usuário, utilizando o **método Gherkin**.  
> O foco está em cenários unitários e independentes, cobrindo cada funcionalidade principal do sistema.  
> Detalhes técnicos de implementação são abordados em documentos específicos do Wiki.

---

## Índice
1. [Introdução](#1-introdução)
2. [Objetivo](#2-objetivo)
3. [Escopo](#3-escopo)
4. [Estratégia de Testes](#4-estratégia-de-testes)
5. [Perfis de Usuário](#5-perfis-de-usuário)
6. [Estrutura do Documento](#6-estrutura-do-documento)
7. [Funcionalidades e Cenários](#7-funcionalidades-e-cenários)
    - [7.1 Login no Sistema](#71-login-no-sistema)
    - [7.2 Cadastro de Pacientes](#72-cadastro-de-pacientes)
    - [7.3 Registro Clínico](#73-registro-clínico)

8. [Referências](#8-referências)

---

## 1. Introdução

O objetivo deste guia é fornecer uma visão estruturada de testes que refletem **a experiência real do usuário**.  
Diferente dos testes unitários e de integração já documentados em outras partes do sistema, este documento se concentra em **como o usuário interage com a aplicação** e o que deve acontecer em cada ação.

---

## 2. Objetivo
Este documento tem como objetivo detalhar os **testes de usuário do sistema**, utilizando **cenários Gherkin** para garantir que todas as funcionalidades estejam funcionando conforme esperado.  
O foco está em **cenários unitários**, permitindo que cada teste verifique uma ação ou comportamento isolado do sistema. Além disso:

- ✅ **Corretude:** Garantir que cada funcionalidade atenda ao comportamento esperado pelo usuário.  
- 🛡️ **Robustez:** Verificar que o sistema responda adequadamente a erros e entradas inválidas.  
- ♻️ **Prevenção de regressões:** Garantir que novas versões não quebrem funcionalidades existentes.  
- 📚 **Documentação viva:** Servir como base para comunicação entre negócio, QA e desenvolvimento.


---

## 3. Escopo
- Cobertura: Apenas **funcionalidades do ponto de vista do usuário**.  
- Não abrange: Implementação técnica, integrações internas ou detalhes de backend.  
- Atualização: Cenários devem ser revisados sempre que houver alterações de interface ou processos.

---

## 4. Estratégia de Testes

- **Tipo de Teste:** Testes funcionais de usuário.  
- **Metodologia:** BDD (Behavior Driven Development).  
- **Padrão:** Cenários descritos em **Gherkin (Given – When – Then)**.  
- **Ferramentas:** Pode ser integrado em ferramentas de gestão de testes (ex: Qase, Cucumber, Jira/Xray).  

---

## 5. Perfis de Usuário
- **Médico/Profissional de Saúde/Farmacêutico/Enfermeiro:** Acesso a prontuários, realização de consultas, prescrições, solicitação de exames, emissão de atestados e acompanhamento de tratamentos.
- **Administrador:** Controle total sobre o sistema, incluindo cadastro e gerenciamento de usuários (profissionais) e configurações gerais.

---

## 6. Estrutura do Documento
Cada funcionalidade contém:  
1. **Descrição da Funcionalidade:** Breve resumo do objetivo.  
2. **Cenários Unitários em Gherkin:** Cada cenário foca em **uma ação do usuário**.  
3. **Notas ou Observações (quando necessário):** Informações complementares, restrições ou links para manuais.

Exemplo de estrutura de cenário Gherkin:
```gherkin
Given <contexto inicial>
When <ação realizada pelo usuário>
Then <resultado esperado>
```

---

## 7. Funcionalidades e Cenários

### 7.1 Login no Sistema

**Descrição da Funcionalidade**  
O login é o ponto de entrada do sistema. Ele garante que apenas usuários autorizados — como administradores, recepcionistas, médicos, enfermeiros e demais profissionais de saúde — tenham acesso às funcionalidades correspondentes ao seu perfil. O processo deve validar credenciais (EMAIL e senha), verificar o tipo de perfil e redirecionar o usuário à interface adequada.


#### Cenário 1 – Login bem sucedido ✅

```gherkin
Given <que o usuário está na página de login>
And <possui um EMAIL e senha válidos cadastrados no sistema>
When <ele insere suas credenciais corretamente e clica em "Entrar">
Then <o sistema autentica o usuário>
And <redireciona para o painel inicial correspondente ao seu perfil>
And <exibe mensagem "Login efetuado com sucesso">
```

#### Cenário 2 – Login com credenciais inválidas ✅

```gherkin
Given <que o usuário está na página de login>
When <ele insere EMAIL ou senha incorretos>
Then <o sistema exibe uma mensagem de erro “Email ou senha inválidos. Por favor, tente novamente.”>
And <permanece na tela de login sem conceder acesso>
```

#### Cenário 3 – Logout do sistema ✅

```gherkin
Given <que o usuário está autenticado>
When <ele clica em “Sair” no menu do sistema(ou ícone correspondente)>
Then <o sistema encerra a sessão atual>
And <redireciona o usuário para a tela de login>
```

#### Cenário 4 – Solicitação de redefinição de senha ❌

```gherkin
Given <o usuário está na tela de login>
AND <o usuário esqueceu sua senha>
AND <cessa o link “Esqueci minha senha”>
When <insere o e-mail cadastrado e solicita o código>
Then <o sistema envia um código de verificação para o e-mail informado>
```


**Relação com Requisitos**

| ID    | Requisito Relacionado             | Perfil Envolvido | Prioridade |
|-------|----------------------------------|-----------------|------------|
| RF09  | Cadastro de Usuários             | Todos           | Essencial  |
| RNF02 | Segurança (LGPD, autenticação)  | Todos           | Essencial  |


---
### 7.2 Cadastro de Pacientes

**Descrição da Funcionalidade**  
O cadastro de pacientes permite o registro e a atualização dos dados pessoais, de contato e clínicos dos pacientes atendidos na policlínica ou farmácia. Essas informações são essenciais para o histórico médico e controle de atendimentos. Somente usuários autorizados (como recepcionistas e administradores) podem realizar o cadastro e edição de dados.

#### Cenário 1 – Acessar tela de cadastro de paciente ✅

```gherkin
Given <o usuário está na tela inicial do sistema>
When <ele clica no botão de tela de pacientes>
Then <é conduzido para a tela de pacientes>
And <a tela carrega uma lista de pacientes>
```

#### Cenário 1 – Cadastro bem-sucedido de paciente ❌

```gherkin
Given <que o usuário com permissão acessa o módulo “Cadastro de Pacientes”>
And <preencheu corretamente todos os campos obrigatórios (nome completo e CPF)>
When <ele clica no botão “Salvar”>
Then <o sistema valida as informações inseridas>
And <grava o novo paciente no banco de dados>
And <exibe a mensagem “Paciente cadastrado com sucesso.">
```

#### Cenário 2 –  ❌

```gherkin
Given <>
And <>
When <>
Then <>
And <>
And <>
```



---

### 7.3 Registro Clínico

## 8. Referências