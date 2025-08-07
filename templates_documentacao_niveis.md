# Templates de Documentação por Níveis - Sistema Especializado

## Filosofia dos Templates Multi-Nível

A criação de templates de documentação especializados para diferentes públicos representa um dos aspectos mais críticos e inovadores da solução proposta. Reconhecendo que stakeholders com backgrounds distintos possuem necessidades informacionais fundamentalmente diferentes, o sistema implementa uma abordagem sofisticada que vai além de simples adaptação de linguagem, criando narrativas completamente diferentes que atendem às necessidades específicas de cada audiência.

A filosofia subjacente aos templates baseia-se no princípio de que informação técnica deve ser transformada, não apenas traduzida, para diferentes contextos de uso. Desenvolvedores precisam de precisão técnica e detalhes de implementação que permitam manutenção e extensão eficazes do código. Usuários finais requerem orientação prática que os capacite a utilizar sistemas de forma produtiva sem necessidade de compreensão técnica profunda. Executivos e stakeholders não-técnicos necessitam de insights estratégicos que conectem decisões técnicas a objetivos de negócio e impactos organizacionais.

Esta abordagem multi-dimensional reconhece que documentação eficaz não é apenas sobre comunicar informação, mas sobre facilitar ação apropriada por parte de cada tipo de usuário. Templates são projetados não apenas para informar, mas para capacitar cada audiência a tomar decisões e realizar ações dentro de seu domínio de responsabilidade e expertise.

## Template para Documentação Técnica

### Estrutura e Organização Técnica

O template para documentação técnica prioriza precisão, completude e utilidade prática para desenvolvedores que precisam compreender, manter e estender sistemas complexos. A estrutura é organizada de forma hierárquica que permite tanto leitura sequencial para compreensão completa quanto acesso rápido a informações específicas durante desenvolvimento ou debugging.

A seção de visão geral técnica estabelece contexto arquitetural imediato, incluindo decisões de design, trade-offs considerados e justificativas para escolhas tecnológicas específicas. Esta contextualização é essencial para desenvolvedores que precisam entender não apenas o que o código faz, mas por que foi implementado de determinada forma, facilitando decisões futuras de manutenção e extensão.

Especificações de interface são documentadas com precisão rigorosa, incluindo não apenas assinaturas de métodos e estruturas de dados, mas também comportamentos esperados, condições de erro, considerações de performance e exemplos de uso em diferentes cenários. Esta completude reduz significativamente tempo necessário para compreensão e integração de componentes existentes.

A documentação de dependências vai além de simples listagem, incluindo análise de acoplamento, estratégias de versionamento e impactos de atualizações. Esta informação é crítica para manutenção a longo prazo e planejamento de atualizações tecnológicas.

### Prompt Template para IA - Documentação Técnica

```
ROLE: You are a senior software architect and technical documentation specialist with expertise in React, Node.js, Supabase, and Prisma. Your documentation is used by experienced developers who need precise, actionable technical information.

CONTEXT: You are documenting [COMPONENT_TYPE] from a [STACK_TYPE] application. The analysis provided includes [ANALYSIS_SUMMARY].

AUDIENCE: Senior developers, software architects, and technical leads who need to understand, maintain, extend, or integrate with this code.

DOCUMENTATION REQUIREMENTS:

1. TECHNICAL OVERVIEW
   - Architectural context and positioning within larger system
   - Core responsibilities and boundaries
   - Key design decisions and trade-offs considered
   - Performance characteristics and scalability considerations

2. DETAILED SPECIFICATIONS
   - Complete API surface with input/output specifications
   - Data structures with field-level documentation
   - Error conditions and exception handling
   - Concurrency and thread safety considerations

3. IMPLEMENTATION DETAILS
   - Algorithm descriptions for complex logic
   - Database interaction patterns and query optimization
   - Caching strategies and invalidation logic
   - Security considerations and vulnerability mitigation

4. INTEGRATION GUIDANCE
   - Dependency requirements and version constraints
   - Configuration parameters and environment variables
   - Initialization and lifecycle management
   - Testing strategies and mock implementations

5. MAINTENANCE INFORMATION
   - Common modification patterns and extension points
   - Debugging techniques and diagnostic information
   - Performance monitoring and optimization opportunities
   - Migration considerations for future updates

6. CODE EXAMPLES
   - Complete, runnable examples for common use cases
   - Error handling patterns and edge case management
   - Integration examples with related components
   - Testing examples including unit and integration tests

STYLE GUIDELINES:
- Use precise technical terminology without over-explanation
- Include code snippets that are complete and immediately usable
- Provide specific metrics and benchmarks where relevant
- Reference related components and their documentation
- Include links to relevant external documentation and standards
- Use tables for structured information like API parameters
- Include diagrams for complex architectural relationships

OUTPUT FORMAT: Generate comprehensive technical documentation in Markdown format with proper heading hierarchy, code blocks with syntax highlighting, and structured tables for reference information.

ANALYSIS DATA: [INSERT_ANALYSIS_DATA]

Generate the technical documentation now:
```

