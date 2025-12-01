# Relatório de Testes - Desafio QA

## Dados do Candidato
**Nome:** Luiz Melque Almeida de Jesus  
**Email:** melkalmeida1@gmail.com 
**Número de Contato:** 71 994019632

---

# Plano de Testes

## Objetivo
Executar testes funcionais nas rotas da API disponibilizada no repositório Challenge-QA, avaliando autenticação, rotas matemáticas e funcionamento geral do backend.

---

## Escopo
Funcionalidades analisadas durante a execução do ambiente e tentativa de interação com a API:

- Tentativa de acesso às rotas principais da aplicação
- Verificação do fluxo de inicialização do backend (Docker)
- Testes iniciais do endpoint de Login
- Tentativa de acesso às rotas de operações matemáticas
- Análise da estrutura interna do projeto (controllers, rotas e config)
- Observação da comunicação do backend com o MySQL durante a inicialização

> Observação: Algumas funcionalidades não puderam ser totalmente testadas devido à ausência de rotas acessíveis ou falhas estruturais no projeto.

---

# Estratégia de Testes
Os testes foram conduzidos utilizando:

- **Testes funcionais manuais** via Postman no Windows
- **Testes exploratórios** para identificar comportamentos inesperados  
- **Execução do ambiente via Docker Compose**  
- **Análise de logs dos containers**  
- **Inspeção da estrutura de arquivos** (controllers, rotas, config)  
- **Verificação de endpoints através de requisições HTTP**  

Ferramentas: Docker, Composer, Postman, VS Code, Terminal (PowerShell Windows).

---

# Casos de Teste

| ID   | Funcionalidade                     | Cenário                           | Entrada                                        | Resultado Esperado                                 | Resultado Obtido                        | Status |
|------|------------------------------------|------------------------------------|------------------------------------------------|----------------------------------------------------|------------------------------------------|--------|
| CT01 | Registro de Usuário                | Cadastro com dados válidos        | email + senha                                   | Usuário criado com sucesso (201)                   | Erro 500                                  | ❌ |
| CT02 | Registro de Usuário                | Cadastro com dados inválidos      | email inválido                                  | Erro 400                                           | Erro 500                                  | ❌ |
| CT03 | Login                              | Credenciais válidas               | email + senha                                   | Retornar token JWT                                 | Erro 500                                  | ❌ |
| CT04 | Login                              | Credenciais inválidas             | senha incorreta                                 | Retornar 401                                       | Erro 500                                  | ❌ |
| CT05 | Juros Simples                      | Cálculo com valores válidos       | principal=1000, taxa=5, tempo=10                | Retornar valor calculado                            | 404 (rota não encontrada)                | ❌ |
| CT06 | Juros Compostos                    | Cálculo com valores válidos       | principal=1000, taxa=5, tempo=10                | Retornar valor calculado                            | 404 (rota não encontrada)                | ❌ |
| CT07 | Parcelamento ("instalação")        | Simulação com valores válidos     | principal=1000, taxa=5, parcelas=12             | Retornar valor total e parcelas                     | 404 (rota não encontrada)                | ❌ |

---

# Falhas Encontradas

> As falhas abaixo foram observadas durante a execução dos testes.  
> Elas podem estar relacionadas à versão atual do projeto, à ausência de rotas implementadas ou a inconsistências entre documentação e código.  
> Todas as análises foram feitas de forma neutra, sem atribuir causa a ambiente ou execução.

---

### **Rotas de autenticação retornando erro 500**
Ao testar tanto o **login** (`/api/user/login`) quanto o **registro** (`/api/user/register`), a aplicação retornou:

**500 – Internal Server Error**

Pontos observados:
- O `UserController` está presente, mas não há evidência de mapeamento das rotas na camada responsável por carregá-las.
- As funcionalidades de autenticação parecem documentadas, porém não aparecem declaradas nas rotas.
- Possíveis dependências ou inicializações não estão claras na estrutura atual.

---

### **Container do backend reiniciando continuamente**
Durante a execução via Docker, o container de backend reinicia repetidamente.

Observações:
- Embora a estrutura contenha `Config`, `Controllers`, `Middleware` e `routes`, a pasta `routes/` não possui definições funcionais da API.
- A aplicação sobe, mas nenhuma das rotas documentadas é acessível externamente.

---

# Sugestões de Melhoria

1. Implementar arquivos de rotas vinculando `UserController` e `CalculatorController`.
2. Atualizar o README com instruções claras de execução e estrutura de rotas.
3. Ajustar as configurações do Docker para evitar reinicialização contínua.
4. Criar testes automatizados após a estabilização das rotas.
5. Melhorar logs de inicialização para facilitar a identificação de erros.
6. Garantir alinhamento entre documentação e implementação real.

---

# Desenvolvimento / Extras

Foram analisados:
- `src/Controllers/UserController.php`
- `src/Controllers/CalculatorController.php`
- `docker-compose.yml`
- `tests/`
- Estrutura geral do backend

Nenhum script adicional foi produzido.

---

# Ferramentas Utilizadas
- Docker  
- Postman
- VS Code  
- Composer  
- PowerShell / WSL
- Navegador Google Chrome
- Windows
- Github  

---

# Repositório Utilizado nos Testes
👉 **https://github.com/luizmelque/Challenge-QA**