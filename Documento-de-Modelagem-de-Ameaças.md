# Modelagem de Ameaças

# 1. Introdução

Este documento descreve a modelagem de ameaças para o sistema, com foco na proteção de sua API e integração com o frontend. A abordagem utilizada é baseada no modelo STRIDE, que categoriza diferentes tipos de ameaças e propõe estratégias de mitigação. O objetivo é identificar pontos vulneráveis da aplicação e definir medidas preventivas que garantam a segurança e integridade dos dados e funcionalidades.

---

# 2. Identificação dos Componentes do Sistema

O sistema é composto pelos seguintes componentes principais:

- **Frontend**: Aplicação web acessada por usuários finais. Responsável pela interface e interação com o usuário.
- **API**: Responsável por tratar requisições, aplicar regras de negócio, orquestrar serviços e gerenciar dados.
- **Banco de Dados**: Armazena os dados persistentes da aplicação.

A comunicação entre frontend e API é realizada via HTTPS, com autenticação baseada em tokens JWT.

---

# 3. Análise de Ameaças

## 3.1 Modelo STRIDE

O modelo STRIDE é uma metodologia de identificação de ameaças desenvolvida pela Microsoft. Ele categoriza ameaças de acordo com a tabela a seguir:

| Ameaça                    | Descrição |
|---------------------------|-----------|
| **Spoofing**              | Quando um atacante finge ser outro usuário ou sistema, obtendo acesso indevido. |
| **Tampering**             | Modificação maliciosa de dados, seja em trânsito ou armazenados. |
| **Repudiation**           | Quando uma ação realizada não pode ser atribuída a um agente, dificultando rastreamento. |
| **Information Disclosure**| Exposição de informações sensíveis para usuários não autorizados. |
| **Denial of Service (DoS)** | Tornar um serviço indisponível, geralmente por sobrecarga. |
| **Elevation of Privilege**| Acesso indevido a funcionalidades além do nível de permissão do usuário. |

---

## 3.2 Ameaças e Mitigações

### API

| Ameaça                    | Possível Vetor                                                                  | Mitigação Proposta |
|---------------------------|----------------------------------------------------------------------------------|---------------------|
| **Spoofing**              | Requisições forjadas com credenciais roubadas.                                  | Autenticação via JWT; validação de identidade e escopos. |
| **Tampering**             | Manipulação de payloads para alterar dados ou burlar lógica.                     | Validação de entrada; uso de DTOs; sanitização dos dados. |
| **Repudiation**           | Usuário nega ter realizado ações sensíveis.                                      | Registro detalhado de logs (IP, token, timestamp). |
| **Information Disclosure**| Dados sensíveis expostos em endpoints ou mensagens de erro.                      | Uso de HTTPS; controle de permissões; mascaramento de dados. |
| **Denial of Service**     | Envio massivo de requisições para sobrecarregar a API.                           | Rate limiting; throttling; monitoração ativa. |
| **Elevation of Privilege**| Usuário comum tenta acessar rotas administrativas ou dados restritos.            | Autorização baseada em roles; checagem explícita por endpoint. |

### Frontend

| Ameaça                    | Possível Vetor                                                                  | Mitigação Proposta |
|---------------------------|----------------------------------------------------------------------------------|---------------------|
| **Spoofing**              | Usuário simula outro cliente através de manipulação local.                       | Uso de tokens seguros e não expor informações sensíveis no client-side. |
| **Tampering**             | Modificação do código cliente ou do payload antes do envio.                      | Uso de ferramentas de build para ofuscação; validação server-side. |
| **Repudiation**           | Ações críticas realizadas sem rastreabilidade.                                   | Comunicação com a API com identificação do usuário; logs no backend. |
| **Information Disclosure**| Exibição de dados sensíveis no navegador ou armazenamento local inseguro.        | Evitar armazenamento de dados sensíveis no localStorage; controlar visibilidade. |
| **Denial of Service**     | Scripts que disparam múltiplas chamadas à API.                                   | Debounce/throttle no client; proteção na API. |
| **Elevation of Privilege**| Interface exibe opções que o usuário não deveria ver.                            | Controle de acesso na renderização e principalmente na API. |

