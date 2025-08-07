# Workflows N8N Específicos para Stack React/Node/Supabase/Prisma

## Visão Geral dos Workflows

Os workflows N8N foram projetados especificamente para o stack tecnológico React, React Native, Node.js, Supabase e Prisma, reconhecendo as particularidades e padrões únicos de cada tecnologia. Esta abordagem especializada garante que a documentação gerada seja não apenas precisa, mas também contextualmente relevante para desenvolvedores familiarizados com estas tecnologias.

A estrutura modular dos workflows permite processamento paralelo de diferentes aspectos do sistema, otimizando tanto performance quanto qualidade da análise. Cada workflow é responsável por um domínio específico de conhecimento, mas todos compartilham dados através de um sistema centralizado de estado que mantém consistência entre diferentes tipos de análise.

Os workflows implementam padrões de retry e error handling robustos, garantindo que falhas temporárias em APIs externas ou problemas de conectividade não comprometam a geração de documentação. Esta resiliência é especialmente importante em um ambiente de produção onde a confiabilidade da documentação é crítica para operações diárias.

## Workflow Principal - Orquestrador

### Estrutura e Responsabilidades

O workflow principal atua como orquestrador central, coordenando a execução de todos os sub-workflows especializados e gerenciando o fluxo de dados entre eles. Este workflow é responsável por determinar que tipo de processamento é necessário baseado na natureza das mudanças detectadas no repositório GitHub.

O orquestrador implementa lógica sofisticada de decisão que analisa metadados de commits, arquivos modificados e padrões de mudança para determinar a estratégia de processamento mais eficiente. Mudanças em arquivos de configuração podem requerer regeneração completa de documentação, enquanto mudanças em componentes individuais podem ser processadas incrementalmente.

A coordenação entre sub-workflows utiliza um sistema de mensageria interno que permite comunicação assíncrona e processamento paralelo. O orquestrador monitora o progresso de cada sub-workflow e implementa estratégias de timeout e retry para garantir que falhas em workflows individuais não comprometam o processo geral.

### Configuração de Triggers

O workflow principal é configurado com múltiplos tipos de triggers para atender diferentes necessidades operacionais. Webhooks do GitHub fornecem notificação em tempo real de mudanças no código, permitindo que documentação seja atualizada imediatamente após commits ou merges de pull requests.

Triggers baseados em tempo complementam os webhooks, executando análises mais profundas em intervalos regulares. Estas execuções programadas são ideais para análises que requerem processamento intensivo ou que se beneficiam de visão consolidada de múltiplas mudanças ao longo do tempo.

O sistema também suporta triggers manuais que podem ser acionados através da interface N8N ou via API, permitindo regeneração de documentação sob demanda quando necessário. Esta capacidade é especialmente útil durante desenvolvimento de novos recursos ou quando mudanças significativas na arquitetura requerem atualização imediata da documentação.

### Gerenciamento de Estado e Cache

O orquestrador mantém estado persistente sobre execuções anteriores, incluindo hashes de arquivos processados, timestamps de última análise e metadados sobre documentação gerada. Este estado é utilizado para implementar processamento incremental eficiente que minimiza custos de API e tempo de execução.

O sistema de cache implementa estratégias sofisticadas de invalidação que consideram não apenas mudanças diretas em arquivos, mas também dependências transitivas. Por exemplo, mudanças em um componente base podem invalidar cache de todos os componentes que o utilizam, garantindo que documentação permaneça consistente.

Métricas de performance são coletadas continuamente e utilizadas para otimizar estratégias de cache e processamento. O sistema pode automaticamente ajustar parâmetros como tamanho de cache, critérios de invalidação e estratégias de prefetch baseado em padrões de uso histórico.

## Workflow de Análise React/React Native

### Detecção e Classificação de Componentes

O workflow de análise React implementa parsers especializados que utilizam Abstract Syntax Tree (AST) analysis para extrair informações estruturais precisas sobre componentes, hooks e padrões de estado. O sistema identifica automaticamente diferentes tipos de componentes incluindo functional components, class components, higher-order components e render props patterns.

A análise vai além de estrutura básica, identificando padrões de uso como controlled vs uncontrolled components, padrões de composição e estratégias de state management. Esta informação contextual é essencial para gerar documentação que não apenas descreve o que o código faz, mas também explica por que certas decisões arquiteturais foram tomadas.

