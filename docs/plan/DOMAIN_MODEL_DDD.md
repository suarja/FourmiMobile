# Domain Model - Fourmi App
## Domain-Driven Design Architecture

### Vision Stratégique

**Fourmi** implémente un système de **quêtes éducatives financières** avec une interface d'inversion où l'application guide l'utilisateur. L'architecture DDD structure le domaine en 3 Bounded Contexts indépendants mais collaboratifs.

## Strategic Design - Bounded Contexts

### Context Map

```ascii
┌─────────────────────────────────────────────────────────────────┐
│                       CONTEXT MAP FOURMI                        │
│                                                                 │
│  ┌─ USER PROGRESSION ─┐    ┌─ FINANCIAL DATA ─┐                │
│  │ • Quêtes           │◄──►│ • Profil          │                │
│  │ • Étapes           │    │ • Revenus/Dépenses│                │
│  │ • Progression      │    │ • Validation IA   │                │
│  │ • Experience Points│    │ • Pending Facts   │                │
│  │ • Récompenses      │    │ • Currency Values │                │
│  └────────────────────┘    └───────────────────┘                │
│           │                          │                          │
│           │     ┌─ EDUCATIONAL ─┐    │                          │
│           └────►│ • Contenu      │◄───┘                          │
│                 │ • Scénarios    │                              │
│                 │ • Messages     │                              │
│                 │ • Validations  │                              │
│                 └────────────────┘                              │
│                          │                                      │
│                          │                                      │
│                ┌─ PROJECT MANAGEMENT ─┐                         │
│                │ • Projets immobiliers │                        │
│                │ • Simulations         │                        │
│                │ • Comparaisons        │                        │
│                │ • États FRESH/STALE   │                        │
│                └───────────────────────┘                        │
└─────────────────────────────────────────────────────────────────┘
```

**Relations entre contextes** :
- **USER PROGRESSION ↔ FINANCIAL DATA** : Shared Kernel (données utilisateur communes)
- **USER PROGRESSION → PROJECT MANAGEMENT** : Customer/Supplier (progression débloque projets)
- **FINANCIAL DATA → PROJECT MANAGEMENT** : Customer/Supplier (données alimentent projets)
- **EDUCATIONAL → USER PROGRESSION** : Customer/Supplier (contenu éducatif pour quêtes)
- **EDUCATIONAL → FINANCIAL DATA** : Open/Host (validation des scénarios éducatifs)

## Bounded Context 1: USER PROGRESSION

### Responsabilités
- Orchestrer le parcours éducatif utilisateur
- Gérer la gamification et les récompenses  
- Contrôler les déblocages conditionnels
- Maintenir la progression globale

### Ubiquitous Language

**Concepts métier** :
- **Quest** : Parcours éducatif thématique (Budget, Habitudes, Projets)
- **Step** : Étape atomique dans une quête (collecte donnée, validation)
- **Progression** : État d'avancement utilisateur global
- **Unlock** : Déblocage conditionnel de nouvelles fonctionnalités
- **Milestone** : Étape importante avec récompense
- **UserJourney** : Parcours personnalisé selon profil

### Agrégats

#### Quest Aggregate (Racine)

```typescript
export class Quest {
  private constructor(
    private readonly id: QuestId,
    private readonly metadata: QuestMetadata,
    private readonly steps: Step[],
    private readonly prerequisites: Prerequisite[],
    private status: QuestStatus
  ) {}

  // Factory methods
  static create(metadata: QuestMetadata, steps: Step[]): Quest
  static fromSnapshot(snapshot: QuestSnapshot): Quest

  // Business methods
  canBeStartedBy(user: UserId, completedQuests: QuestId[]): boolean
  startFor(user: UserId): DomainEvent[]
  completeStep(stepId: StepId, data: StepData): DomainEvent[]
  isCompleted(): boolean

  // Queries
  getNextStep(): Step | null
  getCompletionRate(): number
  getEstimatedDuration(): Duration
}

// Value Objects
export class QuestId extends ValueObject<string> {}
export class StepId extends ValueObject<string> {}

export enum QuestStatus {
  DRAFT = 'draft',
  PUBLISHED = 'published', 
  ARCHIVED = 'archived'
}

export enum QuestType {
  BUDGET_SETUP = 'budget_setup',
  FINANCIAL_HABITS = 'financial_habits',
  PROJECT_CREATION = 'project_creation',
  DEBT_ANALYSIS = 'debt_analysis'
}
```

#### UserProgression Aggregate (Racine)