---
# 4. Diagrama de Ameaças
## 4.1 Diagrama
![Captura de tela de 2025-04-15 21-38-39](https://github.com/user-attachments/assets/bd2cb4e2-5cc0-4de2-a578-81b76d8ac789)

## 4.2 Ameaças Usuário
### 4.2.1 Uso indevido de credenciais (token roubado)
 * **Tipo:** Spoofing
 * **Descrição:** Se o usuário cair em phishing ou malware, o token JWT pode ser roubado e usado por um atacante.
 * **Mitigação:** MFA (autenticação em dois fatores); expiração curta de tokens; uso de refresh tokens com controle de sessão.
## 4.3 Ameaças Front End
### 4.3.1 Exposição de dados sensíveis no navegador
 * **Tipo:** Information Disclosure
 * **Descrição:** Dados pessoais ou clínicos podem ser armazenados em localStorage, cookies inseguros, ou exibidos no HTML.
 * **Mitigação:** Não armazenar dados sensíveis no client; mascarar dados na exibição.
### 4.3.2 Manipulação do código do client
 * **Tipo:** Tampering
 * **Descrição:** Atacantes podem inspecionar, alterar scripts no navegador e modificar requisições.
 * **Mitigação:** Ofuscação de código; validação total no backend.
### 4.3.3 Falta de controle de interface
 * **Tipo:** Elevation of Privilege
 * **Descrição:** Botões ou rotas visíveis para todos, mesmo para usuários sem permissão.
 * **Mitigação:** Controle de visibilidade no frontend por role; reforçar no backend.
### 4.3.4 Execução de chamadas abusivas
 * **Tipo:** Denial of Service
 * **Descrição:** Um script pode fazer múltiplas chamadas à API a partir do browser.
 * **Mitigação:** Debounce/throttle no client + rate limiting no backend.

## 4.4 Ameaças Back End
### 4.4.1 Requisições com tokens inválidos ou forjados
 * **Tipo:** Spoofing
 * **Descrição:** Ataques tentam usar JWT inválidos, vencidos ou com payload adulterado.
 * **Mitigação:** Verificação da assinatura JWT e do tempo de expiração; autenticação robusta.
### 4.4.2 Manipulação de payloads para burlar regras
 * **Tipo:** Tampering
 * **Descrição:** Alguém pode enviar dados modificados, tentando contornar regras (ex: alterar ID de paciente).
 * **Mitigação:** DTOs, schemas de validação (pydantic, Joi, etc); validações lógicas no backend.
### 4.4.3 Falta de rastreabilidade nas ações
 * **Tipo:** Repudiation
 * **Descrição:** Sem logs, o sistema não consegue provar quem fez o quê.
 * **Mitigação:** Logging completo (userID, IP, ação, timestamp); uso de ferramentas como ELK.
### 4.4.4 Exposição de dados via endpoints
 * **Tipo:** Information Disclosure
 * **Descrição:** Endpoints mal protegidos retornam dados sensíveis sem controle de acesso.
 * **Mitigação:** Controle de escopo/role por endpoint; uso de serializadores que omitem dados sensíveis.
### 4.4.5 Ataques de sobrecarga (API abuse)
 * **Tipo:** Denial of Service
 * **Descrição:** Envio massivo de requisições pode derrubar a API.
 * **Mitigação:** Rate limiting, uso de WAF, detecção de padrões de abuso.
### 4.4.6 Usuários acessando rotas administrativas
 * **Tipo:** Elevation of Privilege
 * **Descrição:** Requisições diretas à API tentando acessar ações de admin.
 * **Mitigação:** Middleware de autorização com base em roles; segregação de rotas sensíveis.

## 4.5 Ameaças Banco de Dados
### 4.5.1 Injeção de SQL
 * **Tipo:** Tampering
 * **Descrição:** Inputs maliciosos tentam alterar consultas no banco.
 * **Mitigação:** ORM seguro; uso de parâmetros em vez de string concat; validação rigorosa de inputs.
### 4.5.2 Leitura de dados não autorizada
 * **Tipo:** Information Disclosure
 * **Descrição:** Consultas retornando mais dados que o necessário, ou acessos sem restrição.
 * **Mitigação:** Políticas de acesso baseadas em escopo; limitar o que é retornado por consulta.
### 4.5.3 Apagamento ou alteração maliciosa de dados
 * **Tipo:** Tampering
 * **Descrição:** Ataques internos ou falhas que modificam dados críticos sem registro.
 * **Mitigação:** Controle de acesso forte; logs de alteração; backups regulares.
### 4.5.4 Falta de rastreabilidade nas operações do banco
 * **Tipo:** Repudiation
 * **Descrição:** Sem auditoria, ações no banco não são rastreáveis.
 * **Mitigação:** Habilitar logging/auditoria no banco (como PostgreSQL audit extension); controlar acesso administrativo.
# 5. Conclusão

A modelagem de ameaças permite antever riscos de segurança e aplicar estratégias preventivas desde as fases iniciais do desenvolvimento. A adoção do modelo STRIDE auxilia na categorização de vulnerabilidades e direcionamento de ações para mitigá-las. A segurança do sistema depende de práticas contínuas de revisão, monitoramento e atualização dos mecanismos de proteção.

