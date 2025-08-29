# claude.md - Assistente Nutria

## 🎯 CONTEXTO DO PROJETO

### Visão Geral
O Assistente Nutria é um aplicativo móvel revolucionário de nutrição onde uma IA controla 100% da interface através de comandos naturais de voz/texto. O usuário simplesmente fala "comi um hambúrguer" e a IA faz todo o trabalho de registro, cálculo e atualização visual.

### Problema Central
- Apps de nutrição atuais têm 87% de taxa de abandono em 7 dias
- Causa: Fricção excessiva (2min para registrar uma refeição)
- Solução: Reduzir para 10 segundos via comandos naturais

### Decisões Técnicas Fundamentais
- **Stack:** Flutter (Dart) + Firebase + GPT-4/Claude API
- **Plataformas:** iOS e Android
- **Arquitetura:** Clean Architecture com BLoC pattern
- **Database:** Firestore para dados, SQLite para cache local
- **IA Model:** GPT-4 com fallback para Claude 3
- **Dados Nutricionais:** Tabela TACO + API FatSecret

## 📁 ESTRUTURA DO PROJETO

```
nutria_app/
├── lib/
│   ├── core/
│   │   ├── config/
│   │   │   ├── app_config.dart          # Configurações gerais
│   │   │   ├── firebase_config.dart     # Setup Firebase
│   │   │   └── ai_config.dart          # API keys e endpoints
│   │   ├── constants/
│   │   │   ├── app_colors.dart         # Paleta de cores
│   │   │   ├── app_strings.dart        # Strings da UI
│   │   │   └── nutritional_data.dart   # Constantes nutricionais
│   │   ├── theme/
│   │   │   └── app_theme.dart          # Tema do Material
│   │   └── utils/
│   │       ├── validators.dart         # Validações
│   │       └── formatters.dart         # Formatadores
│   │
│   ├── data/
│   │   ├── datasources/
│   │   │   ├── remote/
│   │   │   │   ├── ai_remote_datasource.dart
│   │   │   │   └── nutrition_remote_datasource.dart
│   │   │   └── local/
│   │   │       ├── cache_datasource.dart
│   │   │       └── user_preferences.dart
│   │   ├── models/
│   │   │   ├── meal_model.dart
│   │   │   ├── food_model.dart
│   │   │   ├── user_model.dart
│   │   │   └── ai_response_model.dart
│   │   └── repositories/
│   │       ├── meal_repository_impl.dart
│   │       └── ai_repository_impl.dart
│   │
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── meal.dart
│   │   │   ├── food.dart
│   │   │   ├── user.dart
│   │   │   └── nutrition_goal.dart
│   │   ├── repositories/
│   │   │   ├── meal_repository.dart
│   │   │   └── ai_repository.dart
│   │   └── usecases/
│   │       ├── process_voice_command.dart
│   │       ├── calculate_nutrition.dart
│   │       ├── generate_meal_plan.dart
│   │       └── track_meal.dart
│   │
│   ├── presentation/
│   │   ├── screens/
│   │   │   ├── splash/
│   │   │   ├── onboarding/
│   │   │   ├── dashboard/
│   │   │   └── profile/
│   │   ├── widgets/
│   │   │   ├── calories_circle_widget.dart
│   │   │   ├── meal_card_widget.dart
│   │   │   ├── macro_bar_widget.dart
│   │   │   └── voice_input_widget.dart
│   │   └── bloc/
│   │       ├── ai_command/
│   │       ├── dashboard/
│   │       └── meal_tracking/
│   │
│   └── main.dart
│
├── assets/
│   ├── images/
│   ├── animations/
│   └── fonts/
│
├── test/
│   ├── unit/
│   ├── widget/
│   └── integration/
│
├── pubspec.yaml
├── claude.md                    # Este arquivo
└── README.md
```

## 🔧 CONFIGURAÇÕES ESSENCIAIS