```typescript
export class UserProgression {
  private constructor(
    private readonly userId: UserId,
    private activeQuest: QuestId | null,
    private completedQuests: Map<QuestId, CompletionData>,
    private unlockedFeatures: Set<FeatureId>,
    private level: ProgressionLevel,
    private experience: ExperiencePoints
  ) {}

  // Business methods
  startQuest(questId: QuestId): DomainEvent[]
  completeQuest(questId: QuestId, results: QuestResults): DomainEvent[]
  abandonQuest(questId: QuestId, reason: string): DomainEvent[]
  unlockFeature(featureId: FeatureId): DomainEvent[]

  // Queries
  getAvailableQuests(allQuests: Quest[]): Quest[]
  getCurrentLevel(): ProgressionLevel
  getNextMilestone(): Milestone | null
  hasCompletedQuest(questId: QuestId): boolean
  canAccessFeature(featureId: FeatureId): boolean

  // Progression calculation
  private calculateLevelFromExperience(): ProgressionLevel
  private getExperienceForQuest(questType: QuestType): number
}

// Value Objects
export class ExperiencePoints extends ValueObject<number> {
  static create(value: number): ExperiencePoints {
    if (value < 0) throw new DomainError('Experience cannot be negative');
    return new ExperiencePoints(value);
  }
}

export enum ProgressionLevel {
  BEGINNER = 'beginner',      // 0-499 XP
  INTERMEDIATE = 'intermediate', // 500-1499 XP  
  ADVANCED = 'advanced',      // 1500-2999 XP
  EXPERT = 'expert'           // 3000+ XP
}
```

#### ExperiencePoints Aggregate (Racine)

```typescript
export class ExperiencePoints {
  private constructor(
    private readonly userId: UserId,
    private currentXP: number,
    private level: ExperienceLevel,
    private earnedRewards: Reward[],
    private lastLevelUp: Date | null,
    private xpHistory: XPTransaction[]
  ) {}

  // Factory methods
  static create(userId: UserId): ExperiencePoints
  static fromSnapshot(snapshot: XPSnapshot): ExperiencePoints

  // Business methods
  earnXP(amount: number, source: XPSource, context: string): DomainEvent[] {
    const oldLevel = this.level;
    const oldXP = this.currentXP;
    
    this.currentXP += amount;
    this.xpHistory.push(new XPTransaction(amount, source, context, new Date()));
    
    const newLevel = this.calculateLevelFromXP(this.currentXP);
    const events: DomainEvent[] = [
      new XPEarnedEvent(this.userId, amount, source, context)
    ];

    if (newLevel !== oldLevel) {
      this.level = newLevel;
      this.lastLevelUp = new Date();
      const levelReward = this.generateLevelReward(newLevel);
      this.earnedRewards.push(levelReward);
      
      events.push(new LevelUpEvent(this.userId, oldLevel, newLevel, levelReward));
    }

    return events;
  }

  // Queries
  getCurrentLevel(): ExperienceLevel { return this.level; }
  getXPForNextLevel(): number {
    return this.getXPThresholdForLevel(this.level.getNext()) - this.currentXP;
  }
  
  canEarnXP(amount: number, source: XPSource): boolean {
    // Business rule: daily limits, source validations
    const dailyXP = this.getDailyXPFromSource(source);
    return dailyXP + amount <= this.getDailyLimitForSource(source);
  }

  private calculateLevelFromXP(xp: number): ExperienceLevel {
    if (xp < 500) return ExperienceLevel.BEGINNER;
    if (xp < 1500) return ExperienceLevel.INTERMEDIATE; 
    if (xp < 3000) return ExperienceLevel.ADVANCED;
    return ExperienceLevel.EXPERT;
  }

  private generateLevelReward(level: ExperienceLevel): Reward {
    const rewardMap = new Map([
      [ExperienceLevel.INTERMEDIATE, new Reward('badge', 'Budget Master', 'Maîtrise des bases budgétaires')],
      [ExperienceLevel.ADVANCED, new Reward('feature', 'Advanced Analysis', 'Analyses financières avancées débloquées')],
      [ExperienceLevel.EXPERT, new Reward('title', 'Financial Expert', 'Expert financier certifié Fourmi')]
    ]);
    return rewardMap.get(level) || new Reward('badge', 'Achievement', 'Nouveau niveau atteint');
  }
}

// Value Objects
export class ExperienceLevel extends ValueObject<string> {
  static readonly BEGINNER = new ExperienceLevel('beginner');
  static readonly INTERMEDIATE = new ExperienceLevel('intermediate');
  static readonly ADVANCED = new ExperienceLevel('advanced');  
  static readonly EXPERT = new ExperienceLevel('expert');

  getNext(): ExperienceLevel {
    const levels = [ExperienceLevel.BEGINNER, ExperienceLevel.INTERMEDIATE, 
                   ExperienceLevel.ADVANCED, ExperienceLevel.EXPERT];
    const currentIndex = levels.findIndex(l => l.equals(this));
    return levels[Math.min(currentIndex + 1, levels.length - 1)];
  }
}

export enum XPSource {
  QUEST_COMPLETION = 'quest_completion',
  STEP_COMPLETION = 'step_completion',
  PROFILE_UPDATE = 'profile_update',
  AI_INTERACTION = 'ai_interaction',
  PROJECT_CREATION = 'project_creation',
  DAILY_LOGIN = 'daily_login'
}

export class Reward {
  constructor(
    public readonly type: 'badge' | 'feature' | 'title' | 'unlock',
    public readonly name: string,
    public readonly description: string,
    public readonly earnedAt: Date = new Date()
  ) {}
}

export class XPTransaction {
  constructor(
    public readonly amount: number,
    public readonly source: XPSource,
    public readonly context: string,
    public readonly earnedAt: Date
  ) {}
}
```

