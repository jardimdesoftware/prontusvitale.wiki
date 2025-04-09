# 1. Introdução
Este documento estabelece um conjunto de boas práticas para o desenvolvimento seguro do Prontuário Eletrônico para Policlínicas e Farmácias. O foco é garantir a confidencialidade, disponibilidade, integridade e segurança dos dados e proteger o sistema de ataques. Para isso, nos baseamos no SDL(Security Development Lifecycle) da Microsoft, um documento sobre o ciclo de desenvolvimento de software seguro, e no OWASP Secure Coding Practices, um guia de práticas de segurança no código em si.
# 2. Princípios Gerais de Segurança
Serão adotados os quatro príncipios de segurança da informação:
* **Autenticidade:** As informações e comunicações devem ser genuínas e provenientes de fontes confiáveis.
* **Confidencialidade:** Proteção da informação contra acesso não autorizado.
* **Disponibilidade:** Garantir que a informação e os sistemas estarão acessíveis e utilizáveis quando necessário.
* **Integridade:** Garantir que as informações sejam precisas e completas, e que não tenham sido alteradas de maneira não autorizada.
# 3. Fases do SDL Aplicadas ao Desenvolvimento
### 3.1 Treinamento
Os membros da equipe devem fazer um treinamento sobre segurança, abordando práticas de desenvolvimento e padrões de proteção de dados. Todos devem:
* Concluir os laboratórios Server-Side, Client-Side, e mais 4 laboratórios avançados disponíveis no PortSwigger Web Security Academy.
* Estar atualizados com as vulnerabilidades da OWASP Top 10.
* Participar de sessões internas sobre LGPD, proteção de dados médicos e ética na manipulação de informações sensíveis.
### 3.2 Requisitos
* Definir requisitos de segurança desde o início do projeto.
* Incluir os seguintes requisitos mínimos:
   1. Criptografia de dados em repouso e em trânsito (ex: TLS 1.2+ e AES-256).
   2. Controle de acesso baseado em papéis (RBAC) com separação clara de permissões.
   3. Autenticação forte, com suporte a autenticação em duas etapas (2FA).
   4. Registro de auditoria completo de todas as ações críticas.
   5. Logs protegidos contra adulterações.
* Considerar regulamentações legais como a LGPD e normas da ANS para prontuários eletrônicos.
### 3.3 Design
* Aplicar o princípio do menor privilégio para usuários e processos.
* Usar modelagem de ameaças (Threat Modeling) com ferramentas como o Microsoft Threat Modeling Tool para identificar riscos no sistema.
* Planejar o sistema com uma arquitetura segura, que inclua:
   1. Camadas bem definidas (apresentação, lógica de negócios, persistência).
   2. Proteções contra injeções (SQL, NoSQL, comando de sistema, etc).
   3. Mecanismos de timeout e rate limiting para evitar ataques de força bruta.
* Considerar padrões como OWASP ASVS para embasar as decisões de design.
### 3.4 Implementação
* Validar e sanitizar todas as entradas de usuários, mesmo as internas.
* Utilizar frameworks e bibliotecas seguras e mantidas pela comunidade.
* Proibir o uso de funções inseguras (ex: eval, exec, SQL dinâmico sem parâmetros).
* Garantir que as credenciais e chaves secretas não estejam no código-fonte.
* Habilitar Content Security Policy (CSP), XSS Protection e outras headers HTTP.
* Fazer uso de linters de segurança e análise estática de código (como SonarQube ou CodeQL).
### 3.5 Verificação
* Realizar testes de segurança automatizados e manuais, incluindo:
  1. Análise estática (SAST)
  2. Análise dinâmica (DAST)
  3. Testes de fuzzing e exploração de APIs
* Executar testes de penetração periódicos, internos ou com empresas especializadas.
* Validar o comportamento do sistema em casos de falhas (fail securely).
* Garantir que todos os endpoints estejam protegidos com autenticação e autorização.
### 3.6 Liberação
* Garantir que todos os testes de segurança tenham sido aprovados antes da publicação.
* Fazer uma revisão de segurança final, com checklist de conformidade.
* Verificar que:
  1.Logs estão funcionando e protegidos.
  2. Dados sensíveis estão criptografados.
  3. Apenas usuários autorizados têm acesso às funcionalidades.