Para aplicações React Native, o workflow inclui análise específica de plataforma que identifica código específico para iOS e Android, componentes nativos utilizados e padrões de navegação. Esta análise especializada garante que documentação reflita as complexidades únicas de desenvolvimento multiplataforma.

### Análise de Props e State

O sistema implementa análise sofisticada de props que vai além de simples identificação de tipos, incluindo análise de padrões de uso, valores padrão e validação. PropTypes e TypeScript definitions são analisados para gerar documentação precisa sobre interfaces de componentes.

A análise de state inclui identificação de diferentes estratégias de gerenciamento como useState, useReducer, Context API e bibliotecas externas como Redux ou Zustand. O sistema gera documentação que explica não apenas estrutura de state, mas também fluxos de dados e padrões de atualização.

Para componentes complexos, o workflow gera diagramas de fluxo de dados que visualizam como props fluem através da hierarquia de componentes e como state changes propagam através da aplicação. Estes diagramas são especialmente valiosos para desenvolvedores que precisam entender sistemas complexos rapidamente.

### Documentação de Hooks Customizados

Hooks customizados recebem análise especializada que identifica padrões de reutilização, dependências e efeitos colaterais. O sistema gera documentação que inclui exemplos de uso, considerações de performance e guidelines para implementação.

A análise inclui identificação de hooks que implementam padrões comuns como data fetching, form handling ou state synchronization. Esta categorização permite geração de documentação que não apenas descreve implementação, mas também sugere melhores práticas e alternativas.

O workflow também analisa dependências entre hooks customizados e componentes, gerando mapas de dependência que ajudam desenvolvedores a entender impactos de mudanças e identificar oportunidades de refatoração.

## Workflow de Análise Node.js/Backend

### Análise de Estrutura de API

O workflow de backend foca em identificação e documentação de endpoints de API, middleware e padrões arquiteturais específicos do Node.js. O sistema utiliza análise estática de código para identificar rotas Express, handlers de requisição e padrões de middleware.

A análise vai além de identificação básica de endpoints, incluindo análise de parâmetros de requisição, formatos de resposta, códigos de status e tratamento de erros. Esta informação é utilizada para gerar documentação de API no formato OpenAPI/Swagger automaticamente.

O sistema também identifica padrões arquiteturais como controllers, services, repositories e middleware customizado, gerando documentação que explica não apenas endpoints individuais, mas também arquitetura geral da aplicação e padrões de organização de código.

### Análise de Middleware e Autenticação

Middleware recebe análise especializada que identifica funcionalidades como autenticação, autorização, logging, rate limiting e validação de dados. O sistema gera documentação que explica não apenas o que cada middleware faz, mas também como eles interagem e em que ordem são executados.

A análise de autenticação inclui identificação de estratégias como JWT, OAuth, session-based authentication e integração com provedores externos. Esta análise é especialmente importante para documentação de segurança que deve ser precisa e atualizada.

O workflow também analisa padrões de error handling e logging, gerando documentação que ajuda desenvolvedores a entender como erros são tratados e como debugging pode ser realizado efetivamente.

### Integração com Banco de Dados

A análise de integração com banco de dados foca em identificação de queries, transações e padrões de acesso a dados. Para aplicações que utilizam ORMs como Prisma, o sistema analisa modelos, relacionamentos e queries geradas.

O workflow gera documentação que inclui exemplos de queries comuns, considerações de performance e padrões de otimização. Esta documentação é especialmente valiosa para desenvolvedores que precisam entender implicações de performance de diferentes estratégias de acesso a dados.

A análise também inclui identificação de migrations, seeds e scripts de manutenção de banco, gerando documentação que facilita operações de deployment e manutenção.

## Workflow de Análise Supabase/Prisma

### Análise de Schema e Modelos

O workflow de análise de banco de dados implementa parsers especializados para arquivos Prisma schema que extraem informações detalhadas sobre modelos, relacionamentos, índices e constraints. Esta análise vai além de estrutura básica, incluindo identificação de padrões de design e implicações de performance.

A análise de relacionamentos identifica diferentes tipos como one-to-one, one-to-many e many-to-many, gerando diagramas ER visuais que facilitam compreensão de estrutura de dados. O sistema também analisa cascade behaviors, foreign key constraints e índices para gerar documentação completa sobre integridade de dados.

Para organizações que utilizam múltiplos schemas ou databases, o workflow implementa análise cross-schema que identifica dependências e relacionamentos entre diferentes bases de dados. Esta capacidade é essencial para sistemas complexos que utilizam microservices ou arquiteturas distribuídas.