### Domain Services

```typescript
export class QuestOrchestrationService {
  constructor(
    private questRepository: QuestRepository,
    private progressionRepository: UserProgressionRepository,
    private eventBus: DomainEventBus
  ) {}

  async startNextRecommendedQuest(userId: UserId): Promise<void> {
    const progression = await this.progressionRepository.getByUserId(userId);
    const availableQuests = await this.getAvailableQuests(progression);
    
    const recommendedQuest = this.selectBestQuestFor(progression, availableQuests);
    if (recommendedQuest) {
      const events = progression.startQuest(recommendedQuest.getId());
      await this.progressionRepository.save(progression);
      this.eventBus.publishAll(events);
    }
  }

  private selectBestQuestFor(progression: UserProgression, quests: Quest[]): Quest | null {
    // Business logic: prioriser selon niveau, objectifs, données manquantes
    return quests
      .filter(q => progression.canAccessQuest(q))
      .sort((a, b) => this.calculatePriority(b, progression) - this.calculatePriority(a, progression))
      [0] || null;
  }
}
```

## Bounded Context 2: FINANCIAL DATA

### Responsabilités
- Centraliser les données financières utilisateur
- Valider la cohérence des informations
- Orchestrer l'extraction IA avec validation humaine
- Maintenir l'historique des modifications

### Agrégats

#### FinancialProfile Aggregate (Racine)

```typescript
export class FinancialProfile {
  private constructor(
    private readonly userId: UserId,
    private incomes: Income[],
    private expenses: Expense[],
    private loans: Loan[],
    private lastUpdated: Date,
    private validationStatus: ValidationStatus
  ) {}

  // Business methods
  addIncome(income: Income): DomainEvent[]
  updateExpense(expenseId: ExpenseId, newData: Partial<ExpenseData>): DomainEvent[]
  removeLoan(loanId: LoanId): DomainEvent[]
  
  // Calculations
  calculateMonthlyBalance(): MoneyAmount {
    const totalIncome = this.getTotalMonthlyIncome();
    const totalExpenses = this.getTotalMonthlyExpenses();
    const totalLoanPayments = this.getTotalMonthlyLoanPayments();
    
    return totalIncome.subtract(totalExpenses).subtract(totalLoanPayments);
  }

  calculateDebtToIncomeRatio(): Percentage {
    const totalIncome = this.getTotalMonthlyIncome();
    const totalDebt = this.getTotalMonthlyLoanPayments();
    return new Percentage(totalDebt.divide(totalIncome).value);
  }

  // Validation
  validateConsistency(): ValidationResult {
    const balance = this.calculateMonthlyBalance();
    const issues: ValidationIssue[] = [];

    if (balance.isNegative() && balance.absoluteValue().isGreaterThan(MoneyAmount.fromEuros(500))) {
      issues.push(new ValidationIssue('SEVERE_NEGATIVE_BALANCE', 'Monthly balance is severely negative'));
    }

    return new ValidationResult(issues);
  }

  // Queries
  getFinancialHealthScore(): HealthScore {
    const balance = this.calculateMonthlyBalance();
    const dti = this.calculateDebtToIncomeRatio();
    
    // Business logic: score calculation
    let score = 50; // Base score
    if (balance.isPositive()) score += 30;
    if (dti.isLessThan(new Percentage(0.30))) score += 20; // DTI < 30%
    
    return new HealthScore(Math.min(100, score));
  }
}

// Value Objects
export class MoneyAmount extends ValueObject<number> {
  constructor(
    private cents: number,
    private currency: Currency = Currency.EUR
  ) {
    super(cents);
    if (!Number.isInteger(cents)) {
      throw new DomainError('Money amount must be in cents (integer)');
    }
  }

  static fromEuros(euros: number): MoneyAmount {
    return new MoneyAmount(Math.round(euros * 100), Currency.EUR);
  }

  static fromAmount(amount: number, currency: Currency): MoneyAmount {
    const multiplier = currency.getSubunitMultiplier();
    return new MoneyAmount(Math.round(amount * multiplier), currency);
  }

  toMajorUnit(): number {
    return this.cents / this.currency.getSubunitMultiplier();
  }

  add(other: MoneyAmount): MoneyAmount {
    if (!this.currency.equals(other.currency)) {
      throw new DomainError('Cannot add amounts with different currencies');
    }
    return new MoneyAmount(this.cents + other.cents, this.currency);
  }

  subtract(other: MoneyAmount): MoneyAmount {
    if (!this.currency.equals(other.currency)) {
      throw new DomainError('Cannot subtract amounts with different currencies');
    }
    return new MoneyAmount(this.cents - other.cents, this.currency);
  }

  isNegative(): boolean {
    return this.cents < 0;
  }

  getCurrency(): Currency {
    return this.currency;
  }

  format(): string {
    const amount = this.toMajorUnit();
    return `${amount.toFixed(this.currency.getDecimalPlaces())} ${this.currency.getSymbol()}`;
  }
}

// Currency Value Object
export class Currency extends ValueObject<string> {
  static readonly EUR = new Currency('EUR', '€', 2, 100);
  static readonly USD = new Currency('USD', '$', 2, 100);
  static readonly GBP = new Currency('GBP', '£', 2, 100);

  private constructor(
    private readonly code: string,
    private readonly symbol: string,
    private readonly decimalPlaces: number,
    private readonly subunitMultiplier: number
  ) {
    super(code);
  }

  static fromCode(code: string): Currency {
    const currencies = new Map([
      ['EUR', Currency.EUR],
      ['USD', Currency.USD], 
      ['GBP', Currency.GBP]
    ]);
    
    const currency = currencies.get(code.toUpperCase());
    if (!currency) {
      throw new DomainError(`Unsupported currency: ${code}`);
    }
    return currency;
  }

  getCode(): string { return this.code; }
  getSymbol(): string { return this.symbol; }
  getDecimalPlaces(): number { return this.decimalPlaces; }
  getSubunitMultiplier(): number { return this.subunitMultiplier; }
}

export class Income {
  constructor(
    private readonly id: IncomeId,
    private source: string,
    private amount: MoneyAmount,
    private frequency: PaymentFrequency
  ) {}

  getMonthlyAmount(): MoneyAmount {
    switch (this.frequency) {
      case PaymentFrequency.MONTHLY: return this.amount;
      case PaymentFrequency.ANNUAL: return new MoneyAmount(Math.round(this.amount.value / 12));
      default: throw new DomainError(`Unsupported frequency: ${this.frequency}`);
    }
  }
}
```