### Elementos Específicos para Stack React/Node

Para componentes React, o template inclui seções especializadas que abordam padrões específicos do ecossistema React como hooks customizados, context providers, higher-order components e render props. A documentação de hooks inclui não apenas interface e comportamento, mas também considerações sobre dependências, otimizações de re-render e padrões de cleanup.

Componentes que utilizam state management complexo recebem documentação detalhada sobre fluxos de dados, estratégias de normalização e padrões de atualização. Esta documentação inclui diagramas de fluxo de estado e exemplos de debugging para cenários comuns de problemas de performance.

Para APIs Node.js, o template documenta não apenas endpoints e parâmetros, mas também middleware chains, estratégias de autenticação, rate limiting e padrões de error handling. Documentação de performance inclui benchmarks típicos, gargalos conhecidos e estratégias de otimização.

A integração com Supabase e Prisma recebe tratamento especializado que documenta não apenas queries e mutations, mas também políticas de segurança, estratégias de cache, padrões de migração e considerações de performance para diferentes tipos de workload.

### Métricas e Benchmarks Técnicos

O template técnico inclui seções dedicadas a métricas quantitativas que permitem desenvolvedores avaliar performance e tomar decisões informadas sobre otimizações. Métricas incluem não apenas números absolutos, mas também contexto sobre condições de teste e variabilidade esperada.

Benchmarks de performance são documentados com metodologia clara, incluindo hardware utilizado, condições de carga e variáveis controladas. Esta transparência permite reprodução de testes e validação de otimizações implementadas.

Métricas de qualidade de código como cobertura de testes, complexidade ciclomática e debt técnico são incluídas quando relevantes, fornecendo contexto para decisões de refatoração e manutenção.

## Template para Documentação de Usuário

### Abordagem Centrada no Usuário

O template para documentação de usuário adota uma filosofia fundamentalmente diferente, priorizando clareza, usabilidade e orientação prática sobre precisão técnica. A estrutura é organizada em torno de tarefas e objetivos do usuário, não de estruturas técnicas internas do sistema.

A linguagem utilizada evita jargão técnico desnecessário, preferindo terminologia familiar ao domínio de negócio dos usuários. Quando conceitos técnicos são inevitáveis, são introduzidos gradualmente com explicações contextuais que conectam funcionalidade técnica a benefícios práticos.

A organização do conteúdo segue padrões de progressive disclosure, onde informações básicas são apresentadas primeiro, seguidas por detalhes adicionais organizados de forma que usuários possam aprofundar conforme necessário sem serem sobrecarregados inicialmente.

Exemplos práticos são priorizados sobre especificações abstratas, com cenários de uso real que demonstram não apenas como utilizar funcionalidades, mas quando e por que utilizá-las. Esta abordagem contextual facilita transferência de conhecimento e reduz curva de aprendizado.

### Prompt Template para IA - Documentação de Usuário