* Incluir um plano de rollback caso algo dê errado no ambiente de produção.
### 3.7 Resposta
* Definir e documentar um plano de resposta a incidentes, com:
  1. Equipe responsável e contatos.
  2. Procedimentos para identificação, contenção, erradicação e recuperação.
  3. Comunicação com partes afetadas (usuários, ANS, etc).
* Realizar simulações de incidentes de segurança periodicamente.
* Manter canais de comunicação abertos para relato de vulnerabilidades, como e-mail de segurança e política de bug bounty (se possível).
* Aprender com cada incidente: revisar logs, documentar lições e ajustar processos.
# 4. Boas Práticas de Segurança
### 4.1 Validação e Codificação de Dados
* Todas as entradas de usuário devem ser validadas e sanitizadas.
* Utilização de listas brancas (whitelisting) para definir valores permitidos.
* Aplicar codificação de saída (output encoding) para prevenir ataques como XSS.
* Validação deve ocorrer tanto no cliente quanto no servidor.
### 4.2 Gerenciamento de Sessão
* Sessões devem expirar após período de inatividade definido (ex: 15 min).
* Utilizar cookies seguros (HttpOnly, Secure, SameSite=Strict).
* Regenerar o ID de sessão após login para evitar fixation.
* Proteger endpoints sensíveis com validação ativa de sessão.
* Invalidar sessões ao fazer logout ou trocar a senha.
### 4.3 Autenticação e Autorização
* Utilizar autenticação multifator (MFA) para usuários com acesso privilegiado.
* Armazenar senhas usando hashing com sal (ex: Argon2, bcrypt).
* Nunca armazenar senhas em texto puro.
* Implementar controle de acesso baseado em papéis (RBAC).
* Verificar permissões em cada requisição, não só na interface.
### 4.4 Criptografia e Proteção de Dados
* Todos os dados sensíveis devem ser criptografados em repouso e em trânsito.
* Usar TLS 1.2 ou superior para conexões seguras.
* Gerenciar chaves criptográficas com ferramentas adequadas (ex: AWS KMS, HashiCorp Vault).
* Evitar reinventar algoritmos criptográficos. Sempre use bibliotecas confiáveis.
* Informações como CPF, prontuário e resultados médicos devem ser anonimizadas ou pseudonimizadas quando possível.
### 4.5 Registro e Auditoria
* Registre todas as ações sensíveis (login, logout, alteração de dados, etc).
* Os logs devem ser protegidos contra alterações e acessos não autorizados.
* Informações sensíveis nunca devem aparecer nos logs (ex: senhas, tokens).
* Usar logs para detecção e resposta a incidentes de segurança.
* Implementar um sistema de auditoria com rastreabilidade por usuário.
### 4.6 Segurança na Comunicação
* Toda comunicação entre sistemas e APIs deve ser criptografada (HTTPS).
* Utilizar tokens de autenticação temporários e com escopo limitado.
* Implementar verificação de origem e destino (CORS configurado corretamente).
* Evitar o uso de protocolos antigos ou inseguros (ex: FTP, HTTP, TLS < 1.2).
### 4.7 Segurança em Dependências
* Manter todas as dependências e bibliotecas atualizadas.
* Utilizar ferramentas de análise de vulnerabilidades (ex: npm audit, pip-audit, Snyk, Dependabot).
* Evitar dependências não mantidas ou com histórico de falhas críticas.
* Isolar ambientes de desenvolvimento e produção para minimizar riscos.
### 4.8 Defesa Contra Ataques Comuns
* Implementar proteções contra brute force (limite de tentativas + captcha).
* Prevenir CSRF com tokens específicos por sessão.
* Evitar injeções SQL/NoSQL/LDAP usando queries parametrizadas.
* Aplicar rate limiting e bloqueio de IPs suspeitos.
# 5. Ferramentas e Processos
* **SonarQube:** Análise estática do código para detectar vulnerabilidades.
* **Ferramenta para verificação de dependências:** Monitoramento de pacotes inseguros na pipeline CI/CD.

# 6. Monitoramento e Auditoria
* Implementação de sistemas de monitoramento para detectar comportamentos anormais.
* Auditorias periódicas de segurança no código e infraestrutura.

# 7. Conclusão
Este documento mostra procedimentos e práticas para serem seguidas durante o desenvolvimento do Prontuário Eletrônico para Policlínicas e Farmácias. Com isso, busca-se a segurança como um aspecto importante do sistema. Implementar essas práticas vai ajudar a proteger os dados do usuário, garantir que os padrões de segurança sejam seguidos e minimizar o risco de vulnerabilidades.