#### PendingFactsProcessor Aggregate

```typescript
export class PendingFactsProcessor {
  private constructor(
    private readonly userId: UserId,
    private pendingFacts: PendingFact[],
    private processingRules: ExtractionRule[]
  ) {}

  // Business methods
  extractFactsFromText(text: string, context: ExtractionContext): PendingFact[] {
    const extractedData = this.aiExtractionService.extract(text, context);
    
    return extractedData.map(data => {
      const confidence = this.calculateConfidence(data);
      const similarExisting = this.findSimilarExisting(data);
      
      return new PendingFact(
        PendingFactId.generate(),
        data.type,
        data.value,
        confidence,
        text,
        similarExisting ? SuggestedAction.UPDATE : SuggestedAction.ADD,
        similarExisting?.id
      );
    });
  }

  validateAndApprove(factId: PendingFactId, userApproval: UserApproval): DomainEvent[] {
    const fact = this.findPendingFact(factId);
    if (!fact) throw new DomainError('Pending fact not found');

    if (userApproval.isApproved()) {
      return [
        new FactApprovedEvent(this.userId, fact.getData(), fact.getSuggestedAction()),
        new PendingFactRemovedEvent(factId)
      ];
    } else {
      return [new PendingFactRejectedEvent(factId, userApproval.getReason())];
    }
  }
}
```

## Bounded Context 3: PROJECT MANAGEMENT

### Responsabilités  
- Gérer les projets financiers complexes (immobilier, consolidation dettes)
- Orchestrer les simulations et comparaisons
- Maintenir les états de fraîcheur des données
- Générer les analyses et recommandations

### Agrégats

#### Project Aggregate (Racine)