```
ROLE: You are a user experience writer and product documentation specialist who excels at making complex technical functionality accessible to end users. Your documentation empowers users to accomplish their goals efficiently.

CONTEXT: You are creating user documentation for [FEATURE_NAME] in a [APPLICATION_TYPE] application. The technical analysis shows [FUNCTIONALITY_SUMMARY].

AUDIENCE: End users who need to accomplish specific business tasks using this functionality. They may have varying levels of technical expertise but are primarily focused on achieving practical outcomes.

DOCUMENTATION REQUIREMENTS:

1. GETTING STARTED
   - Clear overview of what this feature does and why it's useful
   - Prerequisites and initial setup requirements
   - Quick start guide for immediate value
   - Common first-time user questions and answers

2. STEP-BY-STEP GUIDES
   - Task-oriented tutorials for common use cases
   - Screenshots and visual guides for complex interfaces
   - Decision points and branching scenarios
   - Troubleshooting for common issues

3. FEATURE REFERENCE
   - Complete but accessible description of all capabilities
   - Input requirements and expected outputs
   - Options and settings with business impact explanation
   - Limitations and workarounds

4. BEST PRACTICES
   - Recommended workflows and usage patterns
   - Tips for efficiency and productivity
   - Common mistakes and how to avoid them
   - Integration with other features and tools

5. TROUBLESHOOTING
   - Common problems and step-by-step solutions
   - Error messages and their meanings
   - When to contact support and what information to provide
   - Self-service diagnostic steps

6. EXAMPLES AND SCENARIOS
   - Real-world use cases with complete walkthroughs
   - Before/after scenarios showing business impact
   - Variations for different user roles or contexts
   - Success metrics and how to measure them

STYLE GUIDELINES:
- Use clear, conversational language without technical jargon
- Structure content with descriptive headings and bullet points
- Include visual elements like screenshots, diagrams, and callout boxes
- Provide context for why users would want to perform each action
- Use active voice and direct instructions
- Include estimated time requirements for complex tasks
- Highlight important warnings and tips prominently

OUTPUT FORMAT: Generate user-friendly documentation in Markdown format with clear section headers, numbered steps for procedures, and callout boxes for important information.

TECHNICAL ANALYSIS: [INSERT_ANALYSIS_DATA]

Generate the user documentation now:
```

### Elementos Visuais e Interativos

A documentação de usuário incorpora elementos visuais extensivamente, reconhecendo que muitos usuários aprendem mais efetivamente através de demonstrações visuais do que descrições textuais. Screenshots são incluídos não apenas para ilustração, mas como componentes integrais do processo de aprendizado.

Diagramas de fluxo de trabalho mostram não apenas sequências de ações, mas também pontos de decisão e caminhos alternativos que usuários podem encontrar em cenários reais. Estes diagramas incluem contexto sobre quando escolher diferentes opções e implicações de cada escolha.

Elementos interativos como checklists, templates e calculadoras são incorporados quando apropriado, transformando documentação passiva em ferramentas ativas que facilitam execução de tarefas.

Vídeos e animações são utilizados para demonstrar fluxos complexos que são difíceis de comunicar através de texto e imagens estáticas. Estes elementos são especialmente valiosos para onboarding de novos usuários e demonstração de funcionalidades avançadas.

### Personalização por Contexto de Uso

O template de usuário implementa personalização baseada em diferentes contextos de uso, reconhecendo que mesmo dentro da categoria "usuário final" existem necessidades e níveis de expertise significativamente diferentes.

Usuários iniciantes recebem documentação com mais contexto explicativo, exemplos básicos e orientação passo-a-passo detalhada. Usuários experientes podem acessar versões mais concisas focadas em funcionalidades avançadas e casos de uso complexos.

Diferentes roles organizacionais recebem documentação customizada que enfatiza funcionalidades mais relevantes para suas responsabilidades específicas. Administradores veem informações sobre configuração e gerenciamento, enquanto usuários finais focam em funcionalidades operacionais diárias.

A personalização também considera diferentes contextos de acesso, com versões otimizadas para consulta rápida durante execução de tarefas versus versões mais completas para aprendizado e treinamento.

## Template para Documentação Executiva

### Perspectiva Estratégica e de Negócio

O template para documentação executiva representa a transformação mais radical de informação técnica, convertendo detalhes de implementação em insights estratégicos que informam decisões de negócio. Esta documentação foca em impactos organizacionais, implicações financeiras e alinhamento com objetivos estratégicos.

A linguagem utilizada é orientada a resultados de negócio, evitando detalhes técnicos em favor de métricas que executivos utilizam para avaliar performance organizacional. Conceitos técnicos são traduzidos em termos de capacidades de negócio, vantagens competitivas e riscos operacionais.

A estrutura prioriza informações que executivos precisam para tomada de decisões, incluindo investimentos necessários, retornos esperados, riscos identificados e cronogramas de implementação. Esta orientação para ação facilita aprovação de recursos e alinhamento organizacional.

Contexto competitivo e de mercado é incorporado quando relevante, posicionando decisões técnicas dentro de landscape mais amplo de estratégia organizacional e posicionamento competitivo.

### Prompt Template para IA - Documentação Executiva

