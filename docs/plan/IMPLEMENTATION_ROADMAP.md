# Implementation Roadmap - Fourmi Mobile App
## TDD + DDD Development Plan

### Strategic Overview

**Mission** : Transformer l'application existante vers une architecture DDD robuste avec système de quêtes éducatives, implémentée via TDD strict.

**Durée estimée** : 12-16 semaines
**Équipe recommandée** : 2-3 développeurs + 1 designer UX/UI
**Approche** : Incrémentale avec validation utilisateur à chaque phase

## Phase 1: Foundation & Strategic Design
**Durée** : 2-3 semaines
**Objectif** : Établir les bases solides DDD et TDD

### Week 1-2: Domain Modeling & Test Infrastructure

#### 🎯 Livrables Semaine 1
```ascii
LUNDI-MARDI: Event Storming Workshop
├── 4 Bounded Contexts validés (ajout Educational Content)
├── Ubiquitous Language défini  
├── Domain Events mappés
└── Context Map finalisé

MERCREDI: Analytics & Monitoring Setup
├── PostHog configuration et integration
├── Analytics event schema définition
├── Privacy compliance setup (GDPR)
└── User consent management

JEUDI: Test Infrastructure Setup
├── Vitest configuration complète
├── Test utilities et builders
├── CI/CD pipeline avec tests
└── Coverage thresholds établis

VENDREDI: Domain Layer Foundation
├── Base classes (Aggregate, ValueObject, DomainEvent)
├── Domain exceptions structure
├── Repository interfaces définies
├── EventBus simple implementation
└── Premier test unitaire (exemple)
```

#### 🎯 Livrables Semaine 2-3
```ascii
SEMAINE 2: Core Value Objects & Application Services
├── MoneyAmount avec Currency support et tests complets
├── QuestId, UserId, ProjectId, XPPoints value objects
├── RewardService et EducationalContentService (Application Layer)
├── Use Cases pattern avec dependency injection
└── Repository interfaces définies

SEMAINE 3: Architecture Validation
├── Proof of Concept: Quest Aggregate (TDD)
├── Integration avec Convex (spike)
├── Mobile UI mockups validation
└── Technical debt assessment
```

### 📊 Success Criteria Phase 1
- [ ] 100% tests unitaires domain layer passent
- [ ] Event Storming validé par équipe produit  
- [ ] Architecture decisions documentées
- [ ] PostHog analytics complètement configuré
- [ ] Privacy compliance et user consent opérationnels
- [ ] Spike technique Convex integration réussi
- [ ] Mobile mockups approuvés par UX

### 🎯 Risk Mitigation
**Risque** : Complexité DDD trop élevée pour équipe
**Mitigation** : Formation DDD, pair programming, documentation extensive

**Risque** : Integration Convex complexe  
**Mitigation** : Spike technique early, adapter patterns DDD si nécessaire

### 🔍 PostHog Analytics Implementation Details

#### Phase 1 Setup Requirements
```typescript
// PostHog Configuration
export const posthogConfig = {
  apiKey: process.env.EXPO_PUBLIC_POSTHOG_KEY,
  host: 'https://eu.posthog.com', // GDPR compliance
  options: {
    enableSessionReplay: false,    // Privacy-first
    enableAutoCapture: false,      // Manual events only
    enablePersonProfiles: true,    // User journey tracking
  }
};

// Analytics Service Interface
export interface AnalyticsService {
  // User journey events
  trackQuestStarted(questId: string, userLevel: string): void;
  trackStepCompleted(questId: string, stepId: string, completionTimeMs: number, method: 'form' | 'voice'): void;
  trackQuestCompleted(questId: string, totalTimeMs: number, experienceGained: number): void;
  
  // Financial events (privacy-safe)
  trackProfileUpdated(fieldType: string, validationMethod: 'ai' | 'manual'): void;
  trackCalculationPerformed(calculationType: string, resultRange: string): void;
  
  // AI interaction events
  trackAISuggestionAccepted(suggestionType: string, contextScreen: string): void;
  trackAIValidationCorrected(fieldType: string, confidenceScore: number): void;
  
  // User consent and privacy
  setUserConsent(hasConsent: boolean): void;
  identifyUser(userId: string, properties: UserProperties): void;
}
```

