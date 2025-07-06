# 🧪 Plano de Testes – Casos de Uso da API Prontus Vitale

## 1. Introdução

Este documento descreve a estratégia e o plano de testes para a **camada de Casos de Uso (Use Cases)** da aplicação **API Prontus Vitale**.  
O objetivo é validar toda a **lógica de negócio**, **regras** e **fluxos de trabalho** do sistema de prontuário eletrônico de forma sistemática e automatizada, assegurando a **qualidade e robustez** da API.

---
### 📌 Observação sobre Detalhamento dos Casos de Teste

> Os **detalhamentos específicos de cada caso de teste** (como dados de entrada, mocks, condições de verificação e assertivas) **não serão descritos neste documento**.  
> 
> Em vez disso, seguirão o princípio de **documentação executável**, estando presentes diretamente no **código-fonte dos testes automatizados**, com nomes de métodos autoexplicativos e estrutura clara (padrão Arrange–Act–Assert).  
> 
> Essa abordagem garante:
> 
> - ✳️ **Precisão** – Os testes documentam exatamente o comportamento real implementado;
> - 🔄 **Atualização contínua** – Sempre refletem o estado atual do sistema, evitando divergência entre código e documentação;
> - 📐 **Legibilidade técnica** – Desenvolvedores e revisores podem compreender rapidamente os fluxos testados diretamente no repositório;
> - 💡 **Apoio ao TDD/BDD** – Favorece uma cultura de testes como especificação viva do sistema.
---

## 2. Objetivos dos Testes

- ✅ **Corretude**: Validar se cada caso de uso executa corretamente a lógica de negócio nos cenários de sucesso.  
- 🛡️ **Robustez**: Garantir que o sistema lida adequadamente com entradas inválidas e erros de negócio (ex: CPF duplicado, paciente inexistente).  
- ♻️ **Prevenção de Regressão**: Permitir execução contínua dos testes automatizados para garantir estabilidade do sistema com novas mudanças.  
- 📚 **Documentação Viva**: Usar os testes como documentação executável do comportamento esperado da aplicação.

---

## 3. Escopo dos Testes

### 3.1 Em Escopo

O foco será a camada de **Casos de Uso**, testada de forma isolada. Dependências externas como **Gateways** e **Repositories** serão substituídas por **Mocks**.

**Lógicas a serem testadas:**

- Validação de dados de entrada (ex: CPF, datas)
- Fluxo de criação, atualização e busca de entidades
- Regras de negócio específicas (ex: médico inativo não pode receber agendamento)
- Orquestração de chamadas a gateways

### 3.2 Fora de Escopo

Estes testes **não cobrem**:

- **Controllers** (validação de rotas, JSON, respostas HTTP)
- **Implementação de Repositories** (SQL, EF Core, etc.)
- **Infraestrutura** (banco de dados, serviços externos, middlewares)

---

## 4. Estratégia e Ferramentas

### Tipo de Teste

- **Testes de Unidade**

### Metodologia

**Arrange-Act-Assert (AAA)**
```text

Arrange → Configurar cenário e mocks
Act → Executar o caso de uso
Assert → Verificar resultado e interações
```

### Ferramentas

| Categoria                | Ferramenta         |
|-------------------------|--------------------|
| Framework de Teste      | `xUnit`            |
| Biblioteca de Mock      | `NSubstitute`      |
| Biblioteca de Assertiva | `FluentAssertions` |

---

## 5. Mapeamento de Casos de Uso e Estratégia de Priorização

A aplicação **Prontus Vitale** abrange diversos contextos de negócio.  
Para otimizar os esforços de teste e entregar o máximo de valor e segurança nas fases iniciais, adotaremos uma abordagem de **priorização em duas fases**.

### Contextos com Casos de Uso

- Appointment (Agendamento)
- Auth (Autenticação)
- MedicalCertificate (Atestado Médico)
- Note (Anotação)
- Patient (Paciente)
- Prescription (Prescrição)
- Referral (Encaminhamento)
- Service (Serviço/Procedimento)
- User (Usuário)

---

### 5.1 Foco Prioritário (Fase 1): Funcionalidades Essenciais

Nesta primeira fase, concentraremos nossos esforços nos **módulos que formam o núcleo da aplicação**.  
São funcionalidades críticas, sem as quais o sistema não opera. Representam alto valor para o usuário e risco em caso de falha.

| Módulo         | Casos de Uso Chave (Exemplos)                     | Justificativa da Prioridade                                            |
|----------------|----------------------------------------------------|------------------------------------------------------------------------|
| **Auth**       | `LoginUseCase`, `RegisterUserUseCase`, `RefreshTokenUseCase` | Essencial para a segurança e acesso ao sistema.                        |
| **User**       | `CreateUserUseCase`, `UpdateUserRolesUseCase`      | Gerenciamento de quem utiliza o sistema e suas permissões.            |
| **Patient**    | `CreatePatientUseCase`, `FindPatientByCpfUseCase`  | Base de todo o sistema de prontuário eletrônico.                      |
| **Appointment**| `ScheduleAppointmentUseCase`, `CancelAppointmentUseCase` | Funcionalidade central da interação médico-paciente.                  |
| **Prescription**| `CreatePrescriptionUseCase`, `ListPatientPrescriptionsUseCase` | Processo clínico fundamental e de alto risco.                         |
| **Service**    | `CreateServiceUseCase`, `ListAvailableServicesUseCase` | Define os procedimentos que podem ser realizados e agendados.         |

---

### 5.2 Cobertura Estendida (Fase 2): Funcionalidades Complementares

Após a validação robusta do núcleo do sistema, a cobertura será expandida para **módulos de apoio**.  
Embora importantes, essas funcionalidades dependem da estabilidade dos módulos da Fase 1.  
A implementação será planejada em ciclos de desenvolvimento subsequentes.

- Atestados Médicos (`MedicalCertificate`)
- Anotações Gerais (`Note`)
- Encaminhamentos (`Referral`)

---

## 6. Exemplo de Casos de Teste – `CreatePatientUseCase`

| ID       | Cenário                                 | Arrange                                      | Act                      | Assert                                                                      |
|----------|------------------------------------------|----------------------------------------------|---------------------------|-----------------------------------------------------------------------------|
| `PAC-001`| ✅ Sucesso: CPF único, dados válidos      | `GetByCpf` retorna `null`                    | `_useCase.Execute(dto)`   | Resultado: `Success`. `Save` chamado 1 vez com os dados do paciente.       |
| `PAC-002`| ❌ CPF já cadastrado                      | `GetByCpf` retorna um `PatientEntity`        | `_useCase.Execute(dto)`   | Resultado: `BadRequest`. Mensagem: `"Paciente já cadastrado"`. `Save` não chamado. |
| `PAC-003`| ❌ CPF em formato inválido                | Nenhum mock necessário                       | `_useCase.Execute(dto)`   | Resultado: `BadRequest`. Mensagem: `"CPF Inválido"`. `IGatewayPatient` não chamado. |
| `PAC-004`| ❌ Erro interno ao salvar                 | `GetByCpf` retorna `null`, `Save` lança exceção | `_useCase.Execute(dto)` | Resultado: `InternalError`. Mensagem: `"Erro interno"`.                    |