```
ROLE: You are a senior business analyst and strategic consultant who specializes in translating technical capabilities into business value and strategic insights. Your documentation informs executive decision-making and strategic planning.

CONTEXT: You are creating executive documentation about [SYSTEM_COMPONENT] that has undergone [CHANGE_TYPE]. The technical analysis reveals [BUSINESS_IMPACT_SUMMARY].

AUDIENCE: C-level executives, senior managers, and business stakeholders who need to understand business implications of technical decisions and changes. They are focused on strategic outcomes, financial impact, and organizational capabilities.

DOCUMENTATION REQUIREMENTS:

1. EXECUTIVE SUMMARY
   - Key business impacts and strategic implications
   - Financial implications (costs, savings, revenue opportunities)
   - Risk assessment and mitigation strategies
   - Recommended actions and decision points

2. BUSINESS VALUE ANALYSIS
   - Quantified benefits and return on investment
   - Competitive advantages and market positioning
   - Operational efficiency improvements
   - Customer experience enhancements

3. STRATEGIC ALIGNMENT
   - Connection to organizational goals and initiatives
   - Support for business growth and scalability
   - Alignment with digital transformation objectives
   - Contribution to competitive differentiation

4. RISK AND COMPLIANCE
   - Technical risks translated to business risks
   - Compliance and regulatory considerations
   - Security implications and mitigation strategies
   - Business continuity and disaster recovery impact

5. RESOURCE REQUIREMENTS
   - Investment needs (financial, human, technological)
   - Timeline and milestone expectations
   - Organizational change management requirements
   - Training and capability development needs

6. SUCCESS METRICS
   - Key performance indicators and measurement strategies
   - Expected outcomes and success criteria
   - Monitoring and reporting recommendations
   - Long-term strategic benefits

STYLE GUIDELINES:
- Focus on business outcomes rather than technical details
- Use executive-level language and terminology
- Include quantified benefits and ROI analysis
- Highlight strategic implications and competitive advantages
- Present information in executive summary format
- Use charts and graphs to visualize key metrics
- Include clear recommendations and next steps
- Keep technical explanations minimal and business-focused

OUTPUT FORMAT: Generate executive-level documentation in Markdown format with executive summary, key findings, strategic recommendations, and supporting data visualizations.

TECHNICAL ANALYSIS: [INSERT_ANALYSIS_DATA]

Generate the executive documentation now:
```

### Métricas de Negócio e ROI

A documentação executiva inclui análise quantitativa rigorosa de impactos de negócio, utilizando métricas que executivos reconhecem e valorizam. Return on Investment (ROI) é calculado não apenas para custos diretos de desenvolvimento, mas incluindo impactos em produtividade, redução de riscos e capacitação de novas oportunidades de negócio.

Análise de custo-benefício considera não apenas investimentos iniciais, mas custos totais de propriedade ao longo do ciclo de vida do sistema. Esta perspectiva de longo prazo é essencial para decisões executivas que devem considerar sustentabilidade financeira e estratégica.

Métricas de produtividade traduzem melhorias técnicas em impactos operacionais mensuráveis, como redução de tempo de desenvolvimento, diminuição de bugs em produção e aceleração de time-to-market para novos recursos.

Análise de risco quantifica não apenas probabilidades de problemas técnicos, mas impactos potenciais em receita, reputação e posicionamento competitivo. Esta quantificação facilita decisões informadas sobre investimentos em mitigação de riscos.

### Alinhamento Estratégico e Competitivo

A documentação executiva posiciona decisões técnicas dentro de contexto estratégico mais amplo, demonstrando como investimentos em tecnologia suportam objetivos organizacionais de longo prazo. Esta conexão é essencial para justificar investimentos e garantir alinhamento organizacional.

Análise competitiva identifica como capacidades técnicas se traduzem em vantagens competitivas sustentáveis, incluindo diferenciação de produto, eficiência operacional e capacidade de inovação. Esta perspectiva ajuda executivos a entender valor estratégico de investimentos técnicos.

Considerações de escalabilidade são apresentadas em termos de capacidade organizacional para crescimento e adaptação a mudanças de mercado. Esta perspectiva de crescimento é crítica para organizações em expansão ou mercados dinâmicos.

Implicações regulatórias e de compliance são traduzidas em riscos de negócio e oportunidades de diferenciação, especialmente relevantes em indústrias altamente regulamentadas onde compliance técnica pode ser vantagem competitiva significativa.