### Análise de Políticas RLS e Segurança

A integração com Supabase permite análise especializada de Row Level Security (RLS) policies, triggers e funções de banco. O sistema gera documentação que explica não apenas estrutura de dados, mas também regras de segurança e lógica de negócio implementada no nível de banco de dados.

A análise de políticas RLS inclui identificação de diferentes estratégias de autorização, padrões de acesso baseado em roles e implementação de multi-tenancy. Esta documentação é crítica para manter segurança adequada conforme aplicação evolui.

O workflow também analisa funções de banco customizadas, triggers e stored procedures, gerando documentação que facilita manutenção e debugging de lógica complexa implementada no banco de dados.

### Geração de Queries de Exemplo

O sistema gera automaticamente exemplos de queries baseados em análise de modelos Prisma e padrões de uso identificados no código da aplicação. Estes exemplos incluem operações CRUD básicas, queries complexas com joins e agregações, e padrões de otimização.

A geração de exemplos considera diferentes cenários de uso como paginação, filtering, sorting e full-text search. Esta documentação prática é especialmente valiosa para desenvolvedores que precisam implementar funcionalidades similares rapidamente.

O workflow também gera documentação sobre migrations, incluindo estratégias para mudanças de schema, rollback procedures e considerações de downtime durante deployments.

## Workflow de Geração de Documentação

### Processamento com IA Contextual

O workflow de geração utiliza prompts especializados otimizados para diferentes tipos de conteúdo e públicos-alvo. Para documentação técnica, os prompts priorizam precisão e completude, incluindo exemplos de código, considerações de performance e padrões de implementação.

A geração de conteúdo utiliza técnicas de few-shot learning onde exemplos de documentação de alta qualidade são incluídos nos prompts para orientar o estilo e estrutura da saída. Esta abordagem garante consistência entre diferentes tipos de documentação e melhora significativamente a qualidade da saída.

O sistema implementa post-processing automático que verifica qualidade da documentação gerada, identifica inconsistências e sugere melhorias. Este processo inclui verificação de links, validação de exemplos de código e análise de legibilidade.

### Formatação e Estruturação

A formatação de documentos utiliza templates sofisticados que garantem consistência visual e estrutural entre diferentes tipos de documentação. Templates incluem elementos como tabelas de conteúdo automáticas, índices de figuras, referências cruzadas e formatação responsiva para diferentes dispositivos.

O sistema gera múltiplos formatos de saída para o mesmo conteúdo, permitindo que usuários escolham a apresentação mais adequada para suas necessidades. Versões otimizadas para impressão, leitura em dispositivos móveis e apresentação são geradas automaticamente.

A estruturação de conteúdo utiliza hierarquias semânticas que facilitam navegação e busca. Documentos incluem metadados estruturados que permitem indexação automática e implementação de funcionalidades de busca avançada.

### Integração com Google Drive

A integração com Google Drive utiliza a API v3 para criação e atualização de documentos, implementando sincronização bidirecional que preserva mudanças manuais durante atualizações automáticas. Esta capacidade é essencial para workflows de revisão e aprovação.

O sistema implementa estratégias sofisticadas de merge que identificam seções modificadas manualmente e preservam estas mudanças durante regeneração automática. Conflitos são identificados e reportados para resolução manual quando necessário.

A organização de documentos no Google Drive reflete a estrutura modular do sistema, com pastas dedicadas para diferentes tipos de documentação e níveis de acesso. Permissões são gerenciadas automaticamente baseado em configurações de projeto e roles de usuários.

## Workflow de Notificações e Alertas

### Sistema de Notificações Configurável

O workflow de notificações implementa um sistema flexível que permite configuração granular de quando e como stakeholders são notificados sobre atualizações de documentação. Diferentes tipos de mudanças podem acionar diferentes estratégias de notificação baseado em importância e impacto.

O sistema suporta múltiplos canais de notificação incluindo email, WhatsApp, Slack e criação automática de tarefas no ClickUp. Cada canal pode ser configurado com templates específicos que formatam informações de forma apropriada para o meio de comunicação.

Notificações incluem não apenas alertas sobre documentação atualizada, mas também resumos de mudanças, links diretos para documentos relevantes e sugestões de ações que stakeholders podem precisar tomar baseado nas mudanças identificadas.

### Análise de Impacto e Priorização