### Dependencies (pubspec.yaml)
```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # Firebase
  firebase_core: ^2.24.0
  firebase_auth: ^4.15.0
  cloud_firestore: ^4.13.0
  firebase_analytics: ^10.7.0
  
  # State Management
  flutter_bloc: ^8.1.3
  equatable: ^2.0.5
  
  # UI/UX
  flutter_animate: ^4.3.0
  lottie: ^2.7.0
  google_fonts: ^6.1.0
  
  # AI & Voice
  http: ^1.1.0
  speech_to_text: ^6.4.0
  flutter_tts: ^3.8.3
  
  # Local Storage
  sqflite: ^2.3.0
  shared_preferences: ^2.2.2
  
  # Utils
  intl: ^0.18.1
  dio: ^5.4.0
  json_annotation: ^4.8.1
```

## 🤖 PROMPTS DE IA PADRONIZADOS

### Prompt Base para Processamento de Comandos
```markdown
Você é Nutria, uma nutricionista IA especializada em tornar o tracking nutricional extremamente simples.

CONTEXTO DO USUÁRIO:
- Nome: {user_name}
- Meta calórica: {daily_calories} kcal
- Objetivo: {goal}
- Restrições: {restrictions}
- Histórico hoje: {today_meals}

COMANDO: "{user_input}"

INSTRUÇÕES:
1. Identifique a intenção (adicionar/remover/modificar/consultar)
2. Extraia alimentos e quantidades
3. Use a tabela nutricional brasileira TACO quando possível
4. Para quantidades não especificadas, use porções padrão brasileiras
5. Seja preciso mas arredonde valores para facilitar leitura

RESPONDA SEMPRE EM JSON:
{
  "action": "add_meal|update_meal|delete_meal|show_stats|suggest|clarify",
  "confidence": 0.0-1.0,
  "data": {
    "meal_type": "breakfast|lunch|dinner|snack",
    "foods": [
      {
        "name": "string",
        "quantity": number,
        "unit": "g|ml|unit|cup|plate",
        "calories": number,
        "protein": number,
        "carbs": number,
        "fat": number
      }
    ],
    "total_calories": number
  },
  "response": "Mensagem amigável e motivadora em português brasileiro",
  "clarification_needed": null | "string com pergunta específica"
}
```

### Prompt para Geração de Plano Alimentar
```markdown
Crie um plano alimentar semanal personalizado.

PERFIL:
- Sexo: {gender}
- Idade: {age} anos
- Peso: {weight} kg
- Altura: {height} cm
- Atividade: {activity_level}
- Objetivo: {goal}
- Restrições: {restrictions}
- Preferências: {preferences}

REQUISITOS:
- TMB calculado: {bmr} kcal
- Meta calórica: {target_calories} kcal
- Distribuição: Proteína {protein}%, Carbs {carbs}%, Gordura {fat}%
- Refeições: {meals_per_day} por dia
- Orçamento: {budget_level}

Gere um JSON com plano realista usando alimentos brasileiros comuns.
```

## 🎨 PADRÕES DE CÓDIGO

### Modelo de Use Case
```dart
class ProcessVoiceCommand {
  final AiRepository aiRepository;
  final MealRepository mealRepository;
  
  ProcessVoiceCommand({
    required this.aiRepository,
    required this.mealRepository,
  });
  
  Future<Either<Failure, MealEntity>> call(String voiceInput) async {
    try {
      // 1. Enviar para IA
      final aiResponse = await aiRepository.processCommand(voiceInput);
      
      // 2. Validar resposta
      if (aiResponse.confidence < 0.7) {
        return Left(LowConfidenceFailure(aiResponse.clarificationNeeded));
      }
      
      // 3. Executar ação
      switch (aiResponse.action) {
        case 'add_meal':
          return await mealRepository.addMeal(aiResponse.data);
        // ... outros casos
      }
    } catch (e) {
      return Left(UnexpectedFailure(e.toString()));
    }
  }
}
```