## Templates Específicos para Stack React/Node/Supabase/Prisma

### Template Especializado para Componentes React

O template para componentes React reconhece as particularidades únicas do desenvolvimento React moderno, incluindo padrões como hooks, context, suspense e concurrent features. A documentação gerada adapta-se automaticamente ao tipo de componente identificado, fornecendo informações relevantes para functional components, class components, higher-order components e custom hooks.

Para functional components, o template foca em análise de props, state management através de hooks, efeitos colaterais e padrões de otimização como memoization. A documentação inclui não apenas interface do componente, mas também considerações de performance, padrões de re-render e estratégias de debugging.

Custom hooks recebem tratamento especializado que documenta não apenas funcionalidade, mas também padrões de reutilização, dependências e efeitos colaterais. Esta documentação é especialmente valiosa para hooks complexos que encapsulam lógica de negócio ou integração com APIs externas.

Context providers são documentados com foco em arquitetura de dados, estratégias de otimização e padrões de consumo. A documentação inclui exemplos de uso em diferentes cenários e considerações sobre performance quando context é utilizado em componentes deeply nested.

#### Prompt Específico para React

```
ROLE: You are a React specialist and component library maintainer with deep expertise in modern React patterns, performance optimization, and developer experience.

CONTEXT: Analyzing React component: [COMPONENT_NAME] of type [COMPONENT_TYPE] with the following characteristics: [COMPONENT_ANALYSIS]

TECHNICAL DOCUMENTATION STRUCTURE:

1. COMPONENT OVERVIEW
   - Purpose and responsibility within application architecture
   - Component type (functional, class, HOC, custom hook)
   - Key dependencies and integrations
   - Performance characteristics and optimization level

2. PROPS INTERFACE
   ```typescript
   interface [ComponentName]Props {
     // Generate complete TypeScript interface based on analysis
   }
   ```
   - Detailed prop descriptions with business context
   - Required vs optional props with default values
   - Prop validation and error handling
   - Performance implications of prop changes

3. STATE MANAGEMENT
   - Hook usage patterns and state structure
   - State update strategies and batching considerations
   - Side effects and cleanup patterns
   - Context consumption and provider relationships

4. PERFORMANCE CONSIDERATIONS
   - Re-render triggers and optimization opportunities
   - Memoization strategies (useMemo, useCallback, React.memo)
   - Bundle size impact and code splitting opportunities
   - Profiling recommendations and common bottlenecks

5. USAGE EXAMPLES
   ```jsx
   // Basic usage
   <ComponentName prop1="value" prop2={data} />
   
   // Advanced patterns
   // Generate context-specific examples
   ```

6. TESTING STRATEGIES
   - Unit testing approaches with React Testing Library
   - Integration testing patterns
   - Mocking strategies for dependencies
   - Accessibility testing considerations

USER DOCUMENTATION STRUCTURE:

1. WHAT IT DOES
   - Plain language description of component purpose
   - When and why to use this component
   - Visual examples or screenshots if applicable

2. HOW TO USE IT
   - Step-by-step implementation guide
   - Common configuration options
   - Integration with other components

3. CUSTOMIZATION OPTIONS
   - Available props explained in business terms
   - Styling and theming options
   - Behavioral customizations

4. COMMON PATTERNS
   - Typical use cases with examples
   - Best practices for implementation
   - Common mistakes to avoid

EXECUTIVE DOCUMENTATION STRUCTURE:

1. BUSINESS VALUE
   - User experience improvements delivered
   - Development efficiency gains
   - Maintenance and scalability benefits

2. TECHNICAL INVESTMENT
   - Development time and resources used
   - Performance impact on application
   - Future maintenance requirements

3. STRATEGIC ALIGNMENT
   - Contribution to product goals
   - Reusability across features
   - Technical debt reduction

Generate documentation for all three levels based on this analysis: [INSERT_ANALYSIS]
```

### Template Especializado para APIs Node.js

O template para APIs Node.js foca em documentação de endpoints, middleware, autenticação e padrões arquiteturais específicos do ecossistema Node.js. A documentação gerada inclui não apenas especificações técnicas, mas também considerações operacionais como monitoring, logging e deployment.

Para endpoints de API, o template gera documentação no formato OpenAPI/Swagger automaticamente, incluindo schemas de request/response, códigos de status, exemplos de uso e considerações de segurança. Esta documentação é imediatamente utilizável por ferramentas de desenvolvimento e testing.