```typescript
export class Project {
  private constructor(
    private readonly id: ProjectId,
    private readonly userId: UserId,
    private readonly type: ProjectType,
    private name: string,
    private inputs: ProjectInputs,
    private results: ProjectResults | null,
    private state: ProjectState,
    private lastCalculated: Date | null
  ) {}

  // Business methods
  updateInputs(newInputs: Partial<ProjectInputs>): DomainEvent[] {
    const oldInputs = this.inputs;
    this.inputs = { ...this.inputs, ...newInputs };
    
    const events: DomainEvent[] = [
      new ProjectInputsUpdatedEvent(this.id, oldInputs, this.inputs)
    ];

    // If inputs changed significantly, mark as STALE
    if (this.hasSignificantChanges(oldInputs, this.inputs)) {
      this.state = ProjectState.STALE;
      events.push(new ProjectMarkedStaleEvent(this.id));
    }

    return events;
  }

  calculate(calculator: ProjectCalculator): DomainEvent[] {
    const newResults = calculator.calculate(this.type, this.inputs);
    this.results = newResults;
    this.state = ProjectState.FRESH;
    this.lastCalculated = new Date();

    return [
      new ProjectCalculatedEvent(this.id, newResults),
      new ProjectStateChangedEvent(this.id, ProjectState.STALE, ProjectState.FRESH)
    ];
  }

  // Queries
  needsRecalculation(): boolean {
    return this.state === ProjectState.STALE || 
           this.state === ProjectState.NEEDS_DATA ||
           (this.lastCalculated && this.isCalculationOutdated());
  }

  getRecommendation(): ProjectRecommendation | null {
    if (!this.results) return null;
    return this.type.generateRecommendation(this.results);
  }
}

// Project Types (Strategy Pattern)
export abstract class ProjectType {
  abstract calculate(inputs: ProjectInputs): ProjectResults;
  abstract validate(inputs: ProjectInputs): ValidationResult;
  abstract generateRecommendation(results: ProjectResults): ProjectRecommendation;
}

export class RentVsBuyProjectType extends ProjectType {
  calculate(inputs: RentVsBuyInputs): RentVsBuyResults {
    const monthlyRent = inputs.monthlyRent;
    const purchasePrice = inputs.purchasePrice;
    const downPayment = inputs.downPayment;
    const mortgageRate = inputs.mortgageRate;
    
    // PMT calculation
    const loanAmount = purchasePrice.subtract(downPayment);
    const monthlyPayment = this.calculatePMT(loanAmount, mortgageRate, 25 * 12);
    
    // Break-even analysis
    const monthlyOwnershipCost = monthlyPayment
      .add(inputs.propertyTaxes)
      .add(inputs.insurance)
      .add(inputs.maintenance);
    
    const breakEvenMonths = this.calculateBreakEven(
      monthlyRent, 
      monthlyOwnershipCost, 
      downPayment,
      inputs.opportunityCostRate
    );

    return new RentVsBuyResults({
      monthlyRent,
      monthlyOwnership: monthlyOwnershipCost,
      breakEvenMonths,
      totalCostRent5Years: monthlyRent.multiply(60),
      totalCostBuy5Years: this.calculateTotalOwnershipCost(5, inputs),
      recommendation: breakEvenMonths.isLessThan(36) ? 'BUY' : 'RENT'
    });
  }

  generateRecommendation(results: RentVsBuyResults): ProjectRecommendation {
    if (results.recommendation === 'BUY') {
      return new ProjectRecommendation(
        'BUY',
        `L'achat est avantageux avec un seuil de rentabilité de ${results.breakEvenMonths} mois`,
        [
          `Économies sur 5 ans: ${results.totalCostRent5Years.subtract(results.totalCostBuy5Years).toEuros()}€`,
          'Vous construisez un patrimoine immobilier',
          'Protection contre l\'inflation des loyers'
        ]
      );
    } else {
      return new ProjectRecommendation(
        'RENT',
        `La location reste plus avantageuse sur ${results.breakEvenMonths} mois`,
        [
          'Plus de flexibilité géographique',
          'Pas de frais d\'entretien ni de taxes foncières',
          'Capital disponible pour autres investissements'
        ]
      );
    }
  }
}
```

## Bounded Context 4: EDUCATIONAL CONTENT

### Responsabilités
- Gérer le contenu éducatif des quêtes de façon indépendante
- Orchestrer les scénarios pédagogiques et messages contextuels  
- Valider la cohérence éducative avec les données financières
- Maintenir la progression pédagogique et adaptation au niveau utilisateur

### Agrégats

#### EducationalContent Aggregate (Racine)

```typescript
export class EducationalContent {
  private constructor(
    private readonly id: ContentId,
    private readonly questId: QuestId,
    private scenarios: EducationalScenario[],
    private validationRules: ContentValidationRule[],
    private adaptationLogic: ContentAdaptation,
    private metadata: ContentMetadata
  ) {}

  // Factory methods
  static createForQuest(questId: QuestId, scenarios: EducationalScenario[]): EducationalContent
  static fromSnapshot(snapshot: ContentSnapshot): EducationalContent

  // Business methods
  getScenarioForStep(stepId: StepId, userContext: UserContext): EducationalScenario {
    const applicableScenarios = this.scenarios.filter(s => 
      s.appliesTo(stepId, userContext.getLevel(), userContext.getProfile())
    );
    
    return this.adaptationLogic.selectBestScenario(applicableScenarios, userContext);
  }

  validateContentConsistency(financialData: FinancialProfile): ValidationResult {
    const issues: ValidationIssue[] = [];
    
    this.validationRules.forEach(rule => {
      const result = rule.validate(this.scenarios, financialData);
      if (!result.isValid()) {
        issues.push(...result.getIssues());
      }
    });

    return new ValidationResult(issues);
  }

  adaptToUserLevel(userLevel: ExperienceLevel): DomainEvent[] {
    const oldScenarios = [...this.scenarios];
    this.scenarios = this.scenarios.map(scenario => 
      scenario.adaptToLevel(userLevel)
    );

    if (this.hasSignificantChanges(oldScenarios, this.scenarios)) {
      return [new ContentAdaptedEvent(this.id, userLevel, this.questId)];
    }
    return [];
  }

  // Queries
  getEstimatedReadingTime(): Duration {
    return this.scenarios.reduce((total, scenario) => 
      total.add(scenario.getEstimatedReadingTime()), Duration.zero()
    );
  }