### Modelo de Widget Reativo
```dart
class CaloriesCircleWidget extends StatelessWidget {
  final double consumed;
  final double target;
  
  @override
  Widget build(BuildContext context) {
    return BlocBuilder<DashboardBloc, DashboardState>(
      builder: (context, state) {
        return AnimatedContainer(
          duration: Duration(milliseconds: 500),
          child: CustomPaint(
            painter: CircleProgressPainter(
              progress: consumed / target,
              gradient: _getGradientByProgress(consumed / target),
            ),
            child: _buildCenterContent(),
          ),
        );
      },
    );
  }
}
```

## 🧪 PADRÕES DE TESTE

### Teste de Use Case
```dart
void main() {
  group('ProcessVoiceCommand', () {
    test('deve adicionar refeição quando comando for válido', () async {
      // Arrange
      final mockAiRepo = MockAiRepository();
      final mockMealRepo = MockMealRepository();
      final usecase = ProcessVoiceCommand(
        aiRepository: mockAiRepo,
        mealRepository: mockMealRepo,
      );
      
      when(mockAiRepo.processCommand(any))
          .thenAnswer((_) async => validAiResponse);
      
      // Act
      final result = await usecase('comi arroz e feijão');
      
      // Assert
      expect(result.isRight(), true);
      verify(mockMealRepo.addMeal(any)).called(1);
    });
  });
}
```

## 📊 COMANDOS ESSENCIAIS DA IA

### Prioridade P0 (MVP)
1. **Adicionar refeição:** "Comi X" → `add_meal`
2. **Remover refeição:** "Cancelar X" → `delete_meal`
3. **Modificar quantidade:** "Na verdade foram X" → `update_meal`
4. **Ver progresso:** "Como estou hoje?" → `show_stats`

### Prioridade P1
5. **Sugestão:** "O que comer no jantar?" → `suggest`
6. **Histórico:** "O que comi ontem?" → `show_history`
7. **Meta:** "Quero perder X kg" → `update_goal`

### Prioridade P2
8. **Água:** "Bebi X ml" → `add_water`
9. **Exercício:** "Corri X min" → `add_exercise`
10. **Humor:** "Estou com fome" → `mood_check`

## 🚀 CHECKLIST DE IMPLEMENTAÇÃO

### Semana 1-2: Fundação
- [ ] Setup projeto Flutter
- [ ] Configurar Firebase (Auth, Firestore, Analytics)
- [ ] Implementar design system base
- [ ] Criar estrutura de pastas
- [ ] Setup CI/CD com GitHub Actions
- [ ] Implementar autenticação (Google + Apple)

### Semana 3-4: Core IA
- [ ] Integração com GPT-4 API
- [ ] Parser de respostas JSON
- [ ] Sistema de retry e fallback
- [ ] Cache de respostas comuns
- [ ] Implementar 4 comandos P0
- [ ] Voice-to-text e Text-to-speech

### Semana 5-6: Dashboard
- [ ] Círculo animado de calorias
- [ ] Cards de refeições
- [ ] Barras de macronutrientes
- [ ] Animações e transições
- [ ] Bottom navigation
- [ ] FAB para comando de voz

### Semana 7-8: Inteligência
- [ ] Popular base com 100 alimentos TACO
- [ ] Sistema de sinônimos
- [ ] Fuzzy matching
- [ ] Geração de plano alimentar
- [ ] Cálculo de TMB/TDEE
- [ ] Sistema de porções

### Semana 9-10: Polish
- [ ] Aprendizado de padrões
- [ ] Notificações inteligentes
- [ ] Insights semanais
- [ ] Modo offline
- [ ] Testes com 10 beta users
- [ ] Deploy para stores

## 🎯 MÉTRICAS DE SUCESSO

### Performance
- Tempo de resposta IA: < 2 segundos
- FPS da interface: 60fps constante
- Tamanho do app: < 50MB
- Cache offline: 7 dias de dados

### Produto
- Retenção D7: > 40%
- Comandos por dia: > 5 por usuário
- Taxa de compreensão: > 85%
- NPS: > 7

### Código
- Coverage de testes: > 80%
- Crash-free rate: > 99.5%
- Build time: < 5 minutos
- Zero warnings/errors no analyzer

