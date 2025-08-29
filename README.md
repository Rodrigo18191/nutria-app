# 🥗 Assistente Nutria

> **IA que torna o controle nutricional tão simples quanto mandar um áudio no WhatsApp**

## 🎯 Visão Geral

O Assistente Nutria é um aplicativo móvel revolucionário onde uma IA controla 100% da interface através de comandos naturais de voz/texto. Basta falar "comi um hambúrguer" e a IA faz todo o trabalho de registro, cálculo e atualização visual.

### Problema que Resolve
- Apps de nutrição atuais têm **87% de taxa de abandono** em 7 dias
- **Causa:** Fricção excessiva (2+ minutos para registrar uma refeição)
- **Solução:** Reduzir para **10 segundos** via comandos naturais

## 🚀 Stack Tecnológico

- **Mobile:** Flutter (Dart) - Cross-platform iOS/Android
- **Backend:** Firebase (Auth, Firestore, Functions, Analytics)
- **IA:** GPT-4 + Claude 3 (fallback)
- **Dados:** Tabela TACO + FatSecret API
- **Arquitetura:** Clean Architecture + BLoC pattern

## 📱 Features Core

### Comandos Essenciais (MVP)
1. **Adicionar refeição:** "Comi arroz e feijão" → Registra automaticamente
2. **Remover refeição:** "Cancelar o lanche" → Remove da lista
3. **Modificar quantidade:** "Na verdade foram 2 pratos" → Atualiza valores
4. **Ver progresso:** "Como estou hoje?" → Mostra estatísticas

### Interface Principal
- **Dashboard visual:** Círculo animado de calorias + cards de refeições
- **Chat IA:** Interface conversacional intuitiva
- **Voice input:** Comandos por voz em português brasileiro
- **Real-time sync:** Atualizações instantâneas

## 🏗️ Estrutura do Projeto

```
nutria_app/
├── lib/
│   ├── core/          # Configurações, constantes, utils
│   ├── data/          # Models, datasources, repositories
│   ├── domain/        # Entities, use cases, interfaces
│   └── presentation/  # UI, widgets, BLoC
├── assets/           # Imagens, animações, fontes
├── test/            # Testes unitários, widget, integração
└── docs/            # Documentação técnica
```

## 🔧 Setup de Desenvolvimento

### Pré-requisitos
- Flutter 3.19+
- Dart 3.3+
- Conta Firebase
- API keys (OpenAI, Anthropic)

### Instalação
```bash
# Clone do repositório
git clone https://github.com/seu-usuario/nutria_app.git
cd nutria_app

# Dependências
flutter pub get

# Configurar Firebase
flutterfire configure

# Rodar app
flutter run
```

## 📊 Roadmap

### 🎯 Milestone 1: Fundação (Semanas 1-2)
- [x] Setup projeto e repositório
- [ ] Configuração Firebase
- [ ] Sistema de autenticação
- [ ] Design system base

### 🤖 Milestone 2: Core IA (Semanas 3-4)
- [ ] Integração GPT-4/Claude
- [ ] Processamento de comandos
- [ ] Interface de chat
- [ ] Voice input

### 📊 Milestone 3: Dashboard Visual (Semanas 5-6)
- [ ] Círculo de calorias animado
- [ ] Cards de refeições
- [ ] Barras de macronutrientes
- [ ] Real-time updates

### 🥗 Milestone 4: Inteligência Nutricional (Semanas 7-8)
- [ ] Base dados TACO + FatSecret
- [ ] Cálculos TMB/TDEE
- [ ] Geração de plano alimentar
- [ ] Sistema de sugestões

### 🧠 Milestone 5: Aprendizado (Semanas 9-10)
- [ ] Análise de padrões
- [ ] Notificações inteligentes
- [ ] Insights personalizados
- [ ] Gamificação

### 🚀 Milestone 6: Lançamento (Semanas 11-12)
- [ ] Polish visual e UX
- [ ] Testes com usuários
- [ ] Preparação stores
- [ ] Launch oficial

## 📈 Métricas de Sucesso

- **Performance:** IA responde < 2 segundos
- **Produto:** Retenção D7 > 40%
- **Código:** Coverage > 80%
- **Qualidade:** Crash-free rate > 99.5%

## 🤝 Contribuição

Este projeto segue:
- **Clean Architecture** - Separação clara de responsabilidades
- **BLoC Pattern** - Gerenciamento de estado reativo
- **Conventional Commits** - Mensagens padronizadas
- **Test-Driven Development** - Testes como primeira prioridade

## 📄 Licença

[Licença a ser definida]

## 📞 Contato

Para dúvidas sobre desenvolvimento ou colaboração, consulte a documentação técnica em `/docs` ou abra uma issue.

---

**Status Atual:** 🏗️ Em desenvolvimento ativo  
**Versão:** 0.1.0-alpha  
**Última atualização:** Agosto 2025