  getComplexityScore(): ComplexityScore {
    const averageComplexity = this.scenarios
      .map(s => s.getComplexityScore().getValue())
      .reduce((sum, score) => sum + score, 0) / this.scenarios.length;
    
    return new ComplexityScore(Math.round(averageComplexity));
  }
}

// Educational Value Objects
export class EducationalScenario {
  constructor(
    private readonly id: ScenarioId,
    private messages: ContextualMessage[],
    private explanations: FinancialExplanation[],
    private interactionPrompts: InteractionPrompt[],
    private applicabilityRules: ApplicabilityRule[]
  ) {}

  appliesTo(stepId: StepId, userLevel: ExperienceLevel, profile: FinancialProfile): boolean {
    return this.applicabilityRules.every(rule => 
      rule.evaluate(stepId, userLevel, profile)
    );
  }

  adaptToLevel(level: ExperienceLevel): EducationalScenario {
    const adaptedMessages = this.messages.map(msg => msg.adaptToLevel(level));
    const adaptedExplanations = this.explanations.filter(exp => 
      exp.isAppropriateForLevel(level)
    );

    return new EducationalScenario(
      this.id,
      adaptedMessages,
      adaptedExplanations,
      this.interactionPrompts,
      this.applicabilityRules
    );
  }

  getEstimatedReadingTime(): Duration {
    const wordsCount = this.messages.reduce((count, msg) => 
      count + msg.getWordCount(), 0
    );
    return Duration.fromMinutes(Math.ceil(wordsCount / 200)); // 200 words/minute
  }

  getComplexityScore(): ComplexityScore {
    const messageComplexity = this.messages.reduce((sum, msg) => 
      sum + msg.getComplexityScore(), 0
    ) / this.messages.length;
    
    const explanationComplexity = this.explanations.reduce((sum, exp) => 
      sum + exp.getComplexityScore(), 0
    ) / Math.max(this.explanations.length, 1);

    return new ComplexityScore((messageComplexity + explanationComplexity) / 2);
  }
}

export class ContextualMessage {
  constructor(
    private readonly id: MessageId,
    private content: string,
    private level: MessageLevel,
    private triggers: MessageTrigger[],
    private personalization: PersonalizationRule[]
  ) {}

  adaptToLevel(userLevel: ExperienceLevel): ContextualMessage {
    if (this.level.isTooAdvancedFor(userLevel)) {
      return this.simplify();
    }
    if (this.level.isTooBasicFor(userLevel)) {
      return this.enrich();
    }
    return this;
  }

  getWordCount(): number {
    return this.content.split(/\s+/).length;
  }

  getComplexityScore(): number {
    const sentenceCount = this.content.split(/[.!?]+/).length;
    const avgWordsPerSentence = this.getWordCount() / sentenceCount;
    
    // Simple complexity heuristic
    if (avgWordsPerSentence < 10) return 1; // Simple
    if (avgWordsPerSentence < 15) return 2; // Medium  
    return 3; // Complex
  }
}

export enum MessageLevel {
  BEGINNER = 'beginner',
  INTERMEDIATE = 'intermediate', 
  ADVANCED = 'advanced'
}

export class ComplexityScore extends ValueObject<number> {
  constructor(score: number) {
    super(score);
    if (score < 1 || score > 5) {
      throw new DomainError('Complexity score must be between 1 and 5');
    }
  }

  isAppropriateForLevel(level: ExperienceLevel): boolean {
    const levelScoreMap = new Map([
      [ExperienceLevel.BEGINNER, [1, 2]],
      [ExperienceLevel.INTERMEDIATE, [2, 3, 4]],
      [ExperienceLevel.ADVANCED, [3, 4, 5]],
      [ExperienceLevel.EXPERT, [4, 5]]
    ]);

    const appropriateScores = levelScoreMap.get(level) || [1, 2];
    return appropriateScores.includes(this.value);
  }
}
```

### Domain Services Educational

```typescript
export class ContentAdaptationService {
  constructor(
    private contentRepo: EducationalContentRepository,
    private userProgressionRepo: UserProgressionRepository
  ) {}

  async adaptContentForUser(questId: QuestId, userId: UserId): Promise<EducationalContent> {
    const content = await this.contentRepo.getByQuestId(questId);
    const progression = await this.userProgressionRepo.getByUserId(userId);
    
    const userLevel = progression.getCurrentLevel();
    const events = content.adaptToUserLevel(userLevel);
    
    await this.contentRepo.save(content);
    return content;
  }

  async validateContentConsistency(questId: QuestId, userId: UserId): Promise<ValidationResult> {
    const content = await this.contentRepo.getByQuestId(questId);
    const financialProfile = await this.financialProfileRepo.getByUserId(userId);
    
    return content.validateContentConsistency(financialProfile);
  }
}
```

## Domain Events

### Event Definitions

```typescript
// User Progression Events
export class QuestStartedEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly questId: QuestId,
    public readonly startedAt: Date = new Date()
  ) { super(); }
}

export class StepCompletedEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly questId: QuestId,
    public readonly stepId: StepId,
    public readonly data: StepData,
    public readonly completedAt: Date = new Date()
  ) { super(); }
}