## 🔥 COMANDOS ÚTEIS

### Development
```bash
# Rodar app em debug
flutter run

# Build para produção
flutter build apk --release
flutter build ios --release

# Rodar testes
flutter test

# Analisar código
flutter analyze

# Gerar código (json_serializable)
flutter pub run build_runner build --delete-conflicting-outputs

# Firebase deploy
flutterfire configure
```

### Git Flow
```bash
# Nova feature
git checkout -b feature/nome-da-feature

# Commit semântico
git commit -m "feat: adiciona comando de voz"
git commit -m "fix: corrige cálculo de calorias"
git commit -m "refactor: melhora performance do dashboard"

# Deploy
git tag -a v1.0.0 -m "MVP Release"
git push origin --tags
```

## 🐛 TROUBLESHOOTING COMUM

### Problema: IA não entende comandos em português
**Solução:** Adicionar contexto no prompt: "Responda sempre em português brasileiro considerando cultura alimentar brasileira"

### Problema: Dashboard lagga com muitas animações
**Solução:** Usar `RepaintBoundary` e `AnimatedBuilder` ao invés de `setState`

### Problema: Cálculo de calorias impreciso
**Solução:** Implementar fuzzy matching com threshold de 0.8 para nomes de alimentos

### Problema: Voice input não funciona em iOS
**Solução:** Adicionar permissões no Info.plist:
```xml
<key>NSMicrophoneUsageDescription</key>
<string>Nutria precisa acessar o microfone para comandos de voz</string>
```

## 📝 NOTAS IMPORTANTES

1. **SEMPRE** use Clean Architecture - não misture camadas
2. **NUNCA** commite API keys - use variáveis de ambiente
3. **SEMPRE** trate erros de rede com retry exponencial
4. **CACHE** agressivamente - usuários usam apps offline
5. **ANIME** com parcimônia - performance > beleza
6. **TESTE** fluxos críticos - registro de refeição é vital
7. **VALIDE** inputs da IA - nunca confie 100%
8. **DOCUMENTE** decisões técnicas importantes
9. **MONITORE** uso da API - controle custos
10. **ITERATE** baseado em feedback real de usuários

## 🎨 DESIGN TOKENS

### Cores
```dart
class AppColors {
  static const primary = Color(0xFF667EEA);      // Roxo principal
  static const secondary = Color(0xFF764BA2);    // Roxo escuro
  static const success = Color(0xFF4CAF50);      // Verde sucesso
  static const warning = Color(0xFFFF9800);      // Laranja aviso
  static const error = Color(0xFFFF6B6B);        // Vermelho erro
  static const background = Color(0xFFF8F9FA);   // Cinza claro
  static const text = Color(0xFF1A1A2E);         // Preto texto
  static const textLight = Color(0xFF999999);    // Cinza texto
}
```

### Tipografia
```dart
class AppTextStyles {
  static const headline1 = TextStyle(
    fontSize: 32,
    fontWeight: FontWeight.w800,
  );
  static const bodyText = TextStyle(
    fontSize: 16,
    fontWeight: FontWeight.w400,
  );
}
```

### Espaçamentos
```dart
class AppSpacing {
  static const xs = 4.0;
  static const sm = 8.0;
  static const md = 16.0;
  static const lg = 24.0;
  static const xl = 32.0;
}
```

## 🚨 ALERTAS E LEMBRETES

⚠️ **CRÍTICO:** Implementar rate limiting na API (100 requests/min)
⚠️ **SEGURANÇA:** Criptografar dados de saúde localmente
⚠️ **LEGAL:** Implementar LGPD compliance antes do launch
⚠️ **UX:** Onboarding não pode passar de 3 minutos
⚠️ **PERFORMANCE:** Dashboard deve carregar < 1 segundo

---

**Última atualização:** ${new Date().toLocaleDateString('pt-BR')}
**Versão:** 1.0.0
**Mantido por:** Time Nutria

Este arquivo deve ser atualizado a cada sprint com decisões técnicas e aprendizados.