# Sistema de Gestão de Chamados

Sistema web de Help Desk desenvolvido pela **Equipe 3** para organizar o registro, acompanhamento e atendimento de chamados técnicos. A aplicação implementa um fluxo de suporte dividido em três níveis (N1, N2 e N3), com classificação de prioridade, controle de SLA, histórico de tramitações e recursos de apoio à equipe.

## Visão geral

A solução foi desenvolvida para uma software house que presta serviços de manutenção e suporte a aplicações web, APIs e bancos de dados de diferentes clientes.

O sistema permite que os solicitantes registrem problemas e acompanhem seu andamento, enquanto os técnicos recebem chamados conforme as regras de encaminhamento e podem assumir, transferir, escalonar e registrar soluções.

## Funcionalidades

- **Abertura e acompanhamento de chamados:** registro de incidentes, bugs, dúvidas, solicitações de serviço e melhorias.
- **Classificação automática:** cálculo de prioridade a partir do impacto e da urgência.
- **Gerenciamento de SLA:** prazos de solução por prioridade, alertas de vencimento e acompanhamento dos prazos.
- **Atendimento em níveis:** organização das filas de suporte em N1 (Service Desk), N2 (Suporte Técnico/Infraestrutura) e N3 (Especialistas/Desenvolvimento).
- **Encaminhamento e escalonamento:** direcionamento inicial conforme o tipo e a pontuação do chamado, além de transferências manuais e escalonamento automático.
- **Histórico de tramitações:** registro das alterações, responsáveis, justificativas e movimentações do chamado.
- **Base de conhecimento:** consulta e manutenção de artigos para apoiar a resolução de problemas.
- **Suporte remoto:** solicitação de acesso pelo técnico, autorização do solicitante e registro do diagnóstico.
- **Validação da solução:** aprovação ou reprovação pelo solicitante, com possibilidade de retorno ao atendimento.
- **Dashboard gerencial:** visão consolidada dos chamados para o supervisor.
- **Controle de acesso:** autenticação e permissões de acordo com o perfil do usuário.

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Java 17 | Linguagem principal |
| Spring Boot 3.3.5 | Estrutura da aplicação |
| Spring MVC | Controladores e rotas web |
| Spring Data JPA / Hibernate | Persistência e mapeamento objeto-relacional |
| Spring Security | Autenticação e autorização |
| Thymeleaf | Renderização das páginas |
| Bootstrap 5 | Componentes e responsividade da interface |
| MySQL 8 | Banco de dados relacional |
| Maven | Gerenciamento de dependências e build |

## Arquitetura

A aplicação segue uma arquitetura em camadas:

1. **Model:** entidades e enums que representam usuários, chamados, categorias, prioridades, SLAs e históricos.
2. **Repository:** acesso e persistência dos dados com Spring Data JPA.
3. **Service:** regras de negócio, cálculo de prioridade, encaminhamento, escalonamento e gestão dos chamados.
4. **Web:** controllers responsáveis pelas requisições e formulários da aplicação.
5. **Config:** configurações de segurança e controle de acesso.

Fluxo simplificado:

```text
Navegador
   |
   v
Controllers (Spring MVC / Thymeleaf)
   |
   v
Services (regras de negócio)
   |
   v
Repositories (Spring Data JPA)
   |
   v
MySQL
```

## Regras de prioridade e SLA

A prioridade é calculada pela soma dos pesos de **impacto** e **urgência**:

| Classificação | Peso |
|---|---:|
| Baixo(a) | 1 |
| Médio(a) | 2 |
| Alto(a) | 3 |
| Crítico(a) | 4 |

A classificação final segue as faixas abaixo:

| Pontuação | Prioridade | SLA de solução |
|---:|---|---:|
| 2–3 | Baixa | 48 horas |
| 4 | Média | 24 horas |
| 5–6 | Alta | 8 horas |
| 7–8 | Crítica | 2 horas |

O encaminhamento inicial também considera o tipo do chamado. Solicitações de melhoria são direcionadas ao N3; dúvidas e solicitações de serviço seguem para o N1; incidentes e bugs críticos podem ser encaminhados diretamente ao N2, conforme a pontuação.

## Perfis de acesso