#### Privacy-First Implementation
```typescript
// Data Sanitization for Financial Privacy
export class PrivacyAwareAnalytics {
  static sanitizeAmount(amount: number): string {
    if (amount < 1000) return 'under_1k';
    if (amount < 5000) return '1k_to_5k';
    if (amount < 10000) return '5k_to_10k';
    return 'over_10k';
  }

  static sanitizeUserProperties(profile: FinancialProfile): UserProperties {
    return {
      user_level: profile.getLevel(),
      has_positive_balance: profile.hasPositiveBalance(),
      debt_to_income_range: this.sanitizeRatio(profile.getDebtToIncomeRatio()),
      completed_quests_count: profile.getCompletedQuestsCount(),
      // NO sensitive financial data
    };
  }
}
```

#### Event Schema Documentation
- All events prefixed with `fourmi_` for namespace isolation
- Required fields: `user_id`, `timestamp`, `session_id`, `app_version`
- Privacy: No actual financial amounts, use ranges/percentages only
- GDPR: User can request data export/deletion via PostHog API

## Phase 2: Domain Implementation (Core Aggregates)
**Durée** : 3-4 semaines  
**Objectif** : Implémenter les 3 agrégats principaux avec TDD

### Week 3-4: User Progression Context

#### 🔄 Red-Green-Refactor Cycle Example
```typescript
// RED: Test qui échoue
describe('Quest Aggregate', () => {
  it('should not be startable by user without prerequisites', () => {
    const quest = QuestTestBuilder.create()
      .withPrerequisites(new QuestId('basic-quest'))
      .build();
    
    const user = new UserId('user-123');
    const completedQuests: QuestId[] = [];
    
    expect(quest.canBeStartedBy(user, completedQuests)).toBe(false);
  });
});

// GREEN: Implementation minimale
export class Quest {
  canBeStartedBy(user: UserId, completedQuests: QuestId[]): boolean {
    return this.prerequisites.every(prereq => 
      completedQuests.some(completed => completed.equals(prereq))
    );
  }
}

// REFACTOR: Business rules plus sophistiquées
```

#### 🎯 Sprint Goals Week 3-4
```ascii
SPRINT 1 (Week 3): Quest Aggregate
├── Business rules: prerequisites, validation
├── Domain logic sans events complexes
├── Integration tests avec mock repository
└── 90%+ coverage tests unitaires

SPRINT 2 (Week 4): UserProgression Aggregate  
├── XP management (Value Object pattern)
├── Feature unlocking business rules
├── Use Cases orchestration (CompleteQuestUseCase)
└── Direct service communication
```

### Week 5-6: Financial Data Context

#### 🎯 Sprint Goals Week 5-6
```ascii
SPRINT 3 (Week 5): FinancialProfile Aggregate
├── Budget calculations (balance, DTI ratio)
├── Data validation business rules
├── Consistency checks et health score
└── Integration tests avec données réelles

SPRINT 4 (Week 6): Application Services Setup
├── RewardService avec XP calculation logic
├── EducationalContentService indépendant  
├── Use Cases implementation (Complete/Start Quest)
└── Dependency injection container setup
```

### 📊 Success Criteria Phase 2
- [ ] 3 agrégats core implémentés avec >90% coverage
- [ ] Business rules documentées et testées
- [ ] Use Cases orchestration fonctionnelle 
- [ ] Application services opérationnels
- [ ] Integration tests passent sur environnement test
- [ ] Performance: <100ms pour calculs financiers

## Phase 3: Infrastructure Adapters
**Durée** : 2-3 semaines
**Objectif** : Adapter Convex pour architecture DDD

### Week 7-8: Convex Integration

#### 🏗️ Repository Pattern Implementation
```typescript
// Interface (Domain Layer)
export interface QuestRepository {
  getById(id: QuestId): Promise<Quest>;
  save(quest: Quest): Promise<void>;
  getAvailableFor(userId: UserId): Promise<Quest[]>;
}

// Implementation (Infrastructure Layer)  
export class QuestConvexRepository implements QuestRepository {
  constructor(private ctx: ConvexContext) {}

  async save(quest: Quest): Promise<void> {
    const snapshot = quest.toSnapshot();
    const events = quest.getUncommittedEvents();
    
    // Transactional: save aggregate + publish events
    await this.ctx.db.insert('quests', snapshot);
    await this.publishEvents(events);
    quest.markEventsAsCommitted();
  }
}
```

#### 🎯 Sprint Goals Week 7-8
```ascii
SPRINT 5 (Week 7): Repository Implementations
├── Quest, UserProgression, FinancialProfile repositories
├── Convex integration sans Event Store complexe
├── Transaction management patterns
└── Integration tests repository layer

SPRINT 6 (Week 8): Use Cases Integration
├── Use Cases complete implementation (StartQuest, CompleteQuest)
├── Service integration (Reward + Educational Content)
├── Dependencies injection container finalisé  
└── Anti-corruption layer design
```