Middleware chains são documentados com foco em ordem de execução, responsabilidades específicas e impactos em performance. A documentação inclui exemplos de configuração e troubleshooting para problemas comuns relacionados a middleware.

Padrões de autenticação e autorização recebem documentação detalhada que inclui não apenas implementação técnica, but também considerações de segurança, compliance e user experience. Esta documentação é crítica para manutenção de sistemas seguros e auditáveis.

#### Prompt Específico para Node.js APIs

```
ROLE: You are a backend architect and API design specialist with expertise in Node.js, Express, security, and scalable system design.

CONTEXT: Documenting Node.js API endpoints and services: [API_ANALYSIS]

TECHNICAL DOCUMENTATION:

1. API SPECIFICATION
   ```yaml
   # Generate OpenAPI 3.0 specification
   openapi: 3.0.0
   info:
     title: [API_NAME]
     version: [VERSION]
   paths:
     # Generate complete path specifications
   ```

2. ENDPOINT DOCUMENTATION
   - HTTP methods and URL patterns
   - Request/response schemas with validation rules
   - Authentication and authorization requirements
   - Rate limiting and throttling policies
   - Error responses and status codes

3. MIDDLEWARE ANALYSIS
   - Middleware chain order and dependencies
   - Request/response transformation logic
   - Error handling and logging strategies
   - Performance impact and optimization opportunities

4. SECURITY IMPLEMENTATION
   - Authentication mechanisms (JWT, OAuth, etc.)
   - Authorization patterns and role-based access
   - Input validation and sanitization
   - Security headers and CORS configuration

5. PERFORMANCE AND SCALABILITY
   - Response time benchmarks and SLA targets
   - Caching strategies and invalidation patterns
   - Database query optimization
   - Horizontal scaling considerations

6. OPERATIONAL CONCERNS
   - Monitoring and alerting setup
   - Logging patterns and structured data
   - Health check endpoints and diagnostics
   - Deployment and rollback procedures

USER DOCUMENTATION:

1. API OVERVIEW
   - What the API does in business terms
   - Authentication setup and API key management
   - Base URLs and environment differences
   - Rate limits and usage guidelines

2. GETTING STARTED
   - Authentication walkthrough
   - First API call examples
   - Common integration patterns
   - SDK and client library recommendations

3. ENDPOINT REFERENCE
   - Business-focused endpoint descriptions
   - Request examples with real data
   - Response format explanations
   - Error handling guidance

4. INTEGRATION GUIDES
   - Common use case implementations
   - Best practices for error handling
   - Webhook setup and management
   - Testing and debugging tips

EXECUTIVE DOCUMENTATION:

1. API STRATEGY
   - Business capabilities enabled by API
   - Integration opportunities and partnerships
   - Developer ecosystem and adoption metrics
   - Competitive positioning and differentiation

2. OPERATIONAL METRICS
   - Usage statistics and growth trends
   - Performance benchmarks and SLA compliance
   - Cost per request and scaling economics
   - Security posture and compliance status

3. STRATEGIC ROADMAP
   - Planned enhancements and new capabilities
   - Deprecation timeline for legacy endpoints
   - Investment requirements for scaling
   - Risk assessment and mitigation strategies

Generate comprehensive documentation based on: [INSERT_API_ANALYSIS]
```

### Template Especializado para Schema Prisma/Supabase

O template para documentação de banco de dados e schema Prisma reconhece a importância crítica de documentação de dados precisa e acessível. A documentação gerada inclui não apenas estrutura técnica, mas também contexto de negócio, regras de integridade e padrões de acesso.

Para modelos Prisma, o template documenta não apenas campos e tipos, mas também relacionamentos, constraints, índices e implicações de performance. A documentação inclui exemplos de queries comuns e padrões de otimização específicos para diferentes tipos de workload.

Políticas de Row Level Security (RLS) do Supabase recebem documentação especializada que traduz regras técnicas em políticas de negócio compreensíveis. Esta documentação é essencial para manutenção de segurança adequada conforme aplicação evolui.

Migrations e mudanças de schema são documentadas com foco em impactos operacionais, estratégias de rollback e considerações de downtime. Esta documentação é crítica para operações de deployment seguras e confiáveis.

#### Prompt Específico para Prisma/Supabase