export class QuestCompletedEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly questId: QuestId,
    public readonly results: QuestResults,
    public readonly experienceGained: number,
    public readonly completedAt: Date = new Date()
  ) { super(); }
}

// Financial Data Events  
export class FinancialDataValidatedEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly dataType: string,
    public readonly oldValue: any,
    public readonly newValue: any,
    public readonly validatedAt: Date = new Date()
  ) { super(); }
}

// Project Events
export class ProjectCreatedEvent extends DomainEvent {
  constructor(
    public readonly projectId: ProjectId,
    public readonly userId: UserId,
    public readonly type: ProjectType,
    public readonly createdAt: Date = new Date()
  ) { super(); }
}

export class ProjectCalculatedEvent extends DomainEvent {
  constructor(
    public readonly projectId: ProjectId,
    public readonly results: ProjectResults,
    public readonly calculatedAt: Date = new Date()
  ) { super(); }
}

// Experience Points Events
export class XPEarnedEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly amount: number,
    public readonly source: XPSource,
    public readonly context: string,
    public readonly earnedAt: Date = new Date()
  ) { super(); }
}

export class LevelUpEvent extends DomainEvent {
  constructor(
    public readonly userId: UserId,
    public readonly oldLevel: ExperienceLevel,
    public readonly newLevel: ExperienceLevel,
    public readonly reward: Reward,
    public readonly levelUpAt: Date = new Date()
  ) { super(); }
}

// Educational Content Events
export class ContentAdaptedEvent extends DomainEvent {
  constructor(
    public readonly contentId: ContentId,
    public readonly userLevel: ExperienceLevel,
    public readonly questId: QuestId,
    public readonly adaptedAt: Date = new Date()
  ) { super(); }
}

export class ContentValidationFailedEvent extends DomainEvent {
  constructor(
    public readonly contentId: ContentId,
    public readonly questId: QuestId,
    public readonly validationIssues: ValidationIssue[],
    public readonly failedAt: Date = new Date()
  ) { super(); }
}
```

### Event Handlers (Cross-Context Integration)

```typescript
// When quest completed → unlock project features
export class QuestCompletedHandler {
  constructor(
    private userProgressionRepo: UserProgressionRepository,
    private questRepo: QuestRepository
  ) {}

  async handle(event: QuestCompletedEvent): Promise<void> {
    const progression = await this.userProgressionRepo.getByUserId(event.userId);
    const quest = await this.questRepo.getById(event.questId);

    // Business rule: Budget quest unlocks project creation
    if (quest.getType() === QuestType.BUDGET_SETUP) {
      const events = progression.unlockFeature(FeatureId.PROJECT_CREATION);
      await this.userProgressionRepo.save(progression);
    }

    // Business rule: All basic quests unlock advanced features  
    const completedBasicQuests = [
      QuestType.BUDGET_SETUP,
      QuestType.FINANCIAL_HABITS
    ];

    if (completedBasicQuests.every(type => progression.hasCompletedQuestOfType(type))) {
      const events = progression.unlockFeature(FeatureId.ADVANCED_ANALYSIS);
      await this.userProgressionRepo.save(progression);
    }
  }
}
```

## Repository Interfaces (Ports)

```typescript
// User Progression Bounded Context
export interface QuestRepository {
  getById(id: QuestId): Promise<Quest>;
  getByType(type: QuestType): Promise<Quest[]>;
  getAvailableFor(userId: UserId): Promise<Quest[]>;
  save(quest: Quest): Promise<void>;
}

export interface UserProgressionRepository {
  getByUserId(userId: UserId): Promise<UserProgression>;
  save(progression: UserProgression): Promise<void>;
}

// Financial Data Bounded Context  
export interface FinancialProfileRepository {
  getByUserId(userId: UserId): Promise<FinancialProfile>;
  save(profile: FinancialProfile): Promise<void>;
}

export interface PendingFactsRepository {
  getByUserId(userId: UserId): Promise<PendingFactsProcessor>;
  save(processor: PendingFactsProcessor): Promise<void>;
}

// Project Management Bounded Context
export interface ProjectRepository {
  getById(id: ProjectId): Promise<Project>;
  getByUserId(userId: UserId): Promise<Project[]>;
  getByType(type: ProjectType, userId: UserId): Promise<Project[]>;
  save(project: Project): Promise<void>;
}

// Experience Points Bounded Context
export interface ExperiencePointsRepository {
  getByUserId(userId: UserId): Promise<ExperiencePoints>;
  save(experiencePoints: ExperiencePoints): Promise<void>;
}

// Educational Content Bounded Context  
export interface EducationalContentRepository {
  getByQuestId(questId: QuestId): Promise<EducationalContent>;
  getById(id: ContentId): Promise<EducationalContent>;
  getByUserLevel(level: ExperienceLevel): Promise<EducationalContent[]>;
  save(content: EducationalContent): Promise<void>;
}
```

## Domain Services

```typescript
export class ProjectRecommendationService {
  constructor(
    private projectRepo: ProjectRepository,
    private financialProfileRepo: FinancialProfileRepository
  ) {}