### Week 9: Simplified Persistence & Queries

#### 🎯 Convex Tables Design (Simplified)
```ascii
CONVEX TABLES (MVP):
├── quests: { id, type, status, steps, metadata }
├── user_progressions: { userId, activeQuest, completedQuests, xpPoints, level }
├── financial_profiles: { userId, income, expenses, loans, calculatedBalance }
├── pending_facts: { id, userId, source, data, status, confidence }
└── projects: { id, userId, type, parameters, calculations, status }
```

### 📊 Success Criteria Phase 3
- [ ] Repositories implementés avec tests d'intégration
- [ ] Use Cases orchestration complète
- [ ] Services integration fonctionnelle
- [ ] Performance: <200ms pour requêtes complexes
- [ ] Zero data loss avec Convex transactions

## Phase 4: Application Layer & Use Cases  
**Durée** : 2-3 semaines
**Objectif** : Orchestration business flows

### Week 10-11: Use Cases Implementation

#### 🎯 Use Case Example: Complete Quest Flow (Simplified)
```typescript
// Application Layer - Use Case
export class CompleteQuestUseCase {
  constructor(
    private questRepo: QuestRepository,
    private progressionRepo: UserProgressionRepository,
    private rewardService: RewardService,
    private analytics: AnalyticsService
  ) {}

  async execute(questId: QuestId, userId: UserId, results: QuestResults): Promise<void> {
    // 1. Load aggregates
    const quest = await this.questRepo.getById(questId);
    const progression = await this.progressionRepo.getByUserId(userId);
    
    // 2. Business validation
    if (!quest.canBeCompletedBy(userId)) {
      throw new DomainError('Quest cannot be completed');
    }
    
    // 3. Domain business logic
    quest.complete(results);
    progression.completeQuest(questId, results);
    
    // 4. Cross-context orchestration (direct calls)
    const xpGained = this.rewardService.calculateXPForQuest(quest.getType());
    progression.addExperiencePoints(XPPoints.create(xpGained));
    
    // 5. Persist changes
    await this.questRepo.save(quest);
    await this.progressionRepo.save(progression);
    
    // 6. Analytics (no domain events needed)
    this.analytics.trackQuestCompleted(questId.value, xpGained);
  }
}
```

#### 🎯 Sprint Goals Week 10-11
```ascii
SPRINT 7 (Week 10): Core Use Cases
├── StartQuest, CompleteStep, CompleteQuest
├── UpdateFinancialData, ValidatePendingFacts
├── CreateProject, CalculateProject
└── Error handling et validation

SPRINT 8 (Week 11): Advanced Use Cases  
├── QuestRecommendation based on profile
├── AutomaticProgressionUnlock workflows
├── Cross-aggregate sagas (complex flows)
└── Performance optimization
```

### 📊 Success Criteria Phase 4
- [ ] Use cases couvrent 100% des workflows métier
- [ ] Error handling robuste avec domain exceptions
- [ ] Saga patterns pour flows complexes
- [ ] Integration tests E2E passent
- [ ] Monitoring et observabilité en place

## Phase 5: Mobile Interface Implementation
**Durée** : 3-4 semaines  
**Objectif** : Interface mobile avec système de quêtes

### Week 12-13: Core Mobile UI

#### 🎯 Component Architecture
```ascii
PRESENTATION LAYER:
├── pages/
│   ├── QuestPage.tsx (écran principal dynamique)
│   ├── ProfilePage.tsx (données éditables)
│   ├── QuestsListPage.tsx (progression)  
│   └── AnalysisPage.tsx (résultats IA)
├── components/
│   ├── quest/
│   │   ├── QuestStep.tsx
│   │   ├── ProgressBar.tsx
│   │   └── RewardBadge.tsx
│   ├── overlays/
│   │   ├── ChatOverlay.tsx
│   │   └── ProfileSummary.tsx
│   └── forms/
│       ├── FinancialDataForm.tsx
│       └── VoiceInput.tsx
└── hooks/
    ├── useQuest.ts (connect to application layer)
    ├── useProgression.ts  
    └── useFinancialData.ts
```

#### 🎯 Sprint Goals Week 12-13
```ascii
SPRINT 9 (Week 12): Base Components & Navigation
├── Tab navigation avec états adaptatifs  
├── Quest interface (form + chat hybrid)
├── Overlay system (chat + profile summary)
└── Responsive design mobile-first

SPRINT 10 (Week 13): Interactive Features
├── Voice input avec transcription
├── Real-time progression updates
├── Gamification UI (badges, XP, levels)
└── Error states et offline handling
```