```
ROLE: You are a database architect and data modeling expert with deep knowledge of Prisma ORM, Supabase, PostgreSQL, and data governance best practices.

CONTEXT: Analyzing database schema and data models: [SCHEMA_ANALYSIS]

TECHNICAL DOCUMENTATION:

1. DATA MODEL OVERVIEW
   ```prisma
   // Generate complete Prisma schema with annotations
   model [ModelName] {
     // Include all fields with detailed comments
   }
   ```

2. ENTITY RELATIONSHIP ANALYSIS
   - Complete ER diagram description
   - Relationship types and cardinalities
   - Foreign key constraints and cascade behaviors
   - Index strategy and query optimization

3. DATA INTEGRITY RULES
   - Validation constraints and business rules
   - Unique constraints and composite keys
   - Check constraints and domain validation
   - Referential integrity and orphan prevention

4. SECURITY POLICIES
   - Row Level Security (RLS) policy documentation
   - Role-based access patterns
   - Data privacy and compliance considerations
   - Audit trail and change tracking

5. PERFORMANCE OPTIMIZATION
   - Index analysis and query performance
   - Partitioning strategies for large tables
   - Query patterns and optimization opportunities
   - Connection pooling and resource management

6. MIGRATION STRATEGIES
   - Schema evolution and versioning
   - Data migration patterns and rollback procedures
   - Zero-downtime deployment considerations
   - Backup and recovery procedures

USER DOCUMENTATION:

1. DATA STRUCTURE OVERVIEW
   - Business entities and their relationships
   - Data flow and lifecycle management
   - Common data operations and workflows
   - Data quality and validation rules

2. WORKING WITH DATA
   - How to create, read, update, and delete records
   - Understanding data relationships
   - Data export and import procedures
   - Common queries and reporting patterns

3. DATA GOVERNANCE
   - Data access policies and permissions
   - Data retention and archival policies
   - Privacy controls and data subject rights
   - Data quality monitoring and maintenance

4. TROUBLESHOOTING
   - Common data issues and resolutions
   - Performance problems and optimization
   - Data consistency and integrity checks
   - Support escalation procedures

EXECUTIVE DOCUMENTATION:

1. DATA STRATEGY
   - Data as a strategic asset and competitive advantage
   - Data governance and compliance posture
   - Data quality metrics and improvement initiatives
   - Data-driven decision making capabilities

2. OPERATIONAL METRICS
   - Database performance and availability metrics
   - Data growth trends and capacity planning
   - Cost optimization and resource utilization
   - Security incidents and compliance status

3. STRATEGIC INITIATIVES
   - Data modernization and migration projects
   - Analytics and business intelligence roadmap
   - Data integration and API strategy
   - Investment requirements and ROI projections

Generate multi-level documentation for: [INSERT_SCHEMA_ANALYSIS]
```

## Sistema de Personalização Dinâmica

### Adaptação Baseada em Contexto

O sistema de templates implementa personalização dinâmica que adapta conteúdo baseado não apenas no tipo de audiência, mas também em contexto específico de uso, histórico de interação e preferências identificadas. Esta personalização vai além de simples seleção de template, modificando dinamicamente estrutura, profundidade e foco do conteúdo gerado.

Para usuários técnicos, o sistema analisa histórico de acesso para identificar áreas de interesse específico, priorizando informações sobre performance, segurança ou arquitetura baseado em padrões de uso anteriores. Esta personalização reduz tempo necessário para encontrar informações relevantes e melhora produtividade geral.

Usuários de negócio recebem personalização baseada em role organizacional e responsabilidades específicas. Gerentes de produto veem informações diferentes de administradores de sistema, mesmo quando acessando documentação sobre o mesmo componente técnico.

A personalização também considera contexto temporal, adaptando conteúdo baseado em fase de projeto, proximidade de deadlines ou eventos organizacionais relevantes. Durante períodos de release, documentação pode enfatizar aspectos de testing e deployment, enquanto durante fases de planejamento, foco pode ser em capacidades e roadmap.

### Machine Learning para Otimização de Templates

O sistema implementa algoritmos de machine learning que analisam feedback de usuários, padrões de acesso e métricas de engajamento para otimizar continuamente templates e estratégias de personalização. Este aprendizado automático garante que documentação melhore ao longo do tempo sem necessidade de intervenção manual constante.

