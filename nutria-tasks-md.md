# TASKS.md - Assistente Nutria 📋

> **Lista de Tarefas Completa Organizada por Milestones**  
> Versão 1.0.0 | Última atualização: Agosto 2025

## 📊 Resumo Executivo

- **Total de Tarefas:** 237
- **Duração Total:** 12 semanas
- **Milestones:** 6
- **Sprints:** 6 (2 semanas cada)

### Legenda de Prioridades
- 🔴 **P0** - Crítico (bloqueador)
- 🟡 **P1** - Alto (core feature)
- 🟢 **P2** - Médio (importante)
- 🔵 **P3** - Baixo (nice to have)

### Legenda de Estimativas
- **XS** - < 2 horas
- **S** - 2-4 horas
- **M** - 4-8 horas
- **L** - 1-2 dias
- **XL** - 3-5 dias

---

## 🎯 MILESTONE 1: FUNDAÇÃO
**Prazo:** Semanas 1-2 | **Status:** ⏳ Não Iniciado

### 📁 Setup do Projeto
- [ ] 🔴 **Criar repositório GitHub** [XS]
  - [ ] Adicionar .gitignore para Flutter
  - [ ] Configurar branch protection rules
  - [ ] Criar branches: main, develop
  - [ ] Adicionar README.md inicial

- [ ] 🔴 **Inicializar projeto Flutter** [S]
  - [ ] `flutter create nutria_app`
  - [ ] Configurar bundle ID: `com.nutria.app`
  - [ ] Atualizar nome do app em iOS/Android
  - [ ] Configurar ícones e splash screen

- [ ] 🔴 **Estruturar pastas Clean Architecture** [S]
  ```
  - [ ] Criar pasta lib/core/
  - [ ] Criar pasta lib/data/
  - [ ] Criar pasta lib/domain/
  - [ ] Criar pasta lib/presentation/
  ```

- [ ] 🟡 **Configurar análise de código** [XS]
  - [ ] Adicionar analysis_options.yaml
  - [ ] Configurar regras de linting
  - [ ] Setup pre-commit hooks
  - [ ] Configurar formato automático

### 🔥 Firebase Setup
- [ ] 🔴 **Criar projeto Firebase** [S]
  - [ ] Nome: nutria-prod
  - [ ] Ativar Google Analytics
  - [ ] Configurar região: southamerica-east1
  - [ ] Gerar google-services.json e GoogleService-Info.plist

- [ ] 🔴 **Configurar Firebase Auth** [M]
  - [ ] Ativar autenticação por email
  - [ ] Configurar Google Sign-In
  - [ ] Configurar Apple Sign-In
  - [ ] Adicionar domínios autorizados

- [ ] 🔴 **Setup Cloud Firestore** [S]
  - [ ] Criar banco de dados
  - [ ] Configurar regras básicas de segurança
  - [ ] Criar coleções iniciais (users, meals, foods)
  - [ ] Configurar índices básicos

- [ ] 🟡 **Configurar Firebase Analytics** [XS]
  - [ ] Adicionar dependências
  - [ ] Inicializar no app
  - [ ] Configurar eventos customizados
  - [ ] Testar envio de eventos

### 🎨 Design System
- [ ] 🔴 **Criar tema base** [M]
  - [ ] Definir paleta de cores
  - [ ] Configurar tipografia
  - [ ] Estabelecer espaçamentos
  - [ ] Criar ThemeData customizado

- [ ] 🟡 **Componentes base** [L]
  - [ ] CustomButton widget
  - [ ] CustomTextField widget
  - [ ] LoadingIndicator widget
  - [ ] ErrorMessage widget
  - [ ] SnackBar padronizado

- [ ] 🟢 **Assets e recursos** [S]
  - [ ] Adicionar logo em SVG
  - [ ] Importar Google Fonts
  - [ ] Criar animações Lottie base
  - [ ] Adicionar ícones customizados

### 🔐 Autenticação
- [ ] 🔴 **Implementar AuthRepository** [L]
  - [ ] Interface abstrata
  - [ ] Implementação Firebase
  - [ ] Métodos: signIn, signUp, signOut
  - [ ] Gerenciamento de sessão

- [ ] 🔴 **Criar AuthBloc** [M]
  - [ ] Estados: Initial, Loading, Authenticated, Error
  - [ ] Eventos: SignIn, SignUp, SignOut
  - [ ] Lógica de autenticação
  - [ ] Persistência de sessão

- [ ] 🔴 **Tela de Login** [L]
  - [ ] UI com email/senha
  - [ ] Botão Google Sign-In
  - [ ] Botão Apple Sign-In (iOS)
  - [ ] Link para cadastro
  - [ ] Validação de formulários

- [ ] 🟡 **Tela de Cadastro** [M]
  - [ ] Formulário de registro
  - [ ] Validação de senha forte
  - [ ] Termos de uso checkbox
  - [ ] Feedback de erros