O sistema implementa análise automática de impacto que determina a importância de mudanças baseado em fatores como número de arquivos afetados, tipo de mudanças realizadas e componentes modificados. Esta análise orienta estratégias de notificação e priorização.

Mudanças que afetam APIs públicas ou componentes críticos recebem prioridade alta e acionam notificações imediatas para stakeholders relevantes. Mudanças menores podem ser agrupadas em resumos periódicos para evitar spam de notificações.

O sistema também implementa análise de tendências que identifica padrões em mudanças ao longo do tempo, permitindo identificação proativa de áreas que podem precisar de atenção adicional ou refatoração.

### Integração com Ferramentas de Colaboração

A integração com ClickUp permite criação automática de tarefas quando documentação importante é atualizada, garantindo que mudanças sejam revisadas e aprovadas através de processos estabelecidos. Tarefas incluem links diretos para documentação atualizada e contexto sobre mudanças realizadas.

A integração com Slack e outras ferramentas de comunicação utiliza webhooks e bots para fornecer notificações em tempo real em canais relevantes. Mensagens incluem formatação rica com links, previews e botões de ação que facilitam acesso rápido a informações relevantes.

O sistema também suporta integração com calendários para agendar revisões de documentação e sessões de treinamento quando mudanças significativas são identificadas.


## Configurações Técnicas dos Workflows

### Configuração de Credenciais e Segurança

Cada workflow requer configuração cuidadosa de credenciais para integração segura com múltiplas APIs externas. O sistema de credenciais do N8N é utilizado para armazenar tokens de acesso, chaves de API e outras informações sensíveis de forma segura, garantindo que estas informações nunca sejam expostas em logs ou configurações de workflow.

Para GitHub, são necessárias credenciais que incluem personal access token com permissões adequadas para leitura de repositórios, webhooks e metadados. O token deve ter escopo mínimo necessário seguindo princípios de least privilege access, incluindo apenas permissões para repo:read e webhook:read.

A integração com OpenAI requer configuração de API key com limites de rate apropriados para o volume esperado de processamento. O sistema implementa monitoramento de uso para evitar exceder limites de API e implementa estratégias de fallback quando limites são atingidos.

Para Google Drive, a autenticação utiliza OAuth 2.0 com service accounts para operações automatizadas. As credenciais devem incluir permissões para criação, leitura e atualização de documentos, bem como gerenciamento de permissões de compartilhamento.

### Parâmetros de Performance e Otimização

Os workflows são configurados com parâmetros específicos de performance que balanceiam velocidade de execução com utilização de recursos. Timeouts são configurados baseado na complexidade típica de análise esperada, com valores mais altos para repositórios grandes ou análises complexas.

Configurações de concorrência determinam quantos sub-workflows podem ser executados simultaneamente, balanceando performance com limitações de API e recursos disponíveis. Para a API do OpenAI, a concorrência é limitada para respeitar rate limits, enquanto operações de análise de código local podem utilizar maior paralelismo.

O sistema implementa circuit breakers que automaticamente reduzem carga quando APIs externas apresentam latência alta ou taxas de erro elevadas. Estes mecanismos protegem tanto o sistema local quanto APIs externas de sobrecarga.

Configurações de cache determinam por quanto tempo resultados de análise são mantidos antes de serem invalidados. Arquivos que não mudaram podem utilizar resultados cached por períodos mais longos, enquanto arquivos frequentemente modificados têm cache com TTL menor.

### Configuração de Triggers e Scheduling

Webhooks do GitHub são configurados para eventos específicos que indicam mudanças relevantes no código fonte. Eventos incluem push, pull request merge, release creation e tag creation. Cada tipo de evento pode acionar diferentes estratégias de processamento baseado na natureza da mudança.

Triggers baseados em tempo são configurados com cron expressions que determinam quando análises completas são executadas. A frequência é balanceada entre necessidade de documentação atualizada e custos de processamento, tipicamente configurada para execução semanal com opções para execução mais frequente durante períodos de desenvolvimento intenso.

O sistema também suporta triggers condicionais que são acionados apenas quando certas condições são atendidas, como número mínimo de commits desde última execução ou mudanças em arquivos específicos considerados críticos.

Configurações de retry determinam como falhas temporárias são tratadas, incluindo número máximo de tentativas, intervalos entre tentativas e condições que determinam se uma falha é temporária ou permanente.

### Configuração de Templates e Prompts