  async generateRecommendationFor(userId: UserId): Promise<ProjectRecommendation[]> {
    const profile = await this.financialProfileRepo.getByUserId(userId);
    const projects = await this.projectRepo.getByUserId(userId);

    const recommendations: ProjectRecommendation[] = [];

    // Business logic: recommend project types based on financial profile
    if (profile.hasPositiveBalance() && !projects.some(p => p.getType() === 'rent_vs_buy')) {
      recommendations.push(
        new ProjectRecommendation(
          'CREATE_RENT_VS_BUY',
          'Analysez votre capacité d\'achat immobilier',
          ['Votre solde mensuel positif permet d\'envisager un achat']
        )
      );
    }

    if (profile.hasMultipleDebts() && !projects.some(p => p.getType() === 'debt_consolidation')) {
      recommendations.push(
        new ProjectRecommendation(
          'CREATE_DEBT_CONSOLIDATION', 
          'Optimisez vos remboursements de dettes',
          ['Consolidation pourrait réduire vos mensualités']
        )
      );
    }

    return recommendations;
  }
}
```

## Event Bus Architecture - Decision & Implementation

### Architecture Decision: Event-Driven vs Simple Integration

**Decision**: Utiliser un EventBus simple pour MVP, évolution vers Event Sourcing pour v2

**Rationale**:
- MVP nécessite intégration cross-context mais pas complexité Event Sourcing
- Event Bus simple suffit pour notifications inter-agrégats
- Foundation pour évolution future vers CQRS/Event Sourcing

### EventBus MVP Implementation

```typescript
export interface DomainEventBus {
  publish<T extends DomainEvent>(event: T): Promise<void>;
  publishAll(events: DomainEvent[]): Promise<void>;
  subscribe<T extends DomainEvent>(
    eventType: new (...args: any[]) => T, 
    handler: EventHandler<T>
  ): void;
}

export class SimpleDomainEventBus implements DomainEventBus {
  private handlers: Map<string, EventHandler<any>[]> = new Map();

  async publish<T extends DomainEvent>(event: T): Promise<void> {
    const eventType = event.constructor.name;
    const handlersForEvent = this.handlers.get(eventType) || [];
    
    // Execute handlers sequentially for consistency
    for (const handler of handlersForEvent) {
      await handler.handle(event);
    }
  }

  async publishAll(events: DomainEvent[]): Promise<void> {
    // Process events in order to maintain consistency
    for (const event of events) {
      await this.publish(event);
    }
  }

  subscribe<T extends DomainEvent>(
    eventType: new (...args: any[]) => T,
    handler: EventHandler<T>
  ): void {
    const typeName = eventType.name;
    const existing = this.handlers.get(typeName) || [];
    this.handlers.set(typeName, [...existing, handler]);
  }
}

// Event Handler Pattern
export interface EventHandler<T extends DomainEvent> {
  handle(event: T): Promise<void>;
  canHandle(event: DomainEvent): boolean;
}

// Example: XP Handler for Quest Completion
export class QuestCompletionXPHandler implements EventHandler<QuestCompletedEvent> {
  constructor(
    private xpRepo: ExperiencePointsRepository,
    private eventBus: DomainEventBus
  ) {}

  async handle(event: QuestCompletedEvent): Promise<void> {
    const xpPoints = await this.xpRepo.getByUserId(event.userId);
    const xpAmount = this.calculateXPForQuest(event.questId, event.results);
    
    const xpEvents = xpPoints.earnXP(xpAmount, XPSource.QUEST_COMPLETION, event.questId.value);
    await this.xpRepo.save(xpPoints);
    
    // Propagate XP events
    await this.eventBus.publishAll(xpEvents);
  }

  canHandle(event: DomainEvent): boolean {
    return event instanceof QuestCompletedEvent;
  }

  private calculateXPForQuest(questId: QuestId, results: QuestResults): number {
    // Business logic: XP based on quest type and completion quality
    const baseXP = new Map([
      ['budget_setup', 100],
      ['financial_habits', 150], 
      ['project_creation', 200]
    ]);
    
    return baseXP.get(questId.value) || 50;
  }
}
```

### Event Bus vs Event Sourcing - Future Evolution

**For v2 Consideration**:
- **Event Sourcing**: Store all domain events as immutable log
- **CQRS**: Separate command and query responsibilities  
- **Sagas**: Long-running business processes
- **Projections**: Read-optimized views from event stream

**MVP Justification**: 
- Simple EventBus handles cross-aggregate communication
- Repository pattern abstracts persistence complexity
- Foundation allows future migration to Event Sourcing without breaking contracts

Cette modélisation DDD enrichie fournit une base solide pour l'implémentation TDD, avec des bounded contexts clairement séparés, des agrégats avec logique métier encapsulée, un système d'événements pour l'intégration entre contextes, et une roadmap claire pour l'évolution architecturale.