| Perfil | Responsabilidades |
|---|---|
| Solicitante | Abrir chamados, acompanhar solicitações, comentar, autorizar suporte remoto e validar soluções |
| Técnico | Consultar filas, assumir e tratar chamados, transferir ou escalonar, registrar soluções e administrar artigos da base de conhecimento |
| Administrador/Supervisor | Acompanhar todos os níveis, acessar o dashboard e executar ações administrativas previstas no sistema |

## Requisitos para execução

Antes de iniciar, tenha instalado e configurado:

- Java 17 ou superior;
- Maven 3.8 ou superior;
- MySQL 8;
- Git (opcional, para clonar o repositório).

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/sistema-gestao-chamados.git
cd sistema-gestao-chamados
```

> Substitua `SEU-USUARIO` pelo nome da conta ou organização responsável pelo repositório.

### 2. Configurar o banco de dados

Certifique-se de que o MySQL esteja em execução. Por padrão, a aplicação utiliza:

| Parâmetro | Valor padrão |
|---|---|
| Host | `localhost` |
| Porta | `3306` |
| Banco | `chamados_db` |
| Usuário | `root` |
| Senha | vazia |

A aplicação está configurada para criar o banco caso ele ainda não exista e executar os scripts `schema.sql` e `data.sql` na inicialização.

Se necessário, configure as variáveis de ambiente antes de iniciar:

**Linux/macOS**
```bash
export DB_HOST=localhost
export DB_PORT=3306
export DB_NAME=chamados_db
export DB_USER=root
export DB_PASSWORD=sua_senha
```

**Windows PowerShell**
```powershell
$env:DB_HOST="localhost"
$env:DB_PORT="3306"
$env:DB_NAME="chamados_db"
$env:DB_USER="root"
$env:DB_PASSWORD="sua_senha"
```

### 3. Executar a aplicação

Na pasta que contém o arquivo `pom.xml`, execute:

```bash
mvn spring-boot:run
```

Depois, acesse:

```text
http://localhost:8080
```

### 4. Gerar o arquivo JAR (opcional)

```bash
mvn clean package
java -jar target/sistema-chamados-1.0.0.jar
```

## Usuários para demonstração

O banco de demonstração é inicializado com usuários de teste. A senha definida na documentação do projeto é `123456`.

| Perfil | Usuário |
|---|---|
| Supervisor | `supervisor@softhouse.com` |
| Técnico N1 | `ana.n1@softhouse.com` ou `bruno.n1@softhouse.com` |
| Técnico N2 | `carla.n2@softhouse.com` ou `gustavo.n2@softhouse.com` |
| Técnico N3 | `daniel.n3@softhouse.com` ou `eduardo.n3@softhouse.com` |
| Solicitante | `joao@alfavarejo.com.br` |

**Atenção:** essas credenciais são destinadas exclusivamente ao ambiente de demonstração. Não utilize senhas de teste em uma implantação real.

## Inicialização e persistência dos dados

Por padrão, `DB_INIT` utiliza o valor `always`. Nesse modo, os scripts de inicialização são executados a cada subida da aplicação, restaurando a massa de demonstração.

Para preservar os dados cadastrados após a primeira inicialização, execute a aplicação com:

```bash
DB_INIT=never mvn spring-boot:run
```

No Windows PowerShell:

```powershell
$env:DB_INIT="never"
mvn spring-boot:run
```

Antes de utilizar essa opção, confirme que o banco e as tabelas já foram criados corretamente.

## Estrutura do projeto

```text
sistema-chamados/
├── docs/
│   ├── DOCUMENTACAO.md
│   └── fluxograma-atendimento.png
├── sql/
│   ├── 01_schema.sql
│   └── 02_data.sql
├── src/
│   ├── main/
│   │   ├── java/br/com/equipe3/chamados/
│   │   │   ├── config/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   └── web/
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       ├── application.properties
│   │       ├── data.sql
│   │       └── schema.sql
│   └── test/
└── pom.xml
```

## Documentação complementar

A documentação técnica detalha a arquitetura, os perfis, as regras de prioridade e SLA, o encaminhamento entre níveis, o fluxo de atendimento e os chamados de demonstração.

Consulte: [`docs/DOCUMENTACAO.md`](docs/DOCUMENTACAO.md).

## Equipe

**Equipe 3** — Projeto acadêmico de desenvolvimento de um Sistema de Gestão de Chamados.

---

<p align="center">
  Desenvolvido com Java e Spring Boot.
</p>