### Week 14-15: Advanced Mobile Features

#### 🎯 Sprint Goals Week 14-15  
```ascii
SPRINT 11 (Week 14): IA Integration UI
├── Chat interface avec Convex agents
├── Pending facts validation workflow
├── Real-time financial calculations display
└── Project creation et comparison UI

SPRINT 12 (Week 15): Polish & Performance
├── Animations et micro-interactions
├── Performance optimization (lazy loading)
├── Accessibility compliance (A11y)
└── Cross-platform testing (iOS/Android)
```

### 📊 Success Criteria Phase 5
- [ ] Interface mobile complète et responsive
- [ ] Voice input fonctionnel sur mobile
- [ ] Chat IA intégré et contextuel  
- [ ] Performance: <2s load time, <100ms interactions
- [ ] User testing validé (>80% satisfaction)

## Phase 6: Integration & Launch Preparation
**Durée** : 2 semaines
**Objectif** : Tests complets et déploiement

### Week 16: End-to-End Validation

#### 🎯 Final Integration
```ascii
TESTS E2E COMPLETS:
├── User journey: nouveau utilisateur → quest complétée
├── Data consistency: financial data → project creation  
├── Performance: load testing avec 1000+ users
└── Security: authentication flows et data protection

DEPLOYMENT PREPARATION:
├── Production Convex deployment configuration
├── Monitoring et alerting setup (Sentry, Analytics)
├── Feature flags pour rollout progressif
└── Rollback procedures documentation
```

#### 🎯 Sprint Goals Week 16
```ascii
SPRINT 13 (Week 16): Launch Readiness
├── E2E test suite complète (>95% success rate)
├── Performance benchmarks validés  
├── Security audit passed
├── Documentation utilisateur et développeur
└── Support procedures établies
```

### 📊 Success Criteria Phase 6
- [ ] Zero bugs critiques en production
- [ ] Performance SLA respectés (99.5% uptime)
- [ ] User onboarding <3 minutes (TTFP)
- [ ] Support team formée
- [ ] Analytics et monitoring opérationnels

## Resource Planning & Dependencies

### 👥 Équipe Recommandée

**Lead Developer DDD** (40h/semaine)
- Domain modeling et architecture decisions
- Code reviews et mentoring équipe
- Integration complexe Convex ↔ DDD

**Mobile Developer React** (40h/semaine) 
- Interface mobile et responsive design
- Integration avec backend via hooks
- Performance optimization mobile

**Fullstack Developer** (30h/semaine, à partir Phase 3)
- Infrastructure et deployment
- Testing automation et CI/CD
- Support développement backend

**UX/UI Designer** (20h/semaine, concentré Phase 5)
- Mobile interface design
- User journey optimization  
- Accessibility et usability testing

### 📅 Critical Path & Dependencies

```ascii
DEPENDENCIES CRITIQUES:
Phase 1 → Phase 2: Domain model validé
Phase 2 → Phase 3: Aggregates stables  
Phase 3 → Phase 4: Repositories fonctionnels
Phase 4 → Phase 5: Use cases implémentés
Phase 5 → Phase 6: Interface complète

RISQUES PLANNING:
├── Phase 2 (+1 semaine si complexité domain élevée)
├── Phase 3 (+2 semaines si adaptation Convex complexe)
├── Phase 5 (+1 semaine si perf mobile insuffisantes)
└── Phase 6 (buffer 1 semaine pour bugs critiques)
```

### 🎯 Definition of Done - Global

**Chaque phase doit satisfaire** :
1. **Fonctionnel** : Features implémentées selon specs
2. **Qualité** : Tests passent (unit + integration + E2E)
3. **Performance** : SLA respectés sur environnement test
4. **Documentation** : Code documenté, ADRs à jour
5. **Review** : Code review passé, architecture validée
6. **UX** : User testing validé (si applicable)

### 📊 Success Metrics - Post-Launch

**Adoption (1 mois)** :
- 70%+ nouveaux utilisateurs finissent première quête
- 40%+ passent à deuxième quête  
- <5% taux d'abandon en cours de quête

**Engagement (3 mois)** :
- 60%+ retention à 1 semaine
- 30%+ utilisateurs actifs mensuels
- 8-12% conversion freemium

**Technique (ongoing)** :
- 99.5%+ uptime production
- <2s TTFP (Time to First Profile)
- <100ms response time interactions

Cette roadmap offre une approche structurée et validée pour transformer Fourmi vers une architecture DDD moderne avec un système de quêtes engageant.