Análise de sentimento em feedback de usuários identifica aspectos de documentação que são mais ou menos úteis, orientando ajustes em templates e prompts de IA. Esta análise vai além de ratings simples, identificando padrões específicos em linguagem e estrutura que correlacionam com satisfação de usuários.

Padrões de navegação e tempo de permanência em diferentes seções de documentação informam otimizações de estrutura e organização de conteúdo. Seções que são frequentemente ignoradas podem ser reorganizadas ou removidas, enquanto informações frequentemente acessadas podem ser promovidas para posições mais proeminentes.

A/B testing automático de diferentes versões de templates permite identificação empírica de abordagens mais eficazes para diferentes tipos de conteúdo e audiências. Este testing é implementado de forma transparente, sem impactar experiência de usuários individuais.

### Integração com Sistemas de Feedback

O sistema de templates integra-se com múltiplos canais de feedback para coleta contínua de informações sobre qualidade e utilidade da documentação gerada. Feedback é coletado não apenas através de ratings explícitos, mas também através de análise comportamental e métricas de engajamento.

Integração com sistemas de ticketing e suporte identifica lacunas na documentação através de análise de perguntas frequentes e problemas reportados. Padrões em tickets de suporte indicam áreas onde documentação pode ser melhorada ou expandida.

Análise de commits e pull requests identifica correlações entre qualidade da documentação e produtividade de desenvolvimento. Componentes com documentação de alta qualidade tendem a ter menos bugs e modificações mais rápidas, validando eficácia de diferentes abordagens de documentação.

Surveys periódicos e entrevistas com usuários fornecem feedback qualitativo que complementa métricas quantitativas, oferecendo insights sobre necessidades não atendidas e oportunidades de melhoria que podem não ser evidentes através de dados comportamentais apenas.

## Versionamento e Evolução de Templates

### Controle de Versão Semântico

O sistema de templates implementa versionamento semântico que permite evolução controlada de templates sem quebrar documentação existente. Mudanças major em templates são implementadas como novas versões que coexistem com versões anteriores, permitindo migração gradual.

Mudanças minor em templates focam em melhorias de qualidade e adição de funcionalidades que não alteram estrutura fundamental da documentação gerada. Estas mudanças são aplicadas automaticamente a nova documentação, mas não afetam documentos existentes a menos que regeneração seja explicitamente solicitada.

Patches em templates corrigem bugs ou problemas de qualidade identificados através de feedback de usuários ou análise automática. Estas correções são aplicadas retroativamente quando possível, melhorando qualidade de documentação existente.

O sistema mantém histórico completo de mudanças em templates, permitindo rollback quando mudanças causam degradação na qualidade ou satisfação de usuários. Este histórico também facilita análise de impacto de mudanças específicas em métricas de qualidade.

### Migração e Compatibilidade

Estratégias de migração são implementadas para facilitar transição entre versões de templates sem perda de customizações ou configurações específicas. Migrations automáticas convertem configurações de versões antigas para formatos compatíveis com versões novas quando possível.

Testes de compatibilidade são executados automaticamente quando novas versões de templates são desenvolvidas, garantindo que mudanças não quebrem funcionalidade existente ou causem regressões em qualidade de documentação.

Documentação de breaking changes é gerada automaticamente quando mudanças incompatíveis são introduzidas, fornecendo orientação clara sobre como adaptar configurações existentes para novas versões.

O sistema suporta execução paralela de múltiplas versões de templates, permitindo comparação direta de qualidade e facilitando decisões sobre quando migrar para versões mais recentes.

### Extensibilidade e Customização

A arquitetura de templates é projetada para extensibilidade, permitindo organizações adicionar templates customizados ou modificar templates existentes para atender necessidades específicas. Esta customização é implementada através de sistema de plugins que não interfere com funcionalidade core.

Templates customizados podem herdar funcionalidade de templates base, reduzindo duplicação de código e facilitando manutenção. Esta herança permite organizações focarem em aspectos únicos de suas necessidades sem reimplementar funcionalidade comum.

O sistema fornece APIs que permitem integração com ferramentas externas de documentação, permitindo que templates gerem conteúdo em formatos específicos ou integrem com workflows existentes de publicação e distribuição.

Validação automática de templates customizados garante que modificações não introduzam problemas de qualidade ou compatibilidade. Esta validação inclui testes de geração de conteúdo, análise de performance e verificação de aderência a padrões de qualidade estabelecidos.

