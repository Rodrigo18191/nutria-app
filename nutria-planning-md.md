# PLANNING.md - Assistente Nutria 🥗

> **Documento de Planejamento Estratégico e Técnico**  
> Versão 1.0.0 | Última atualização: Agosto 2025

---

## 📌 SUMÁRIO

1. [Visão do Produto](#-visão-do-produto)
2. [Arquitetura do Sistema](#-arquitetura-do-sistema)
3. [Pilha de Tecnologia](#-pilha-de-tecnologia)
4. [Ferramentas de Desenvolvimento](#-ferramentas-de-desenvolvimento)
5. [Infraestrutura e DevOps](#-infraestrutura-e-devops)
6. [Estimativas e Custos](#-estimativas-e-custos)
7. [Roadmap de Desenvolvimento](#-roadmap-de-desenvolvimento)
8. [Riscos e Contingências](#-riscos-e-contingências)

---

## 🎯 VISÃO DO PRODUTO

### Declaração de Visão

> **"Tornar o controle nutricional tão simples quanto mandar um áudio no WhatsApp, através de uma IA que elimina 100% da fricção no tracking alimentar."**

### Proposta de Valor Única (UVP)

```mermaid
graph LR
    A[Usuário fala/digita] --> B[IA processa]
    B --> C[Dashboard atualiza]
    C --> D[Meta alcançada]
    
    style A fill:#667eea
    style D fill:#4caf50
```

| Dimensão | Apps Tradicionais | Assistente Nutria |
|----------|------------------|-------------------|
| **Tempo para registrar** | 2-5 minutos | 10 segundos |
| **Cliques necessários** | 10-20 cliques | Zero cliques |
| **Curva de aprendizado** | 1-2 semanas | Instantâneo |
| **Taxa de abandono D7** | 87% | <40% (meta) |
| **Precisão nutricional** | Manual/estimada | IA calculada |

### Objetivos SMART

#### Q1 2025 (MVP)
- **S**pecific: Lançar MVP funcional com 10 comandos core
- **M**easurable: 100 usuários beta ativos
- **A**chievable: 3 desenvolvedores, 3 meses
- **R**elevant: Validar hipótese de "zero fricção"
- **T**ime-bound: 12 semanas (até março 2025)

#### Q2 2025 (Growth)
- 1.000 usuários ativos mensais
- 40% de retenção D30
- NPS > 50
- Break-even operacional

#### Q3-Q4 2025 (Scale)
- 10.000 usuários ativos
- Modelo premium lançado
- Parcerias com nutricionistas
- Expansão para América Latina

### Personas Detalhadas

#### 👤 Persona Primária: "Marina, 32 anos"
```yaml
Demografia:
  - Idade: 28-35 anos
  - Renda: R$ 5.000-15.000/mês
  - Educação: Superior completo
  - Localização: Capitais brasileiras

Comportamento:
  - Já tentou MyFitnessPal 3x e desistiu
  - Usa WhatsApp 50+ vezes/dia
  - Faz 2-3 refeições fora de casa
  - Tem meta de perder 5-10kg

Dores:
  - "Não tenho tempo para ficar cadastrando comida"
  - "É muito chato procurar cada alimento"
  - "Sempre esqueço de registrar"
  - "Não sei as quantidades exatas"

Jobs to be Done:
  - Controlar calorias sem esforço
  - Saber se está no caminho certo
  - Não sentir culpa ao comer
  - Ter flexibilidade na dieta
```

#### 👤 Persona Secundária: "Carlos, 45 anos"
```yaml
Demografia:
  - Idade: 40-50 anos
  - Renda: R$ 10.000-25.000/mês
  - Educação: Pós-graduação
  - Localização: São Paulo/Rio

Comportamento:
  - Pré-diabético ou hipertenso
  - Consulta nutricionista a cada 3 meses
  - Almoça fora todos os dias
  - Usa tecnologia pragmaticamente

Dores:
  - "Preciso controlar por saúde, não estética"
  - "Médico mandou emagrecer urgente"
  - "Não entendo de macronutrientes"
  - "Preciso de algo que funcione de verdade"

Jobs to be Done:
  - Controlar saúde preventivamente
  - Reportar progresso ao médico
  - Formar hábitos sustentáveis
  - Simplicidade absoluta
```

### Métricas North Star

```python
# Métrica Principal: Weekly Active Commands (WAC)
WAC = usuarios_que_deram_5+_comandos_na_semana / total_usuarios_ativos

# Métricas de Suporte:
- Tempo médio de registro: < 30 segundos
- Taxa de compreensão da IA: > 85%
- Comandos por sessão: > 3
- Sessões por semana: > 5
```

---

## 🏗️ ARQUITETURA DO SISTEMA

### Visão Geral da Arquitetura

```mermaid
graph TB
    subgraph "Cliente Mobile"
        A[Flutter App]
        B[Voice Input]
        C[Local Cache]
    end
    
    subgraph "Backend Services"
        D[Firebase Auth]
        E[Firestore DB]
        F[Cloud Functions]
    end
    
    subgraph "AI Services"
        G[GPT-4 API]
        H[Claude API Fallback]
    end
    
    subgraph "External APIs"
        I[FatSecret API]
        J[Tabela TACO]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    F --> G
    F --> H
    F --> I
    F --> J
    
    style A fill:#667eea
    style G fill:#4caf50
```

### Clean Architecture Layers

```
┌─────────────────────────────────────────────┐
│            Presentation Layer               │
│         (UI, Widgets, Controllers)          │
├─────────────────────────────────────────────┤
│              Domain Layer                   │
│      (Use Cases, Entities, Interfaces)     │
├─────────────────────────────────────────────┤
│               Data Layer                    │
│   (Repositories, Models, Data Sources)      │
├─────────────────────────────────────────────┤
│           External Layer                    │
│      (APIs, Database, Device APIs)          │
└─────────────────────────────────────────────┘
```

### Fluxo de Dados Detalhado

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as App
    participant V as Voice/Text
    participant AI as IA Service
    participant DB as Database
    participant UI as Dashboard
    
    U->>A: "Comi um hambúrguer"
    A->>V: Processa input
    V->>AI: Enviar comando
    AI->>AI: Processar NLP
    AI->>DB: Buscar dados nutricionais
    DB->>AI: Retornar valores
    AI->>A: JSON estruturado
    A->>DB: Salvar refeição
    A->>UI: Atualizar interface
    UI->>U: Feedback visual
```

### Decisões Arquiteturais (ADRs)

#### ADR-001: Flutter para Cross-Platform
```yaml
Status: Aceito
Contexto: Precisamos de app iOS e Android com time pequeno
Decisão: Usar Flutter ao invés de nativo
Consequências:
  Positivas:
    - Um código para duas plataformas
    - Hot reload acelera desenvolvimento
    - Performance próxima do nativo
  Negativas:
    - Bundle size maior (~15MB base)
    - Algumas APIs nativas precisam plugins
  Mitigação:
    - Code splitting e tree shaking
    - Lazy loading de features
```

#### ADR-002: Firebase como BaaS
```yaml
Status: Aceito
Contexto: Precisamos de backend escalável sem time de infra
Decisão: Firebase ao invés de backend próprio
Consequências:
  Positivas:
    - Zero configuração de servidor
    - Escala automaticamente
    - Auth, DB, Analytics integrados
  Negativas:
    - Vendor lock-in
    - Custos podem escalar rapidamente
  Mitigação:
    - Abstrair Firebase atrás de interfaces
    - Monitorar uso e otimizar queries
```

#### ADR-003: GPT-4 com Fallback
```yaml
Status: Aceito
Contexto: IA é core do produto mas precisa ser confiável
Decisão: GPT-4 principal, Claude 3 fallback
Consequências:
  Positivas:
    - Redundância garante uptime
    - Melhor compreensão de português
    - Possibilidade de A/B testing
  Negativas:
    - Complexidade de manter 2 integrações
    - Custos duplicados
  Mitigação:
    - Interface abstrata para AI providers
    - Cache agressivo de respostas
```

### Padrões de Design

#### Repository Pattern
```dart
abstract class MealRepository {
  Future<Either<Failure, Meal>> addMeal(MealData data);
  Future<Either<Failure, List<Meal>>> getTodayMeals();
  Future<Either<Failure, void>> deleteMeal(String id);
}

class MealRepositoryImpl implements MealRepository {
  final RemoteDataSource remote;
  final LocalDataSource local;
  final NetworkInfo network;
  
  // Implementação com cache e sync
}
```

#### BLoC Pattern
```dart
class DashboardBloc extends Bloc<DashboardEvent, DashboardState> {
  final GetTodayMeals getTodayMeals;
  final ProcessVoiceCommand processCommand;
  
  DashboardBloc() : super(DashboardInitial()) {
    on<LoadDashboard>(_onLoadDashboard);
    on<VoiceCommandReceived>(_onVoiceCommand);
  }
}
```

---

## 💻 PILHA DE TECNOLOGIA

### Frontend Mobile

| Tecnologia | Versão | Justificativa | Alternativa Considerada |
|------------|--------|---------------|------------------------|
| **Flutter** | 3.19+ | Cross-platform, hot reload, performance | React Native |
| **Dart** | 3.3+ | Null safety, strong typing | TypeScript/JS |
| **BLoC** | 8.1+ | Separação clara de lógica/UI, testável | Riverpod |
| **Flutter Animate** | 4.3+ | Animações declarativas e performáticas | Rive |
| **Google Fonts** | 6.1+ | Fontes otimizadas, cache automático | Custom fonts |

### Backend & Infraestrutura

| Tecnologia | Versão | Justificativa | Alternativa Considerada |
|------------|--------|---------------|------------------------|
| **Firebase Auth** | 4.15+ | OAuth integrado, seguro, escalável | Auth0 |
| **Cloud Firestore** | 4.13+ | Real-time, offline support, NoSQL | PostgreSQL |
| **Cloud Functions** | 4.5+ | Serverless, auto-scaling, event-driven | AWS Lambda |
| **Firebase Analytics** | 10.7+ | Gratuito, integrado, insights móveis | Mixpanel |
| **Firebase Crashlytics** | 3.4+ | Crash reporting automático | Sentry |

### Inteligência Artificial

| Tecnologia | Versão | Justificativa | Alternativa Considerada |
|------------|--------|---------------|------------------------|
| **OpenAI GPT-4** | Latest | Melhor compreensão de contexto | GPT-3.5 |
| **Anthropic Claude 3** | Latest | Fallback, ótimo português | Gemini Pro |
| **LangChain** | 0.1+ | Orquestração de LLMs | Custom |
| **Pinecone** | - | Vector DB para contexto (futuro) | Weaviate |

### APIs Externas

| Serviço | Tipo | Limite Free | Custo | Uso Planejado |
|---------|------|-------------|-------|---------------|
| **FatSecret API** | Nutricional | 5.000/dia | Free | Dados internacionais |
| **Tabela TACO** | Nutricional | Ilimitado | Free | Base brasileira |
| **Google Speech-to-Text** | Voice | 60 min/mês | $0.006/15s | Comandos de voz |
| **Google Text-to-Speech** | Voice | 4M chars/mês | $4/1M chars | Feedback de voz |

### Armazenamento Local

| Tecnologia | Uso | Justificativa |
|------------|-----|---------------|
| **SQLite** | Cache de refeições | Offline-first, queries SQL |
| **SharedPreferences** | User settings | Key-value simples |
| **Secure Storage** | Tokens/API keys | Criptografado |
| **File System** | Imagens/exports | Cache de assets |

---

## 🛠️ FERRAMENTAS DE DESENVOLVIMENTO

### IDEs e Editores

| Ferramenta | Versão | Uso | Configuração Especial |
|------------|--------|-----|----------------------|
| **VS Code** | Latest | IDE principal | Extensions: Flutter, Dart, Bloc |
| **Android Studio** | Hedgehog+ | Android builds | Flutter plugin, emuladores |
| **Xcode** | 15+ | iOS builds | Certificados, provisioning |

### Controle de Versão

```bash
# Estrutura de Branches
main          # Produção
├── develop   # Desenvolvimento
├── feature/* # Novas features
├── bugfix/*  # Correções
└── release/* # Preparação release

# Hooks Configurados
pre-commit:
  - flutter analyze
  - flutter format
  - flutter test

commit-msg:
  - conventional commits
```

### Ferramentas de Build e Deploy

| Ferramenta | Uso | Configuração |
|------------|-----|--------------|
| **Fastlane** | Automação deploy | iOS + Android lanes |
| **GitHub Actions** | CI/CD | Build, test, deploy |
| **Firebase App Distribution** | Beta testing | Grupos de teste |
| **Codemagic** | Build cloud | Backup CI/CD |

### Qualidade de Código

```yaml
# analysis_options.yaml
analyzer:
  strong-mode:
    implicit-casts: false
    implicit-dynamic: false
  errors:
    missing_required_param: error
    missing_return: error
  
linter:
  rules:
    - always_declare_return_types
    - avoid_print
    - prefer_const_constructors
    - sort_constructors_first
```

### Testing Stack

| Tipo | Ferramenta | Coverage Mínimo | Frequência |
|------|------------|-----------------|------------|
| **Unit Tests** | flutter_test | 80% | Every commit |
| **Widget Tests** | flutter_test | 70% | Every PR |
| **Integration Tests** | integration_test | Core flows | Before release |
| **E2E Tests** | Patrol | Happy paths | Weekly |
| **Performance** | Flutter DevTools | 60 FPS | Sprint end |

### Ferramentas de Design

| Ferramenta | Uso | Responsável |
|------------|-----|-------------|
| **Figma** | UI/UX Design | Designer |
| **Whimsical** | Fluxogramas | PM/Dev |
| **Miro** | Brainstorming | Time todo |
| **Lottie** | Animações | Designer |

### Monitoramento e Analytics

```dart
// Eventos para Rastrear
class AnalyticsEvents {
  static const COMMAND_SENT = 'command_sent';
  static const MEAL_ADDED = 'meal_added';
  static const GOAL_ACHIEVED = 'goal_achieved';
  static const AI_ERROR = 'ai_error';
  static const ONBOARDING_COMPLETE = 'onboarding_complete';
}

// KPIs Dashboard
- Comandos por usuário/dia
- Taxa de sucesso IA
- Tempo médio de resposta
- Retenção D1/D7/D30
- Crashes por sessão
```

### Ferramentas de Produtividade

| Ferramenta | Uso | Integração |
|------------|-----|------------|
| **Linear** | Issue tracking | GitHub sync |
| **Notion** | Documentação | Templates prontos |
| **Slack** | Comunicação | GitHub/Deploy notifs |
| **Postman** | API testing | Collections compartilhadas |

---

## 💰 ESTIMATIVAS E CUSTOS

### Custos de Desenvolvimento (3 meses)

| Item | Quantidade | Custo Unitário | Total |
|------|------------|----------------|-------|
| **Desenvolvedor Flutter Senior** | 1 x 3 meses | R$ 15.000/mês | R$ 45.000 |
| **Desenvolvedor Flutter Pleno** | 1 x 3 meses | R$ 10.000/mês | R$ 30.000 |
| **Designer UI/UX** | 1 x 1.5 mês | R$ 8.000/mês | R$ 12.000 |
| **Product Manager** | 0.5 x 3 meses | R$ 12.000/mês | R$ 18.000 |
| **QA Tester** | 0.5 x 2 meses | R$ 6.000/mês | R$ 6.000 |
| **TOTAL** | | | **R$ 111.000** |

### Custos Operacionais (Mensal)

```python
# Cenário: 1.000 usuários ativos
# Média: 10 comandos/dia por usuário

Firebase:
- Auth: $0 (free tier)
- Firestore: ~$50 (300k reads/writes)
- Functions: ~$20 (100k invocations)
- Storage: ~$10 (10GB)

AI APIs:
- GPT-4: ~$300 (10M tokens)
- Claude fallback: ~$50 (backup)

External APIs:
- Speech-to-text: ~$60
- FatSecret: $0 (free tier)

Infrastructure:
- Domains: $5
- Apple Developer: $8
- Google Play: $2

Total Mensal: ~$505
Custo por Usuário: ~$0.50
```

### Projeção de Escala

| Usuários | Custo/Mês | Receita Necessária | Break-even Price |
|----------|-----------|-------------------|------------------|
| 100 | R$ 250 | R$ 250 | R$ 2.50/user |
| 1.000 | R$ 2.500 | R$ 2.500 | R$ 2.50/user |
| 10.000 | R$ 20.000 | R$ 20.000 | R$ 2.00/user |
| 100.000 | R$ 150.000 | R$ 150.000 | R$ 1.50/user |

### ROI Esperado

```yaml
Investimento Inicial: R$ 111.000
Custo Operacional (6 meses): R$ 15.000
Total Investimento: R$ 126.000

Cenário Conservador (1000 users, R$ 9.90/mês):
- Receita Mensal: R$ 9.900
- Payback: 13 meses

Cenário Otimista (5000 users, R$ 9.90/mês):
- Receita Mensal: R$ 49.500
- Payback: 3 meses
```

---

## 📅 ROADMAP DE DESENVOLVIMENTO

### Sprint Planning (2 semanas cada)

```mermaid
gantt
    title Roadmap Assistente Nutria
    dateFormat  YYYY-MM-DD
    
    section Fundação
    Setup Projeto           :2025-01-01, 7d
    Autenticação           :7d
    Design System          :7d
    
    section Core IA
    Integração GPT-4       :14d
    Comandos Básicos       :14d
    Voice Input            :7d
    
    section Dashboard
    Círculo Calorias       :7d
    Cards Refeições        :7d
    Macros Display         :7d
    
    section Intelligence
    Base Nutricional       :14d
    Geração Plano          :14d
    
    section Polish
    Animations             :7d
    Testing               :14d
    Beta Launch           :7d
```

### Milestones Detalhados

#### 🎯 M1: Foundation (Semanas 1-2)
```markdown
Entregáveis:
- [ ] Projeto Flutter configurado
- [ ] CI/CD pipeline funcionando
- [ ] Firebase project setup
- [ ] Autenticação Google/Apple
- [ ] Design system implementado
- [ ] Estrutura de pastas Clean Arch

Critério de Sucesso:
- Build automatizado funcionando
- Login/logout funcionando
- Testes rodando no CI
```

#### 🎯 M2: AI Core (Semanas 3-4)
```markdown
Entregáveis:
- [ ] Integração GPT-4 funcionando
- [ ] Parser JSON de respostas
- [ ] 4 comandos básicos (add/remove/update/stats)
- [ ] Sistema de retry/fallback
- [ ] Voice-to-text implementado

Critério de Sucesso:
- 80% dos comandos compreendidos
- Resposta < 3 segundos
- Fallback funcionando
```

#### 🎯 M3: Visual Dashboard (Semanas 5-6)
```markdown
Entregáveis:
- [ ] Círculo animado de calorias
- [ ] Cards de refeições interativos
- [ ] Barras de macronutrientes
- [ ] Bottom navigation
- [ ] FAB para comandos

Critério de Sucesso:
- 60 FPS constante
- Animações suaves
- Responsivo em todos tamanhos
```

#### 🎯 M4: Intelligence (Semanas 7-8)
```markdown
Entregáveis:
- [ ] 100 alimentos TACO cadastrados
- [ ] Sistema de fuzzy matching
- [ ] Geração de plano alimentar
- [ ] Cálculo TMB/TDEE
- [ ] Histórico e patterns

Critério de Sucesso:
- 95% precisão nutricional
- Plano gerado < 30 segundos
- Sugestões relevantes
```

#### 🎯 M5: Polish & Beta (Semanas 9-10)
```markdown
Entregáveis:
- [ ] Onboarding interativo
- [ ] Notificações inteligentes
- [ ] Modo offline
- [ ] Export de dados
- [ ] 80% test coverage

Critério de Sucesso:
- 10 beta testers ativos
- NPS > 8
- Zero crashes críticos
```

#### 🎯 M6: Launch (Semanas 11-12)
```markdown
Entregáveis:
- [ ] App Store submission
- [ ] Play Store submission
- [ ] Landing page
- [ ] Analytics configurado
- [ ] Support system

Critério de Sucesso:
- Aprovado nas stores
- 100 downloads primeira semana
- 4+ estrelas rating
```

---

## ⚠️ RISCOS E CONTINGÊNCIAS

### Matriz de Riscos

```markdown
Alta Probabilidade + Alto Impacto (🔴 Crítico):
1. Custos de IA explodem com escala
   → Mitigação: Cache agressivo, rate limiting, tier de preços

2. IA não entende português coloquial
   → Mitigação: Fine-tuning, dataset brasileiro, feedback loop

Alta Probabilidade + Baixo Impacto (🟡 Médio):
3. Concorrente copia ideia rapidamente
   → Mitigação: Execução superior, brand building, first-mover

4. Apple/Google rejeitam o app
   → Mitigação: Compliance estrito, revisão prévia

Baixa Probabilidade + Alto Impacto (🟡 Médio):
5. Firebase tem outage prolongado
   → Mitigação: Modo offline robusto, backup provider

6. Dados nutricionais incorretos causam problema de saúde
   → Mitigação: Disclaimer, validação nutricionista, seguro

Baixa Probabilidade + Baixo Impacto (🟢 Baixo):
7. Framework Flutter tem breaking change
   → Mitigação: Versão lockada, testes extensivos

8. Designer sai do projeto
   → Mitigação: Design system documentado, Figma compartilhado
```

### Planos de Contingência

#### Contingência: API de IA muito cara
```yaml
Gatilho: Custo > R$0.50 por usuário/mês
Ações:
  1. Implementar cache mais agressivo (7 dias)
  2. Reduzir tokens no prompt (compactar)
  3. Migrar comandos simples para regex
  4. Implementar tier gratuito limitado
  5. Negociar enterprise deal com OpenAI
```

#### Contingência: Baixa retenção
```yaml
Gatilho: D7 retention < 20%
Ações:
  1. User interviews para entender churn
  2. Simplificar onboarding (< 1 minuto)
  3. Implementar gamification básica
  4. Notificações personalizadas
  5. Primeiro mês grátis
```

#### Contingência: Escala inesperada
```yaml
Gatilho: > 10.000 users em 1 semana
Ações:
  1. Ativar auto-scaling no Firebase
  2. Implementar queue para comandos
  3. CDN para assets estáticos
  4. Rate limiting por usuário
  5. Contratar SRE temporário
```

### Métricas de Alerta

```python
# Alertas Técnicos
if response_time > 3s:
    alert("Performance degradada")
    
if ai_success_rate < 75%:
    alert("IA com problemas")
    
if crash_rate > 1%:
    alert("Estabilidade comprometida")

# Alertas de Produto
if D1_retention < 60%:
    alert("Onboarding com problema")
    
if commands_per_day < 3:
    alert("Engajamento baixo")
    
if NPS < 6:
    alert("Satisfação crítica")
```

---

## 📊 APÊNDICES

### A. Estrutura de Custos Detalhada

```python
# Cálculo detalhado por usuário
def calculate_user_cost(commands_per_day=10):
    # GPT-4 Costs
    tokens_per_command = 500  # média
    gpt4_cost_per_token = 0.00003
    ai_cost = commands_per_day * tokens_per_command * gpt4_cost_per_token * 30
    
    # Firebase Costs
    firestore_reads = commands_per_day * 2 * 30  # 2 reads per command
    firestore_writes = commands_per_day * 30
    firestore_cost = (firestore_reads * 0.00003) + (firestore_writes * 0.00009)
    
    # Voice Costs
    voice_minutes = commands_per_day * 0.5 * 30  # 30 sec per command
    voice_cost = voice_minutes * 0.006
    
    total = ai_cost + firestore_cost + voice_cost
    return {
        'ai': ai_cost,
        'database': firestore_cost,
        'voice': voice_cost,
        'total': total,
        'total_brl': total * 5  # USD to BRL
    }
```

### B. Checklist de Pré-Lançamento

```markdown
## Technical Readiness
- [ ] Performance: Todas telas < 1s load time
- [ ] Stability: Crash rate < 0.5%
- [ ] Security: Penetration test passed
- [ ] Compliance: LGPD implementado
- [ ] Monitoring: Dashboards configurados
- [ ] Backup: Disaster recovery testado

## Product Readiness
- [ ] Onboarding: < 2 minutos
- [ ] Core Commands: 10/10 funcionando
- [ ] Edge Cases: Principais tratados
- [ ] Offline Mode: 24h de cache
- [ ] Help System: FAQ + chat support

## Business Readiness
- [ ] Pricing: Tiers definidos
- [ ] Terms: ToS e Privacy Policy
- [ ] Support: Email/chat configurado
- [ ] Analytics: Events tracking
- [ ] Marketing: Landing page live

## Store Readiness
- [ ] Screenshots: 5+ por plataforma
- [ ] Description: ASO otimizado
- [ ] Keywords: Pesquisados e aplicados
- [ ] Video: Demo 30 segundos
- [ ] Ratings: Sistema de feedback
```

### C. Ferramentas de Comando Rápido

```bash
# Development Shortcuts
alias nr="flutter run"
alias nb="flutter build apk --release"
alias nt="flutter test"
alias nf="flutter format ."
alias na="flutter analyze"
alias nc="flutter clean"

# Git Workflow
alias gs="git status"
alias gp="git pull origin develop"
alias gpu="git push origin"
alias gc="git commit -m"
alias gco="git checkout"

# Firebase Commands
alias fd="firebase deploy"
alias fl="firebase functions:log"
alias fe="firebase emulators:start"

# Quick Scripts
create_feature() {
    git checkout -b feature/$1
    mkdir lib/features/$1
    echo "Feature $1 created"
}

deploy_beta() {
    flutter build apk --release
    firebase appdistribution:distribute \
        --app YOUR_APP_ID \
        --groups beta-testers
}
```

---

## 📝 NOTAS FINAIS

Este documento deve ser tratado como **fonte única de verdade** para todas as decisões técnicas e estratégicas do projeto Assistente Nutria. Deve ser atualizado semanalmente com aprendizados e decisões tomadas.

### Princípios de Atualização
1. **Toda decisão técnica importante** deve ser documentada aqui
2. **Custos reais** devem substituir estimativas assim que disponíveis
3. **Métricas de sucesso** devem ser revisadas mensalmente
4. **Riscos novos** devem ser adicionados assim que identificados
5. **Ferramentas novas** devem ser justificadas antes da adoção

### Versionamento do Documento
```markdown
v1.0.0 - Agosto 2025 - Documento inicial
v1.1.0 - [Data] - [Mudanças principais]
v1.2.0 - [Data] - [Mudanças principais]
```

### Responsáveis
- **Product Owner:** [Nome] - Visão e estratégia
- **Tech Lead:** [Nome] - Arquitetura e tecnologia
- **Design Lead:** [Nome] - UX/UI decisions
- **Project Manager:** [Nome] - Roadmap e execução

### Links Importantes
- [Figma - Design System](https://figma.com/...)
- [GitHub - Repositório](https://github.com/...)
- [Firebase Console](https://console.firebase.google.com/...)
- [Linear - Board](https://linear.app/...)
- [Notion - Wiki](https://notion.so/...)

---

## 🔄 PROCESSO DE DESENVOLVIMENTO

### Workflow Gitflow Adaptado

```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "setup"
    
    branch feature/auth
    checkout feature/auth
    commit id: "auth-1"
    commit id: "auth-2"
    checkout develop
    merge feature/auth
    
    branch feature/ai-core
    checkout feature/ai-core
    commit id: "ai-1"
    commit id: "ai-2"
    checkout develop
    merge feature/ai-core
    
    branch release/v1.0
    checkout release/v1.0
    commit id: "fix-1"
    checkout main
    merge release/v1.0 tag: "v1.0.0"
    checkout develop
    merge release/v1.0
```

### Definição de Ready (DoR)

Uma tarefa só pode entrar em desenvolvimento quando:
- [ ] User story clara com critérios de aceite
- [ ] Design/mockup aprovado (se aplicável)
- [ ] Estimativa de esforço definida
- [ ] Dependências identificadas
- [ ] Dados de teste disponíveis

### Definição de Done (DoD)

Uma tarefa só está completa quando:
- [ ] Código implementado conforme requisitos
- [ ] Testes unitários escritos (coverage > 80%)
- [ ] Code review aprovado
- [ ] Documentação atualizada
- [ ] Sem bugs conhecidos
- [ ] Performance dentro dos limites
- [ ] Merge no develop sem conflitos

### Sprint Ceremonies

| Cerimônia | Frequência | Duração | Participantes | Output |
|-----------|------------|---------|---------------|--------|
| **Planning** | Quinzenal | 2h | Todo time | Sprint backlog |
| **Daily** | Diária | 15min | Dev team | Alinhamento |
| **Review** | Quinzenal | 1h | Time + stakeholders | Feedback |
| **Retro** | Quinzenal | 1h | Todo time | Melhorias |

---

## 🚀 GUIA DE LANÇAMENTO

### Fase 1: Soft Launch (Semana 1-2)

```yaml
Objetivo: Validar estabilidade com grupo controlado
Usuários: 50-100 beta testers
Regiões: São Paulo apenas
Features: Core completo
Monetização: 100% gratuito

Métricas de Sucesso:
- Crash rate < 1%
- 70% completam onboarding
- 40% retornam D1
- NPS > 7

Gate para próxima fase:
- Todos os critérios acima atingidos
- Feedback incorporado
- Bugs críticos resolvidos
```

### Fase 2: Regional Launch (Semana 3-4)

```yaml
Objetivo: Testar escala e engagement
Usuários: 500-1000
Regiões: SP, RJ, MG
Features: Core + notificações
Monetização: Freemium soft launch

Métricas de Sucesso:
- CAC < R$ 10
- LTV/CAC > 2
- D7 retention > 30%
- 5+ comandos/dia/usuário

Gate para próxima fase:
- Economia unitária positiva
- Infraestrutura estável
- Processo de suporte definido
```

### Fase 3: National Launch (Mês 2)

```yaml
Objetivo: Lançamento nacional completo
Usuários: 5000+
Regiões: Brasil todo
Features: Completo
Monetização: Freemium + Premium

Marketing:
- PR em veículos de saúde
- Influencers fitness
- Google Ads + Meta Ads
- ASO otimizado

Success Metrics:
- 10.000 downloads primeiro mês
- 20% conversão free->paid
- 4.5+ rating nas stores
- Break-even operacional
```

---

## 💡 INOVAÇÕES FUTURAS

### Roadmap Pós-MVP (2025-2026)

#### Q2 2025: Social & Gamification
```markdown
- [ ] Compartilhar progresso
- [ ] Desafios entre amigos
- [ ] Ranking semanal
- [ ] Badges e conquistas
- [ ] Streak system
```

#### Q3 2025: Integrações
```markdown
- [ ] Apple Health / Google Fit
- [ ] Smartwatches (Apple Watch, Galaxy)
- [ ] Apps de exercício (Strava, Nike)
- [ ] Delivery apps (iFood, Rappi)
- [ ] Nutricionistas marketplace
```

#### Q4 2025: IA Avançada
```markdown
- [ ] Foto do prato → análise automática
- [ ] Previsão de abandono
- [ ] Coaching personalizado
- [ ] Meal prep assistant
- [ ] Shopping list generator
```

#### 2026: Expansão Internacional
```markdown
- [ ] Versão em espanhol (LatAm)
- [ ] Versão em inglês (US/UK)
- [ ] Bases nutricionais locais
- [ ] Parcerias com health insurers
- [ ] B2B para empresas
```

### Features Experimentais

```python
# A/B Tests Planejados
experiments = {
    "onboarding_length": ["1min", "3min", "5min"],
    "ai_personality": ["formal", "casual", "amigável"],
    "pricing": ["R$9.90", "R$14.90", "R$19.90"],
    "free_commands": [10, 20, 50, "unlimited"],
    "gamification": ["none", "light", "heavy"],
    "voice_first": [True, False],
}
```

---

## 📈 MÉTRICAS E KPIs

### Dashboard de Métricas Core

```sql
-- Queries principais para monitoramento

-- Daily Active Users (DAU)
SELECT DATE(timestamp), COUNT(DISTINCT user_id)
FROM events
WHERE event_name = 'app_open'
GROUP BY DATE(timestamp);

-- Commands per User
SELECT 
    user_id,
    DATE(timestamp) as date,
    COUNT(*) as commands
FROM events
WHERE event_name = 'command_sent'
GROUP BY user_id, DATE(timestamp);

-- AI Success Rate
SELECT 
    DATE(timestamp),
    AVG(CASE WHEN success = true THEN 1 ELSE 0 END) * 100 as success_rate
FROM ai_responses
GROUP BY DATE(timestamp);

-- Retention Cohorts
WITH cohorts AS (
    SELECT 
        user_id,
        DATE(first_seen) as cohort_date
    FROM users
)
SELECT 
    cohort_date,
    days_since,
    retained_users / cohort_size * 100 as retention_rate
FROM retention_analysis;
```

### North Star Evolution

```python
# Como nossa North Star evolui com o produto
def calculate_north_star(stage):
    if stage == "MVP":
        # Foco: Validar produto-market fit
        return "Weekly Active Commands > 35/user"
    
    elif stage == "GROWTH":
        # Foco: Engagement sustentável
        return "D30 Retention > 40%"
    
    elif stage == "SCALE":
        # Foco: Monetização
        return "LTV/CAC > 3"
    
    elif stage == "MATURE":
        # Foco: Market share
        return "Market Penetration > 10%"
```

### Alertas Automatizados

```yaml
alerts:
  critical:
    - metric: crash_rate
      threshold: "> 2%"
      action: "Page on-call engineer"
    
    - metric: ai_response_time
      threshold: "> 5s"
      action: "Switch to fallback AI"
    
  warning:
    - metric: daily_commands
      threshold: "< 3 per user"
      action: "Send engagement push"
    
    - metric: d1_retention
      threshold: "< 50%"
      action: "Review onboarding flow"
    
  business:
    - metric: cac
      threshold: "> R$15"
      action: "Pause paid acquisition"
    
    - metric: monthly_churn
      threshold: "> 10%"
      action: "Launch retention campaign"
```

---

## 🏗️ INFRAESTRUTURA COMO CÓDIGO

### Firebase Configuration

```javascript
// firebase.json
{
  "firestore": {
    "rules": "firestore.rules",
    "indexes": "firestore.indexes.json"
  },
  "functions": {
    "source": "functions",
    "predeploy": [
      "npm --prefix \"$RESOURCE_DIR\" run lint",
      "npm --prefix \"$RESOURCE_DIR\" run build"
    ]
  },
  "hosting": {
    "public": "build/web",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

### Firestore Security Rules

```javascript
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Meals belong to users
    match /users/{userId}/meals/{mealId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Nutritional data is read-only
    match /foods/{foodId} {
      allow read: if request.auth != null;
      allow write: if false;
    }
    
    // AI logs for debugging (write-only for users)
    match /ai_logs/{logId} {
      allow write: if request.auth != null;
      allow read: if request.auth.token.admin == true;
    }
  }
}
```

### Cloud Functions

```typescript
// functions/src/index.ts
import * as functions from 'firebase-functions';
import { OpenAI } from 'openai';

export const processAICommand = functions.https.onCall(async (data, context) => {
  // Verificar autenticação
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated', 'User must be authenticated');
  }
  
  const { command, userContext } = data;
  
  try {
    // Rate limiting
    await checkRateLimit(context.auth.uid);
    
    // Processar com GPT-4
    const response = await processWithGPT4(command, userContext);
    
    // Cache response
    await cacheResponse(command, response);
    
    // Log para analytics
    await logCommand(context.auth.uid, command, response);
    
    return response;
  } catch (error) {
    // Fallback para Claude
    return await processWithClaude(command, userContext);
  }
});

export const generateMealPlan = functions.https.onCall(async (data, context) => {
  // Gerar plano alimentar personalizado
  const { profile, goals, restrictions } = data;
  
  const plan = await generatePlanWithAI(profile, goals, restrictions);
  
  // Salvar no Firestore
  await saveMealPlan(context.auth.uid, plan);
  
  return plan;
});

export const dailyNotification = functions.pubsub.schedule('every day 08:00').onRun(async () => {
  // Enviar notificações personalizadas
  const users = await getActiveUsers();
  
  for (const user of users) {
    const message = await generatePersonalizedMessage(user);
    await sendPushNotification(user.fcmToken, message);
  }
});
```

---

## 🎯 CONCLUSÃO E PRÓXIMOS PASSOS

### Ações Imediatas (Esta Semana)

1. **Segunda-feira**
   - [ ] Criar repositório GitHub
   - [ ] Setup projeto Flutter
   - [ ] Configurar Firebase project

2. **Terça-feira**
   - [ ] Implementar estrutura de pastas
   - [ ] Setup CI/CD básico
   - [ ] Configurar linters e formatters

3. **Quarta-feira**
   - [ ] Implementar autenticação
   - [ ] Criar design system base
   - [ ] Setup state management (BLoC)

4. **Quinta-feira**
   - [ ] Integração inicial com GPT-4
   - [ ] Primeiro comando funcionando
   - [ ] Setup de testes

5. **Sexta-feira**
   - [ ] Deploy inicial TestFlight/Play Console
   - [ ] Documentação inicial
   - [ ] Planning próxima sprint

### Critérios de Go/No-Go para Continuar

```python
def should_continue_project():
    technical_validation = {
        "ai_comprehension": "> 70%",  # IA entende comandos
        "response_time": "< 4s",       # Velocidade aceitável
        "development_pace": "on_track"  # Roadmap seguindo
    }
    
    market_validation = {
        "user_interviews": ">= 10",     # Feedback qualitativo
        "interest_score": ">= 7/10",    # Interesse validado
        "willingness_to_pay": "> 50%"   # Monetização viável
    }
    
    financial_validation = {
        "runway": ">= 6_months",        # Tempo suficiente
        "cost_per_user": "< R$2",       # Economia unitária
        "team_committed": True          # Time alinhado
    }
    
    return all([
        all(technical_validation.values()),
        all(market_validation.values()),
        all(financial_validation.values())
    ])
```

### Mensagem Final

> "O sucesso do Assistente Nutria não está em ter a tecnologia mais avançada, mas em resolver o problema real de forma tão simples que pareça mágica. Cada decisão deve passar pelo filtro: isso torna mais fácil para Marina registrar o que comeu?"

---

**Documento mantido por:** Time Nutria  
**Última revisão:** Agosto 2025  
**Próxima revisão:** Setembro 2025  
**Status:** 🟢 Ativo e em desenvolvimento