### 🚀 CI/CD
- [ ] 🟡 **GitHub Actions para Flutter** [M]
  - [ ] Workflow para testes
  - [ ] Build automático Android
  - [ ] Build automático iOS
  - [ ] Deploy para Firebase App Distribution

- [ ] 🟢 **Configurar Fastlane** [L]
  - [ ] Setup para Android
  - [ ] Setup para iOS
  - [ ] Lanes para beta e produção
  - [ ] Screenshots automáticos

### ✅ Critérios de Conclusão M1
- [ ] App compila sem erros
- [ ] Login/logout funcionando
- [ ] Firebase conectado
- [ ] CI/CD rodando
- [ ] Estrutura de pastas organizada

---

## 🤖 MILESTONE 2: CORE DA IA
**Prazo:** Semanas 3-4 | **Status:** ⏳ Não Iniciado

### 🧠 Integração com LLM
- [ ] 🔴 **Setup OpenAI API** [M]
  - [ ] Criar conta e gerar API key
  - [ ] Implementar cliente HTTP
  - [ ] Configurar rate limiting
  - [ ] Sistema de retry com backoff

- [ ] 🔴 **Implementar AIRepository** [L]
  - [ ] Interface abstrata
  - [ ] Implementação OpenAI
  - [ ] Método processCommand()
  - [enom="parser">Parser de resposta JSON</code>

- [ ] 🔴 **Sistema de prompts** [L]
  - [ ] Prompt base para comandos
  - [ ] Contexto do usuário
  - [ ] Instruções de formato JSON
  - [ ] Exemplos few-shot

- [ ] 🟡 **Fallback para Claude** [M]
  - [ ] Setup Anthropic API
  - [ ] Implementação alternativa
  - [ ] Lógica de switch automático
  - [ ] Monitoramento de falhas

### 🎤 Voice Input
- [ ] 🔴 **Implementar Speech-to-Text** [L]
  - [ ] Configurar speech_to_text package
  - [ ] Permissões de microfone
  - [ ] UI de gravação
  - [ ] Feedback visual (ondas sonoras)

- [ ] 🟡 **Text-to-Speech feedback** [M]
  - [ ] Configurar flutter_tts
  - [ ] Vozes em português
  - [ ] Controle de velocidade
  - [ ] Toggle on/off

### 📝 Comandos Essenciais
- [ ] 🔴 **Comando: Adicionar refeição** [XL]
  - [ ] Use case: ProcessAddMealCommand
  - [ ] Parser de alimentos
  - [ ] Cálculo de calorias
  - [ ] Salvamento no Firestore
  - [ ] Atualização do dashboard

- [ ] 🔴 **Comando: Remover refeição** [L]
  - [ ] Use case: ProcessRemoveMealCommand
  - [ ] Identificação da refeição
  - [ ] Confirmação antes de deletar
  - [ ] Recálculo de totais

- [ ] 🔴 **Comando: Atualizar quantidade** [L]
  - [ ] Use case: ProcessUpdateMealCommand
  - [ ] Parser de modificações
  - [ ] Recálculo nutricional
  - [ ] Feedback de sucesso

- [ ] 🔴 **Comando: Ver estatísticas** [M]
  - [ ] Use case: ProcessStatsCommand
  - [ ] Agregação de dados do dia
  - [ ] Formatação da resposta
  - [ ] Exibição no chat

### 💬 Interface de Chat
- [ ] 🔴 **Chat UI base** [L]
  - [ ] Lista de mensagens
  - [ ] Bubbles de chat (user/AI)
  - [ ] Input de texto
  - [ ] Botão de voz

- [ ] 🟡 **Sistema de mensagens** [M]
  - [ ] Modelo Message
  - [ ] ChatBloc
  - [ ] Persistência local
  - [ ] Scroll automático

- [ ] 🟢 **Respostas rápidas** [S]
  - [ ] Chips de sugestões
  - [ ] Comandos frequentes
  - [ ] Ações contextuais
  - [ ] Histórico de comandos

### 🗄️ Cache e Persistência
- [ ] 🟡 **Cache de respostas AI** [M]
  - [ ] Implementar com SharedPreferences
  - [ ] TTL de 24 horas
  - [ ] Limpeza automática
  - [ ] Compressão de dados

- [ ] 🟢 **Offline mode básico** [L]
  - [ ] Queue de comandos offline
  - [ ] Sincronização ao reconectar
  - [ ] Feedback visual de status
  - [ ] Dados locais prioritários

### ✅ Critérios de Conclusão M2
- [ ] 4 comandos P0 funcionando
- [ ] IA respondendo < 3 segundos
- [ ] Voice input operacional
- [ ] Chat interface completa
- [ ] 80% de compreensão

---

## 📊 MILESTONE 3: DASHBOARD VISUAL
**Prazo:** Semanas 5-6 | **Status:** ⏳ Não Iniciado

### 🎯 Círculo de Calorias
- [ ] 🔴 **Widget CircularProgress customizado** [L]
  - [ ] CustomPainter para círculo
  - [ ] Gradiente animado
  - [ ] Contador numérico
  - [ ] Animação de preenchimento

- [ ] 🟡 **Lógica de cálculo** [M]
  - [ ] Total consumido
  - [ ] Meta diária
  - [ ] Porcentagem
  - [ ] Calorias restantes

- [ ] 🟢 **Animações e transições** [M]
  - [ ] Animação ao adicionar
  - [ ] Transição suave
  - [ ] Efeitos de partículas
  - [ ] Haptic feedback

### 📱 Dashboard Principal
- [ ] 🔴 **Layout responsivo** [L]
  - [ ] Header com saudação
  - [ ] Data atual
  - [ ] ScrollView principal
  - [ ] Bottom navigation

- [ ] 🔴 **Cards de refeições** [L]
  - [ ] Design do card
  - [ ] Ícones por tipo
  - [ ] Status (completo/pendente)
  - [ ] Swipe actions

- [ ] 🔴 **Barras de macronutrientes** [M]
  - [ ] Proteína, carboidrato, gordura
  - [ ] Barras animadas
  - [ ] Cores e gradientes
  - [ ] Valores e metas

- [ ] 🟡 **Quick stats cards** [M]
  - [ ] Água consumida
  - [ ] Passos (futuro)
  - [ ] Streak de dias
  - [ ] Meta semanal

### 🎨 Componentes Visuais
- [ ] 🟡 **MealCard widget** [M]
  - [ ] Layout do card
  - [ ] Informações nutricionais
  - [ ] Horário da refeição
  - [ ] Ações (editar/deletar)

- [ ] 🟡 **MacroBar widget** [S]
  - [ ] Barra de progresso
  - [ ] Label e valores
  - [ ] Animação de fill
  - [ ] Tooltip com detalhes

- [ ] 🟢 **FloatingActionButton customizado** [S]
  - [ ] Ícone de microfone
  - [ ] Animação de pulse
  - [ ] Estado listening
  - [ ] Transformação em X

### 📊 Gráficos e Visualizações
- [ ] 🟢 **Gráfico semanal** [L]
  - [ ] Line chart de calorias
  - [ ] Média móvel
  - [ ] Destacar hoje
  - [ ] Interatividade touch

- [ ] 🟢 **Distribuição de macros** [M]
  - [ ] Pie chart animado
  - [ ] Legenda interativa
  - [ ] Porcentagens
  - [ ] Comparação com ideal

### 🔄 Estado e Sincronização
- [ ] 🔴 **DashboardBloc** [L]
  - [ ] Estados do dashboard
  - [ ] Eventos de atualização
  - [ ] Sincronização com Firestore
  - [ ] Real-time updates

- [ ] 🟡 **StreamBuilders para real-time** [M]
  - [ ] Stream de refeições
  - [ ] Stream de estatísticas
  - [ ] Atualização automática
  - [ ] Tratamento de erros

### ✅ Critérios de Conclusão M3
- [ ] Dashboard visualmente completo
- [ ] Animações suaves (60 FPS)
- [ ] Cards interativos
- [ ] Sincronização real-time
- [ ] Responsivo em todos tamanhos

---

## 🥗 MILESTONE 4: INTELIGÊNCIA NUTRICIONAL
**Prazo:** Semanas 7-8 | **Status:** ⏳ Não Iniciado

### 📚 Base de Dados Nutricional
- [ ] 🔴 **Popular tabela TACO** [XL]
  - [ ] Script de importação
  - [ ] 100 alimentos prioritários
  - [ ] Valores nutricionais completos
  - [ ] Sinônimos e variações

- [ ] 🔴 **Integração FatSecret API** [L]
  - [ ] Setup da API
  - [ ] Cliente HTTP
  - [ ] Parser de respostas
  - [ ] Cache de consultas

- [ ] 🟡 **Sistema de porções** [L]
  - [ ] Unidades brasileiras
  - [ ] Conversões automáticas
  - [ ] Porções padrão
  - [ ] Estimativas inteligentes

- [ ] 🟡 **Fuzzy matching** [M]
  - [ ] Algoritmo de similaridade
  - [ ] Threshold configurável
  - [ ] Sugestões de correção
  - [ ] Aprendizado de erros

### 🧮 Cálculos Nutricionais
- [ ] 🔴 **Calculadora TMB/TDEE** [M]
  - [ ] Fórmula Harris-Benedict
  - [ ] Fatores de atividade
  - [ ] Ajuste por objetivo
  - [ ] Personalização por idade/sexo

- [ ] 🟡 **Distribuição de macros** [M]
  - [ ] Cálculo por objetivo
  - [ ] Proteína por kg peso
  - [ ] Carboidratos e gorduras
  - [ ] Recomendações flexíveis

- [ ] 🟢 **Micronutrientes** [S]
  - [ ] Vitaminas principais
  - [ ] Minerais essenciais
  - [ ] Alertas de deficiência
  - [ ] Recomendações diárias

### 🤖 Geração de Plano Alimentar
- [ ] 🔴 **Onboarding inteligente** [XL]
  - [ ] Fluxo conversacional
  - [ ] Coleta de dados pessoais
  - [ ] Preferências alimentares
  - [ ] Restrições e alergias
  - [ ] Objetivo e prazo

- [ ] 🔴 **Algoritmo de geração** [XL]
  - [ ] IA gera plano semanal
  - [ ] Distribuição de refeições
  - [ ] Variedade garantida
  - [ ] Ajuste ao orçamento

- [ ] 🟡 **Personalização do plano** [L]
  - [ ] Substituições inteligentes
  - [ ] Adaptação a rotina
  - [ ] Flexibilidade fins de semana
  - [ ] Ajustes progressivos

### 📈 Sistema de Sugestões
- [ ] 🟡 **Sugestões contextuais** [L]
  - [ ] Baseadas no horário
  - [ ] Histórico do usuário
  - [ ] Metas não atingidas
  - [ ] Eventos especiais

- [ ] 🟢 **Recomendações proativas** [M]
  - [ ] "Tal vez um lanche?"
  - [ ] "Hidrate-se!"
  - [ ] "Meta quase lá!"
  - [ ] "Que tal variar?"

- [ ] 🟢 **Alertas inteligentes** [M]
  - [ ] Excesso de calorias
  - [ ] Déficit proteico
  - [ ] Muitos processados
  - [ ] Pular refeições

### 🔍 Busca e Descoberta
- [ ] 🟢 **Busca de alimentos** [M]
  - [ ] Search bar
  - [ ] Filtros (categoria, calorias)
  - [ ] Histórico de buscas
  - [ ] Favoritos

- [ ] 🟢 **Catálogo de receitas** [L]
  - [ ] Receitas saudáveis
  - [ ] Filtro por tempo
  - [ ] Ingredientes disponíveis
  - [ ] Modo de preparo

### ✅ Critérios de Conclusão M4
- [ ] 100 alimentos cadastrados
- [ ] Plano gerado < 30 segundos
- [ ] 95% precisão nutricional
- [ ] Sugestões relevantes
- [ ] Busca funcionando

---

## 🎯 MILESTONE 5: APRENDIZADO E ADAPTAÇÃO
**Prazo:** Semanas 9-10 | **Status:** ⏳ Não Iniciado

### 🧠 Machine Learning Local
- [ ] 🟡 **Análise de padrões** [XL]
  - [ ] Identificar horários frequentes
  - [ ] Alimentos mais consumidos
  - [ ] Combinações comuns
  - [ ] Dias de exceção

- [ ] 🟡 **Predições básicas** [L]
  - [ ] Próxima refeição provável
  - [ ] Quantidade esperada
  - [ ] Risco de abandono
  - [ ] Meta atingível

- [ ] 🟢 **Personalização progressiva** [L]
  - [ ] Ajuste de porções
  - [ ] Refinamento de sugestões
  - [ ] Adaptação de metas
  - [ ] Evolução do plano

### 🔔 Notificações Inteligentes
- [ ] 🟡 **Sistema de notificações** [L]
  - [ ] Push notifications setup
  - [ ] Agendamento local
  - [ ] Personalização de horários
  - [ ] Frequência adaptativa

- [ ] 🟡 **Conteúdo contextual** [M]
  - [ ] Lembretes de refeição
  - [ ] Motivação personalizada
  - [ ] Dicas nutricionais
  - [ ] Alertas de hidratação

- [ ] 🟢 **A/B testing** [M]
  - [ ] Diferentes mensagens
  - [ ] Horários variados
  - [ ] Frequências testadas
  - [ ] Análise de engagement

### 📊 Insights e Relatórios
- [ ] 🟡 **Dashboard de insights** [L]
  - [ ] Resumo semanal
  - [ ] Tendências mensais
  - [ ] Conquistas desbloqueadas
  - [ ] Áreas de melhoria

- [ ] 🟢 **Relatório PDF** [M]
  - [ ] Geração de PDF
  - [ ] Gráficos e tabelas
  - [ ] Compartilhamento
  - [ ] Envio por email

- [ ] 🟢 **Modo comparação** [S]
  - [ ] Semana vs semana
  - [ ] Evolução mensal
  - [ ] Benchmarks saudáveis
  - [ ] Ranking pessoal

### 🏆 Gamificação
- [ ] 🟢 **Sistema de streaks** [M]
  - [ ] Contador de dias
  - [ ] Animação de streak
  - [ ] Recuperação de streak
  - [ ] Compartilhamento

- [ ] 🟢 **Badges e conquistas** [L]
  - [ ] 20 badges iniciais
  - [ ] Sistema de XP
  - [ ] Níveis de usuário
  - [ ] Showcase de conquistas

- [ ] 🔵 **Desafios semanais** [M]
  - [ ] Meta de água
  - [ ] Redução de açúcar
  - [ ] Aumentar proteína
  - [ ] Recompensas virtuais

### 🔐 Privacidade e Backup
- [ ] 🟡 **Export de dados** [M]
  - [ ] JSON export
  - [ ] CSV de refeições
  - [ ] Backup automático
  - [ ] Restauração

- [ ] 🟢 **Configurações de privacidade** [S]
  - [ ] Toggle analytics
  - [ ] Dados anônimos
  - [ ] Deletar conta
  - [ ] Download LGPD

### ✅ Critérios de Conclusão M5
- [ ] Notificações personalizadas funcionando
- [ ] Insights semanais gerando
- [ ] 3+ padrões detectados por usuário
- [ ] Gamificação básica ativa
- [ ] Export de dados operacional

---

## 🚀 MILESTONE 6: POLISH & LANÇAMENTO
**Prazo:** Semanas 11-12 | **Status:** ⏳ Não Iniciado

### 🎨 Polish Visual
- [ ] 🔴 **Animações finais** [L]
  - [ ] Micro-interações
  - [ ] Transições de tela
  - [ ] Loading states
  - [ ] Success animations

- [ ] 🟡 **Dark mode** [M]
  - [ ] Tema escuro completo
  - [ ] Toggle automático
  - [ ] Persistência da escolha
  - [ ] Ajuste de contraste

- [ ] 🟡 **Acessibilidade** [M]
  - [ ] Labels para screen readers
  - [ ] Contraste WCAG AA
  - [ ] Fontes escaláveis
  - [ ] Navegação por teclado

- [ ] 🟢 **Onboarding tutorial** [L]
  - [ ] 3-5 telas explicativas
  - [ ] Animações Lottie
  - [ ] Skip option
  - [ ] Destacar features

### 🐛 Qualidade e Testes
- [ ] 🔴 **Bug fixing sprint** [XL]
  - [ ] Resolver todos P0
  - [ ] Resolver 80% P1
  - [ ] Crash-free rate > 99%
  - [ ] Memory leaks

- [ ] 🔴 **Testes end-to-end** [XL]
  - [ ] Fluxo completo onboarding
  - [ ] Todos comandos core
  - [ ] Offline/online switch
  - [ ] Diferentes devices

- [ ] 🟡 **Performance optimization** [L]
  - [ ] Lazy loading
  - [ ] Image optimization
  - [ ] Cache strategy
  - [ ] Bundle size < 50MB

- [ ] 🟡 **Testes com usuários** [L]
  - [ ] 10 beta testers
  - [ ] Feedback forms
  - [ ] Session recordings
  - [ ] Iteração rápida

### 📱 Preparação para Stores
- [ ] 🔴 **App Store (iOS)** [L]
  - [ ] Screenshots (6.5" e 5.5")
  - [ ] App preview video
  - [ ] Descrição ASO otimizada
  - [ ] Keywords research
  - [ ] Categorias selecionadas

- [ ] 🔴 **Google Play** [L]
  - [ ] Screenshots (todos tamanhos)
  - [ ] Feature graphic
  - [ ] Descrição em português
  - [ ] Short description
  - [ ] Categorização

- [ ] 🟡 **Materiais de marketing** [M]
  - [ ] Landing page
  - [ ] Press kit
  - [ ] Social media assets
  - [ ] Email templates

### 🚀 Infraestrutura de Produção
- [ ] 🔴 **Configurações de produção** [M]
  - [ ] API keys production
  - [ ] Firebase prod project
  - [ ] Analytics events
  - [ ] Crash reporting

- [ ] 🟡 **Monitoramento** [M]
  - [ ] Dashboards configurados
  - [ ] Alertas automáticos
  - [ ] Logs centralizados
  - [ ] Uptime monitoring

- [ ] 🟡 **Suporte ao usuário** [M]
  - [ ] FAQ implementado
  - [ ] Chat support (Intercom?)
  - [ ] Email templates
  - [ ] Feedback system

### 📈 Lançamento
- [ ] 🔴 **Soft launch** [L]
  - [ ] 50 usuários beta
  - [ ] Coleta de feedback
  - [ ] Métricas iniciais
  - [ ] Ajustes finais

- [ ] 🔴 **Launch oficial** [XL]
  - [ ] Submissão às stores
  - [ ] Aprovação Apple (1-7 dias)
  - [ ] Aprovação Google (2-4 horas)
  - [ ] Comunicação launch

- [ ] 🟡 **Marketing inicial** [L]
  - [ ] Product Hunt
  - [ ] Redes sociais
  - [ ] Press release
  - [ ] Influencers contato

### ✅ Critérios de Conclusão M6
- [ ] Apps aprovados nas stores
- [ ] 100 downloads primeira semana
- [ ] Rating > 4.0
- [ ] Crash rate < 0.5%
- [ ] CAC < R$10

---

## 📋 TAREFAS CONTÍNUAS
**Durante todo o projeto**

### 🔄 Tarefas Semanais
- [ ] **Code review** de todos PRs
- [ ] **Sprint planning** (2ª feira)
- [ ] **Daily standup** (15 min)
- [ ] **Deploy** para beta testers
- [ ] **Análise de métricas**
- [ ] **Atualização de documentação**
- [ ] **Backup** do projeto

### 📊 Tarefas Mensais
- [ ] **Análise de custos** (Firebase, APIs)
- [ ] **User interviews** (5 mínimo)
- [ ] **Competitive analysis**
- [ ] **Revisão de roadmap**
- [ ] **Team retrospective**
- [ ] **Security audit**

### 🎯 Tarefas por Sprint
- [ ] **Definition of Done** checklist
- [ ] **Sprint goals** definidos
- [ ] **Velocity** tracking
- [ ] **Burndown chart**
- [ ] **Risk assessment**
- [ ] **Stakeholder update**

---

## 📈 MÉTRICAS DE PROGRESSO

### Dashboard de Acompanhamento
```markdown
## Sprint Atual: 1/6
- Tarefas Concluídas: 0/237 (0%)
- Story Points Entregues: 0/380
- Velocity Média: N/A
- Bugs Abertos: 0
- Tech Debt: 0 horas

## Milestones Status
- [ ] M1: Fundação (0/35 tasks)
- [ ] M2: Core IA (0/28 tasks)
- [ ] M3: Dashboard (0/31 tasks)
- [ ] M4: Inteligência (0/38 tasks)
- [ ] M5: Aprendizado (0/33 tasks)
- [ ] M6: Lançamento (0/42 tasks)

## Riscos Ativos
1. ⚠️ Custo de IA pode escalar
2. ⚠️ Prazo apertado para M2
3. ✅ Time completo alocado

## Próximas Ações Críticas
1. Setup Firebase (hoje)
2. Contratar designer (esta semana)
3. Definir beta testers (próxima semana)
```

---

## 🎯 CRITÉRIOS DE SUCESSO

### Por Milestone
| Milestone | Critério Principal | Métrica |
|-----------|-------------------|---------|
| **M1** | App base funcionando | Login works |
| **M2** | IA respondendo | 80% accuracy |
| **M3** | Dashboard completo | 60 FPS |
| **M4** | Nutrição precisa | 95% correct |
| **M5** | Aprendendo padrões | 3+ patterns |
| **M6** | Pronto para usuários | 4+ stars |

### Global do Projeto
- ✅ **Técnico:** App estável, rápido e preciso
- ✅ **Produto:** Usuários amam e usam diariamente
- ✅ **Negócio:** CAC < LTV, crescimento sustentável

---

## 📝 NOTAS E OBSERVAÇÕES

### Dependências Críticas
```mermaid
graph LR
    A[M1: Auth] --> B[M2: IA Core]
    B --> C[M3: Dashboard]
    B --> D[M4: Nutrição]
    C --> E[M5: ML]
    D --> E
    E --> F[M6: Launch]
    
    style A fill:#4caf50
    style B fill:#ff9800
    style C fill:#2196f3
    style D fill:#9c27b0
    style E fill:#ff5722
    style F fill:#795548
```

### Bloqueadores Conhecidos
1. **Apple Developer Account** - Necessário antes de M6
2. **API Keys de Produção** - Solicitar com antecedência
3. **Dados Nutricionais** - Validar com nutricionista
4. **Beta Testers** - Recrutar desde M1
5. **Certificados iOS** - Configurar antes de builds

### Riscos por Milestone
| Milestone | Risco Principal | Mitigação |
|-----------|----------------|-----------|
| **M1** | Firebase mal configurado | Double-check security rules |
| **M2** | IA não entende português | Dataset brasileiro para fine-tuning |
| **M3** | Performance ruim | Profiling desde início |
| **M4** | Dados incorretos | Validação com profissional |
| **M5** | Privacidade | LGPD compliance checklist |
| **M6** | Rejeição nas stores | Pre-review com Apple |

---

## 🚦 QUICK START GUIDE

### Para Começar Hoje (Dia 1)
```bash
# 1. Setup inicial
git clone https://github.com/seu-usuario/nutria_app.git
cd nutria_app
flutter create .

# 2. Adicionar dependências básicas
flutter pub add firebase_core firebase_auth cloud_firestore
flutter pub add flutter_bloc equatable
flutter pub add google_fonts flutter_animate

# 3. Configurar Firebase
flutterfire configure

# 4. Criar estrutura
mkdir -p lib/{core,data,domain,presentation}
mkdir -p lib/core/{config,constants,theme,utils}
mkdir -p lib/presentation/{screens,widgets,bloc}

# 5. Rodar primeira vez
flutter run
```

### Primeiro Sprint (Semana 1)
#### Segunda-feira
- [ ] Manhã: Setup projeto e Git
- [ ] Tarde: Firebase configuration

#### Terça-feira
- [ ] Manhã: Estrutura de pastas
- [ ] Tarde: Design system base

#### Quarta-feira
- [ ] Manhã: AuthRepository
- [ ] Tarde: AuthBloc

#### Quinta-feira
- [ ] Manhã: Tela de Login UI
- [ ] Tarde: Integração com Firebase Auth

#### Sexta-feira
- [ ] Manhã: Testes e bug fixes
- [ ] Tarde: CI/CD setup

---

## 📊 TEMPLATES DE ACOMPANHAMENTO

### Daily Standup Template
```markdown
## Daily Standup - [DATA]

### João (Dev)
**Ontem:** Implementei AuthRepository
**Hoje:** Vou criar a tela de login
**Bloqueios:** Nenhum

### Maria (Dev)
**Ontem:** Setup do Firebase
**Hoje:** Design system components
**Bloqueios:** Preciso das cores finais

### Carlos (Designer)
**Ontem:** Wireframes do onboarding
**Hoje:** Design do dashboard
**Bloqueios:** Nenhum
```

### Sprint Review Template
```markdown
## Sprint Review - Sprint [N]

### Concluído ✅
- [ ] Feature A - 8 pontos
- [ ] Feature B - 5 pontos
- [ ] Bug fix C - 2 pontos
Total: 15 pontos

### Não Concluído ❌
- [ ] Feature D - 8 pontos (70% done)
Motivo: Complexidade subestimada

### Demonstração
- Login funcionando
- Dashboard base
- 3 comandos implementados

### Feedback dos Stakeholders
- "Adorei a fluidez"
- "Fonte poderia ser maior"
- "Adicionar haptic feedback"

### Métricas
- Velocity: 15 pontos
- Bugs encontrados: 3
- Bugs resolvidos: 3
- Coverage: 72%
```

### Definition of Done Checklist
```markdown
## DoD Checklist - [FEATURE]

### Código
- [ ] Funcionalidade implementada conforme specs
- [ ] Código revisado por pelo menos 1 dev
- [ ] Sem warnings do analyzer
- [ ] Segue padrões do projeto

### Testes
- [ ] Testes unitários escritos
- [ ] Testes de widget (se UI)
- [ ] Testes de integração (se crítico)
- [ ] Coverage > 80%

### Documentação
- [ ] Comentários em código complexo
- [ ] README atualizado (se necessário)
- [ ] Changelog atualizado

### Qualidade
- [ ] Performance validada (60 FPS)
- [ ] Funciona offline (se aplicável)
- [ ] Acessível (labels, contraste)
- [ ] Responsive (múltiplos tamanhos)

### Deploy
- [ ] Merge no develop sem conflitos
- [ ] CI/CD passou
- [ ] Testado em iOS e Android
- [ ] Beta testers notificados
```

---

## 🎮 COMANDOS ÚTEIS

### Flutter Commands
```bash
# Desenvolvimento
flutter run --debug
flutter run --release
flutter run -d chrome  # Web

# Build
flutter build apk --split-per-abi
flutter build appbundle
flutter build ios --release

# Testes
flutter test
flutter test --coverage
flutter test integration_test

# Análise
flutter analyze
flutter doctor -v
flutter pub outdated

# Clean
flutter clean
flutter pub cache repair
```

### Git Workflow
```bash
# Nova feature
git checkout develop
git pull origin develop
git checkout -b feature/M1-auth
# ... trabalhar ...
git add .
git commit -m "feat(auth): implement Google sign-in"
git push origin feature/M1-auth
# Criar PR no GitHub

# Hotfix
git checkout main
git checkout -b hotfix/critical-bug
# ... fix ...
git commit -m "fix: resolve crash on login"
git push origin hotfix/critical-bug
```

### Firebase Commands
```bash
# Deploy
firebase deploy --only firestore:rules
firebase deploy --only functions
firebase deploy --only hosting

# Emulators
firebase emulators:start
firebase emulators:start --only auth,firestore

# Functions logs
firebase functions:log
firebase functions:log --only processCommand
```

---

## 📅 CALENDÁRIO DE RELEASES

### Beta Releases (Sextas-feiras)
| Semana | Data | Versão | Features |
|--------|------|---------|----------|
| 2 | Sex, Sem 2 | 0.1.0 | Login, Setup |
| 4 | Sex, Sem 4 | 0.2.0 | IA Core, Chat |
| 6 | Sex, Sem 6 | 0.3.0 | Dashboard completo |
| 8 | Sex, Sem 8 | 0.4.0 | Nutrição inteligente |
| 10 | Sex, Sem 10 | 0.5.0 | ML e notificações |
| 12 | Sex, Sem 12 | 1.0.0 | 🎉 Release oficial |

### Marcos de Celebração 🎉
- **50 tarefas concluídas:** Pizza Friday
- **M1 completo:** Happy hour
- **Primeiro comando IA funcionando:** Bolo
- **100 beta users:** Churrasco
- **Launch nas stores:** Festa de lançamento

---

## 💡 DICAS DE PRODUTIVIDADE

### Ordem Recomendada de Implementação
1. **Sempre comece pelo mais crítico** (P0)
2. **Backend antes de frontend** quando possível
3. **Testes junto com código**, não depois
4. **UI básica primeiro**, polish depois
5. **Features completas**, não parciais

### Como Estimar Tarefas
```
XS (< 2h): Configs, ajustes pequenos
S (2-4h): Componentes simples, bugfixes
M (4-8h): Features pequenas, integrações
L (1-2d): Features médias, telas completas
XL (3-5d): Features complexas, sistemas
```

### Quando Pedir Ajuda
- Travado há mais de 2 horas
- Decisão de arquitetura
- Dúvida sobre requisito
- Bug em produção
- Estimativa parece errada

### Red Flags 🚩
- "Funciona na minha máquina"
- "Só falta um detalhe"
- "Vou refatorar tudo"
- "Não precisa de teste"
- "É só copiar e colar"

---

## 📈 TRACKING DE VELOCITY

### Velocity por Sprint
```markdown
Sprint 1: __ pontos (meta: 40)
Sprint 2: __ pontos (meta: 45)
Sprint 3: __ pontos (meta: 50)
Sprint 4: __ pontos (meta: 50)
Sprint 5: __ pontos (meta: 45)
Sprint 6: __ pontos (meta: 40)
```

### Burndown Ideal
```
Dia 1:  ████████████████████ 100%
Dia 2:  ██████████████████░░ 90%
Dia 3:  ████████████████░░░░ 80%
Dia 4:  ██████████████░░░░░░ 70%
Dia 5:  ████████████░░░░░░░░ 60%
Dia 6:  ██████████░░░░░░░░░░ 50%
Dia 7:  ████████░░░░░░░░░░░░ 40%
Dia 8:  ██████░░░░░░░░░░░░░░ 30%
Dia 9:  ████░░░░░░░░░░░░░░░░ 20%
Dia 10: ██░░░░░░░░░░░░░░░░░░ 10%
```

---

## ✅ CHECKLIST FINAL PRÉ-LAUNCH

### 1 Semana Antes
- [ ] Todos os bugs P0 resolvidos
- [ ] Store listings completos
- [ ] Landing page no ar
- [ ] Support email configurado
- [ ] Beta testers avisados

### 3 Dias Antes
- [ ] Build final testado
- [ ] Screenshots atualizados
- [ ] Press release pronto
- [ ] Social media agendado
- [ ] Team briefing

### Dia do Launch
- [ ] Submit às 9h (horário das stores)
- [ ] Monitorar aprovação
- [ ] Post nas redes sociais
- [ ] Email para lista de espera
- [ ] Monitorar crashes/feedback

### Pós-Launch (Dia 1)
- [ ] Responder reviews
- [ ] Analisar métricas
- [ ] Hotfix se necessário
- [ ] Agradecer beta testers
- [ ] Planejar v1.1

---

## 🏆 DEFINIÇÃO DE SUCESSO

### MVP Bem-Sucedido =
✅ **100+ usuários ativos** na primeira semana  
✅ **4+ estrelas** nas stores  
✅ **D7 retention > 40%**  
✅ **Menos de 1% crash rate**  
✅ **NPS > 50**  
✅ **Custo por usuário < R$2**  
✅ **3+ comandos por dia por usuário**  
✅ **Time feliz e orgulhoso** 🎉

---

**📌 LEMBRETE FINAL:**
> "Feito é melhor que perfeito. Lance o MVP, aprenda com usuários reais, e melhore iterativamente. O app perfeito não existe, mas o app que resolve o problema do usuário sim."

---

**Documento atualizado:** Agosto 2025  
**Total de tarefas:** 237  
**Estimativa total:** 480 horas  
**Time necessário:** 2-3 desenvolvedores  
**Prazo:** 12 semanas

**Boa sorte! 🚀**