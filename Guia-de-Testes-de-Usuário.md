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
    - [7.2 Triagem](#72-triagem)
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
O login é o ponto de entrada do sistema. Ele garante que apenas usuários autorizados — como administradores, recepcionistas, médicos, enfermeiros e demais profissionais de saúde — tenham acesso às funcionalidades correspondentes ao seu perfil.  
O processo deve validar credenciais (EMAIL e senha), verificar o tipo de perfil e redirecionar o usuário à interface adequada.

---

#### Cenário 1 – Login bem sucedido

```gherkin
Given <que o usuário está na página de login>
And <possui um EMAIL e senha válidos cadastrados no sistema>
When <ele insere suas credenciais corretamente e clica em "Entrar">
Then <o sistema autentica o usuário>
And <redireciona para o painel inicial correspondente ao seu perfil>
```



### 7.2 Triagem
### 7.3 Registro Clínico

## 8. Referências