Templates de prompt são organizados em hierarquias que refletem diferentes tipos de análise e públicos-alvo. Cada template inclui instruções específicas para o modelo de IA, exemplos de saída desejada e parâmetros de configuração como temperatura e max tokens.

Para documentação técnica, templates priorizam precisão e completude, incluindo instruções para geração de exemplos de código, diagramas arquiteturais e considerações de performance. Templates incluem vocabulário técnico específico e padrões de formatação apropriados para desenvolvedores.

Templates para documentação de usuário focam em clareza e usabilidade, com instruções para transformação de especificações técnicas em guias práticos e tutoriais. Estes templates incluem diretrizes para uso de linguagem simples e estruturação de conteúdo em passos sequenciais.

Para documentação executiva, templates incluem instruções para tradução de impactos técnicos em métricas de negócio, identificação de riscos e oportunidades, e geração de resumos que facilitam tomada de decisões estratégicas.

## Implementação de Workflows Específicos

### Workflow JSON para Análise React

```json
{
  "name": "React Component Analysis",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "react-analysis",
        "responseMode": "responseNode"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "owner": "={{$json.repository.owner.login}}",
        "repository": "={{$json.repository.name}}",
        "filePath": "src/**/*.{js,jsx,ts,tsx}"
      },
      "name": "GitHub File Scanner",
      "type": "n8n-nodes-base.github",
      "typeVersion": 1,
      "position": [460, 300]
    },
    {
      "parameters": {
        "jsCode": "// AST Analysis for React Components\nconst babel = require('@babel/parser');\nconst traverse = require('@babel/traverse').default;\n\nconst analyzeReactComponent = (code, filename) => {\n  try {\n    const ast = babel.parse(code, {\n      sourceType: 'module',\n      plugins: ['jsx', 'typescript']\n    });\n    \n    const componentInfo = {\n      name: '',\n      type: '',\n      props: [],\n      hooks: [],\n      methods: [],\n      imports: [],\n      exports: []\n    };\n    \n    traverse(ast, {\n      FunctionDeclaration(path) {\n        if (isReactComponent(path.node)) {\n          componentInfo.name = path.node.id.name;\n          componentInfo.type = 'functional';\n          analyzeHooks(path, componentInfo);\n        }\n      },\n      \n      ClassDeclaration(path) {\n        if (isReactClassComponent(path.node)) {\n          componentInfo.name = path.node.id.name;\n          componentInfo.type = 'class';\n          analyzeClassMethods(path, componentInfo);\n        }\n      },\n      \n      ImportDeclaration(path) {\n        componentInfo.imports.push({\n          source: path.node.source.value,\n          specifiers: path.node.specifiers.map(s => s.local.name)\n        });\n      }\n    });\n    \n    return componentInfo;\n  } catch (error) {\n    return { error: error.message, filename };\n  }\n};\n\nreturn items.map(item => ({\n  json: {\n    filename: item.json.path,\n    analysis: analyzeReactComponent(item.json.content, item.json.path)\n  }\n}));"
      },
      "name": "Component Analyzer",
      "type": "n8n-nodes-base.code",
      "typeVersion": 1,
      "position": [680, 300]
    },
    {
      "parameters": {
        "model": "gpt-4",
        "messages": [
          {
            "role": "system",
            "content": "You are a technical documentation expert specializing in React applications. Generate comprehensive documentation for React components based on code analysis."
          },
          {
            "role": "user",
            "content": "Generate technical documentation for this React component analysis: {{$json.analysis}}\n\nInclude:\n1. Component overview and purpose\n2. Props interface with types and descriptions\n3. Hooks usage and state management\n4. Usage examples\n5. Performance considerations\n6. Testing recommendations"
          }
        ],
        "temperature": 0.3,
        "maxTokens": 2000
      },
      "name": "AI Documentation Generator",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [900, 300]
    },
    {
      "parameters": {
        "folderId": "={{$env.GOOGLE_DRIVE_TECH_FOLDER}}",
        "name": "{{$json.filename}}_documentation",
        "content": "{{$json.documentation}}",
        "mimeType": "application/vnd.google-apps.document"
      },
      "name": "Create Google Doc",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 1,
      "position": [1120, 300]
    }
  ],
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "GitHub File Scanner",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "GitHub File Scanner": {
      "main": [
        [
          {
            "node": "Component Analyzer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Component Analyzer": {
      "main": [
        [
          {
            "node": "AI Documentation Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Documentation Generator": {
      "main": [
        [
          {
            "node": "Create Google Doc",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### Workflow JSON para Análise de API Node.js

```json
{
  "name": "Node.js API Documentation",
  "nodes": [
    {
      "parameters": {
        "cron": "0 0 * * 1",
        "triggerAtStartup": false
      },
      "name": "Weekly Schedule",
      "type": "n8n-nodes-base.cron",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "owner": "={{$env.GITHUB_OWNER}}",
        "repository": "={{$env.GITHUB_REPO}}",
        "filePath": "src/routes/**/*.js"
      },
      "name": "Scan API Routes",
      "type": "n8n-nodes-base.github",
      "typeVersion": 1,
      "position": [460, 300]
    },
    {
      "parameters": {
        "jsCode": "// Express Route Analysis\nconst analyzeExpressRoutes = (code, filename) => {\n  const routePatterns = {\n    get: /\\.get\\s*\\(['\"](.*?)['\"]\\s*,\\s*(.*?)\\)/g,\n    post: /\\.post\\s*\\(['\"](.*?)['\"]\\s*,\\s*(.*?)\\)/g,\n    put: /\\.put\\s*\\(['\"](.*?)['\"]\\s*,\\s*(.*?)\\)/g,\n    delete: /\\.delete\\s*\\(['\"](.*?)['\"]\\s*,\\s*(.*?)\\)/g\n  };\n  \n  const routes = [];\n  \n  Object.entries(routePatterns).forEach(([method, pattern]) => {\n    let match;\n    while ((match = pattern.exec(code)) !== null) {\n      routes.push({\n        method: method.toUpperCase(),\n        path: match[1],\n        handler: match[2],\n        filename: filename\n      });\n    }\n  });\n  \n  // Analyze middleware\n  const middlewarePattern = /\\.use\\s*\\((.*?)\\)/g;\n  const middleware = [];\n  let middlewareMatch;\n  \n  while ((middlewareMatch = middlewarePattern.exec(code)) !== null) {\n    middleware.push({\n      definition: middlewareMatch[1],\n      filename: filename\n    });\n  }\n  \n  return {\n    routes,\n    middleware,\n    filename\n  };\n};\n\nreturn items.map(item => ({\n  json: {\n    filename: item.json.path,\n    analysis: analyzeExpressRoutes(item.json.content, item.json.path)\n  }\n}));"
      },
      "name": "Route Analyzer",
      "type": "n8n-nodes-base.code",
      "typeVersion": 1,
      "position": [680, 300]
    },
    {
      "parameters": {
        "model": "gpt-4",
        "messages": [
          {
            "role": "system",
            "content": "You are an API documentation specialist. Generate comprehensive OpenAPI/Swagger documentation for Node.js Express routes."
          },
          {
            "role": "user",
            "content": "Generate API documentation for these Express routes: {{$json.analysis}}\n\nInclude:\n1. OpenAPI 3.0 specification\n2. Request/response schemas\n3. Authentication requirements\n4. Error responses\n5. Usage examples\n6. Rate limiting information"
          }
        ],
        "temperature": 0.2,
        "maxTokens": 3000
      },
      "name": "Generate API Docs",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [900, 300]
    },
    {
      "parameters": {
        "folderId": "={{$env.GOOGLE_DRIVE_API_FOLDER}}",
        "name": "API_Documentation_{{$now}}",
        "content": "{{$json.documentation}}",
        "mimeType": "application/vnd.google-apps.document"
      },
      "name": "Save API Documentation",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 1,
      "position": [1120, 300]
    }
  ],
  "connections": {
    "Weekly Schedule": {
      "main": [
        [
          {
            "node": "Scan API Routes",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Scan API Routes": {
      "main": [
        [
          {
            "node": "Route Analyzer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Route Analyzer": {
      "main": [
        [
          {
            "node": "Generate API Docs",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Generate API Docs": {
      "main": [
        [
          {
            "node": "Save API Documentation",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

### Workflow JSON para Análise Prisma/Supabase

```json
{
  "name": "Database Schema Documentation",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "schema-update",
        "responseMode": "responseNode"
      },
      "name": "Schema Update Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "owner": "={{$json.repository.owner.login}}",
        "repository": "={{$json.repository.name}}",
        "filePath": "prisma/schema.prisma"
      },
      "name": "Get Prisma Schema",
      "type": "n8n-nodes-base.github",
      "typeVersion": 1,
      "position": [460, 300]
    },
    {
      "parameters": {
        "jsCode": "// Prisma Schema Analysis\nconst analyzePrismaSchema = (schemaContent) => {\n  const models = [];\n  const enums = [];\n  const relations = [];\n  \n  // Parse models\n  const modelRegex = /model\\s+(\\w+)\\s*{([^}]+)}/g;\n  let modelMatch;\n  \n  while ((modelMatch = modelRegex.exec(schemaContent)) !== null) {\n    const modelName = modelMatch[1];\n    const modelBody = modelMatch[2];\n    \n    const fields = [];\n    const fieldRegex = /(\\w+)\\s+(\\w+(?:\\[\\])?(?:\\?)?)(.*?)(?=\\n|$)/g;\n    let fieldMatch;\n    \n    while ((fieldMatch = fieldRegex.exec(modelBody)) !== null) {\n      const fieldName = fieldMatch[1];\n      const fieldType = fieldMatch[2];\n      const fieldAttributes = fieldMatch[3];\n      \n      fields.push({\n        name: fieldName,\n        type: fieldType,\n        attributes: fieldAttributes.trim(),\n        isOptional: fieldType.includes('?'),\n        isArray: fieldType.includes('[]'),\n        isPrimaryKey: fieldAttributes.includes('@id'),\n        isUnique: fieldAttributes.includes('@unique'),\n        hasDefault: fieldAttributes.includes('@default')\n      });\n      \n      // Check for relations\n      if (fieldAttributes.includes('@relation')) {\n        relations.push({\n          from: modelName,\n          field: fieldName,\n          to: fieldType.replace(/[\\[\\]?]/g, ''),\n          type: fieldType.includes('[]') ? 'one-to-many' : 'one-to-one'\n        });\n      }\n    }\n    \n    models.push({\n      name: modelName,\n      fields: fields\n    });\n  }\n  \n  // Parse enums\n  const enumRegex = /enum\\s+(\\w+)\\s*{([^}]+)}/g;\n  let enumMatch;\n  \n  while ((enumMatch = enumRegex.exec(schemaContent)) !== null) {\n    const enumName = enumMatch[1];\n    const enumValues = enumMatch[2]\n      .split('\\n')\n      .map(line => line.trim())\n      .filter(line => line && !line.startsWith('//'))\n      .map(line => line.replace(/,$/, ''));\n    \n    enums.push({\n      name: enumName,\n      values: enumValues\n    });\n  }\n  \n  return {\n    models,\n    enums,\n    relations,\n    totalModels: models.length,\n    totalFields: models.reduce((sum, model) => sum + model.fields.length, 0)\n  };\n};\n\nconst analysis = analyzePrismaSchema(items[0].json.content);\n\nreturn [{\n  json: {\n    filename: items[0].json.path,\n    analysis: analysis\n  }\n}];"
      },
      "name": "Schema Analyzer",
      "type": "n8n-nodes-base.code",
      "typeVersion": 1,
      "position": [680, 300]
    },
    {
      "parameters": {
        "model": "gpt-4",
        "messages": [
          {
            "role": "system",
            "content": "You are a database documentation expert. Generate comprehensive documentation for Prisma database schemas including technical details and business context."
          },
          {
            "role": "user",
            "content": "Generate database documentation for this Prisma schema analysis: {{$json.analysis}}\n\nCreate three versions:\n\n1. TECHNICAL VERSION:\n- Complete data dictionary\n- ER diagram description\n- Index and constraint details\n- Migration considerations\n- Performance optimization notes\n\n2. USER VERSION:\n- Business entity descriptions\n- Data relationships in plain language\n- Common queries and use cases\n- Data validation rules\n\n3. EXECUTIVE VERSION:\n- Data architecture overview\n- Business impact of schema changes\n- Scalability considerations\n- Compliance and security aspects"
          }
        ],
        "temperature": 0.3,
        "maxTokens": 4000
      },
      "name": "Generate Multi-Level Docs",
      "type": "n8n-nodes-base.openAi",
      "typeVersion": 1,
      "position": [900, 300]
    },
    {
      "parameters": {
        "jsCode": "// Split documentation into different levels\nconst documentation = items[0].json.choices[0].message.content;\n\n// Parse the three versions from the AI response\nconst sections = documentation.split(/(?=\\d+\\. (?:TECHNICAL|USER|EXECUTIVE) VERSION:)/);\n\nconst results = [];\n\nif (sections.length >= 4) {\n  results.push({\n    json: {\n      type: 'technical',\n      content: sections[1],\n      folder: process.env.GOOGLE_DRIVE_TECH_FOLDER,\n      filename: 'Database_Technical_Documentation'\n    }\n  });\n  \n  results.push({\n    json: {\n      type: 'user',\n      content: sections[2],\n      folder: process.env.GOOGLE_DRIVE_USER_FOLDER,\n      filename: 'Database_User_Guide'\n    }\n  });\n  \n  results.push({\n    json: {\n      type: 'executive',\n      content: sections[3],\n      folder: process.env.GOOGLE_DRIVE_EXEC_FOLDER,\n      filename: 'Database_Executive_Summary'\n    }\n  });\n}\n\nreturn results;"
      },
      "name": "Split Documentation",
      "type": "n8n-nodes-base.code",
      "typeVersion": 1,
      "position": [1120, 300]
    },
    {
      "parameters": {
        "folderId": "={{$json.folder}}",
        "name": "{{$json.filename}}_{{$now}}",
        "content": "{{$json.content}}",
        "mimeType": "application/vnd.google-apps.document"
      },
      "name": "Create Docs by Level",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 1,
      "position": [1340, 300]
    }
  ],
  "connections": {
    "Schema Update Webhook": {
      "main": [
        [
          {
            "node": "Get Prisma Schema",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Get Prisma Schema": {
      "main": [
        [
          {
            "node": "Schema Analyzer",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Schema Analyzer": {
      "main": [
        [
          {
            "node": "Generate Multi-Level Docs",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Generate Multi-Level Docs": {
      "main": [
        [
          {
            "node": "Split Documentation",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Split Documentation": {
      "main": [
        [
          {
            "node": "Create Docs by Level",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

## Monitoramento e Métricas dos Workflows

### Coleta de Métricas de Performance

Cada workflow implementa coleta automática de métricas que incluem tempo de execução, utilização de recursos, custos de API e qualidade de saída. Estas métricas são essenciais para otimização contínua e identificação proativa de problemas de performance.

Métricas de tempo incluem não apenas duração total de execução, mas também breakdown por etapas individuais, permitindo identificação de gargalos específicos. Tempos de resposta de APIs externas são monitorados separadamente para distinguir entre problemas locais e externos.

O sistema coleta métricas de utilização de tokens da API OpenAI, permitindo análise de custo-benefício e otimização de prompts. Métricas incluem tokens utilizados por tipo de documentação, eficiência de prompts e correlação entre qualidade de saída e consumo de tokens.

Métricas de qualidade são coletadas através de análise automática de documentação gerada, incluindo completude, consistência e aderência a templates. Feedback de usuários é também coletado e correlacionado com métricas automáticas para validação de qualidade percebida.

### Sistema de Alertas e Notificações

O sistema de alertas monitora múltiplas condições que podem indicar problemas ou oportunidades de otimização. Alertas são configurados para condições como falhas de workflow, custos de API acima de thresholds, degradação na qualidade de documentação e problemas de conectividade com APIs externas.

Alertas são categorizados por severidade e urgência, com diferentes estratégias de notificação para cada categoria. Alertas críticos que afetam funcionalidade básica são enviados imediatamente através de múltiplos canais, enquanto alertas informativos podem ser agrupados em relatórios periódicos.

O sistema implementa escalation automático para alertas não resolvidos, garantindo que problemas críticos recebam atenção adequada mesmo quando administradores primários não estão disponíveis.

Notificações incluem não apenas descrição do problema, mas também contexto relevante, impacto potencial e sugestões de ações corretivas. Esta informação contextual acelera significativamente resolução de problemas.

### Análise de Tendências e Otimização

O sistema coleta dados históricos sobre performance e utilização que são analisados para identificar tendências e oportunidades de otimização. Análises incluem padrões de uso ao longo do tempo, correlações entre mudanças no código e custos de processamento, e eficácia de diferentes estratégias de cache.

Análises de tendência são utilizadas para previsão de custos futuros e planejamento de capacidade. O sistema pode identificar padrões sazonais ou relacionados a ciclos de desenvolvimento que afetam utilização de recursos.

Otimizações são implementadas automaticamente quando possível, como ajuste de parâmetros de cache baseado em padrões de acesso ou modificação de estratégias de processamento baseado em análise de custo-benefício.

Relatórios de otimização são gerados periodicamente, incluindo recomendações para melhorias manuais que não podem ser implementadas automaticamente. Estes relatórios são essenciais para melhoria contínua da eficiência do sistema.

