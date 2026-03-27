---
name: financial-domain-patterns
description: Financial calculation patterns for NambaCash — SIP, PF, tax (old/new regime), net worth, and financial health score
---

# Financial Domain Patterns

## When to Use
- Implementing any financial calculation (SIP, PF, tax, net worth)
- Designing the insights/recommendation engine
- Writing financial UseCase logic
- Reviewing financial calculation code for correctness

## Golden Rules

1. **All values in paise (int)** — Never double for money
2. **100% unit test coverage** on all calculation functions
3. **Pure functions** — Financial calculators take inputs, return outputs, no side effects
4. **Named parameters** — All financial function params must be named for clarity
5. **Basis points for rates** — Store interest rates as `int` bps (875 = 8.75%)

## Net Worth Calculation

```dart
class NetWorthCalculator {
  /// Calculates net worth in paise
  static NetWorth calculate({
    required List<Asset> assets,
    required List<Liability> liabilities,
  }) {
    final totalAssets = assets.fold(0, (sum, a) => sum + a.currentValuePaise);
    final totalLiabilities = liabilities.fold(0, (sum, l) => sum + l.outstandingPaise);
    return NetWorth(
      totalAssetsPaise: totalAssets,
      totalLiabilitiesPaise: totalLiabilities,
      netPaise: totalAssets - totalLiabilities,
    );
  }
}
```

## PF (Provident Fund) Calculation

```dart
class PFCalculator {
  /// Employee PF contribution = 12% of basic salary
  static int employeeContributionPaise({required int basicSalaryPaise}) =>
    (basicSalaryPaise * 12) ~/ 100;

  /// Employer PF contribution = 12% of basic (3.67% to EPF, rest to EPS)
  static int employerEpfContributionPaise({required int basicSalaryPaise}) =>
    (basicSalaryPaise * 367) ~/ 10000; // 3.67%

  /// Project PF corpus at retirement
  static int projectedCorpusPaise({
    required int currentBalancePaise,
    required int monthlyContributionPaise,
    required int yearsToRetirement,
    int annualReturnBps = 800, // 8% default EPF rate
  }) {
    final monthlyRate = annualReturnBps / 120000.0; // bps / 12 months / 10000
    final months = yearsToRetirement * 12;
    final compounded = (currentBalancePaise * pow(1 + monthlyRate, months)).round();
    final contributions = (monthlyContributionPaise *
      ((pow(1 + monthlyRate, months) - 1) / monthlyRate)).round();
    return compounded + contributions;
  }
}
```

## SIP (Systematic Investment Plan) Calculation

```dart
class SIPCalculator {
  /// Future value of SIP using compound interest
  static int projectedValuePaise({
    required int monthlyAmountPaise,
    required int months,
    required int annualReturnBps, // e.g., 1200 = 12%
  }) {
    if (monthlyAmountPaise <= 0 || months <= 0) return 0;
    final r = annualReturnBps / 120000.0; // monthly rate
    return (monthlyAmountPaise * ((pow(1 + r, months) - 1) / r) * (1 + r)).round();
  }

  /// Amount invested (no returns)
  static int totalInvestedPaise({
    required int monthlyAmountPaise,
    required int months,
  }) => monthlyAmountPaise * months;

  /// Returns earned
  static int returnsPaise({
    required int monthlyAmountPaise,
    required int months,
    required int annualReturnBps,
  }) =>
    projectedValuePaise(monthlyAmountPaise: monthlyAmountPaise, months: months, annualReturnBps: annualReturnBps) -
    totalInvestedPaise(monthlyAmountPaise: monthlyAmountPaise, months: months);
}
```

## Tax Calculation (India FY 2024-25)

```dart
class TaxCalculator {
  /// New tax regime slabs (FY 2024-25)
  static int newRegimeTaxPaise({required int grossIncomePaise}) {
    const standardDeductionPaise = 7500000; // ₹75,000
    final taxableIncomePaise = max(0, grossIncomePaise - standardDeductionPaise);
    return _applyNewRegimeSlabs(taxableIncomePaise);
  }

  static int _applyNewRegimeSlabs(int incomePaise) {
    // Slabs in paise: 0-3L=0%, 3-7L=5%, 7-10L=10%, 10-12L=15%, 12-15L=20%, >15L=30%
    const slabs = [
      (300000 * 100, 0),    // 0% up to ₹3L
      (700000 * 100, 500),  // 5% bps = 5%
      (1000000 * 100, 1000),
      (1200000 * 100, 1500),
      (1500000 * 100, 2000),
    ];
    int tax = 0;
    int remaining = incomePaise;
    int prevSlabPaise = 0;

    for (final (slabPaise, rateBps) in slabs) {
      if (remaining <= 0) break;
      final taxable = min(remaining, slabPaise - prevSlabPaise);
      tax += (taxable * rateBps) ~/ 10000;
      remaining -= taxable;
      prevSlabPaise = slabPaise;
    }
    if (remaining > 0) tax += (remaining * 3000) ~/ 10000; // 30%

    // Section 87A rebate: zero tax if income ≤ ₹7L
    if (incomePaise <= 700000 * 100) return 0;

    // Add 4% health and education cess
    return (tax * 104) ~/ 100;
  }

  /// Old tax regime (simplified)
  static int oldRegimeTaxPaise({
    required int grossIncomePaise,
    required int deductionsPaise, // 80C, 80D, HRA, etc.
  }) {
    const standardDeductionPaise = 5000000; // ₹50,000
    final taxableIncomePaise = max(0,
      grossIncomePaise - standardDeductionPaise - deductionsPaise);
    return _applyOldRegimeSlabs(taxableIncomePaise);
  }

  static int _applyOldRegimeSlabs(int incomePaise) {
    // 0-2.5L=0%, 2.5-5L=5%, 5-10L=20%, >10L=30%
    int tax = 0;
    if (incomePaise > 250000 * 100)
      tax += min(incomePaise - 250000 * 100, 250000 * 100) * 5 ~/ 100;
    if (incomePaise > 500000 * 100)
      tax += min(incomePaise - 500000 * 100, 500000 * 100) * 20 ~/ 100;
    if (incomePaise > 1000000 * 100)
      tax += (incomePaise - 1000000 * 100) * 30 ~/ 100;

    // Section 87A rebate: ≤ ₹5L income
    if (incomePaise <= 500000 * 100) return 0;
    return (tax * 104) ~/ 100; // 4% cess
  }
}
```

## Financial Health Score (0–100)

```dart
class FinancialHealthScorer {
  static int calculate({
    required int monthlyIncomePaise,
    required int monthlyExpensesPaise,
    required int totalAssetsPaise,
    required int totalLiabilitiesPaise,
    required int emergencyFundPaise,
  }) {
    int score = 0;

    // 1. Savings rate (30 pts): target ≥ 30%
    final savingsRateBps = monthlyIncomePaise > 0
      ? ((monthlyIncomePaise - monthlyExpensesPaise) * 10000) ~/ monthlyIncomePaise
      : 0;
    score += (savingsRateBps * 30 ~/ 3000).clamp(0, 30);

    // 2. Debt-to-income ratio (25 pts): target < 40%
    final dtiMonthly = monthlyIncomePaise > 0
      ? (totalLiabilitiesPaise * 100) ~/ (monthlyIncomePaise * 12)
      : 100;
    score += (25 - (dtiMonthly * 25 ~/ 40)).clamp(0, 25);

    // 3. Emergency fund (25 pts): target ≥ 6 months expenses
    final emergencyMonths = monthlyExpensesPaise > 0
      ? emergencyFundPaise ~/ monthlyExpensesPaise
      : 0;
    score += (emergencyMonths * 25 ~/ 6).clamp(0, 25);

    // 4. Net worth positive (20 pts)
    if (totalAssetsPaise > totalLiabilitiesPaise) score += 20;
    else if (totalAssetsPaise > 0) score += 10;

    return score.clamp(0, 100);
  }
}
```

## Insights Engine Rules

```dart
enum InsightType { alert, suggestion, achievement }
enum InsightPriority { critical, high, medium, low }

// Rule-based insights — evaluate in priority order
List<Insight> generateInsights(FinancialSnapshot snapshot) => [
  if (snapshot.savingsRateBps < 1000) // < 10%
    Insight(
      type: InsightType.alert,
      priority: InsightPriority.critical,
      titleKey: 'low_savings_alert',
      bodyKey: 'low_savings_body',
      metadataJson: {'currentRateBps': snapshot.savingsRateBps},
    ),
  if (snapshot.emergencyFundMonths < 3)
    Insight(
      type: InsightType.alert,
      priority: InsightPriority.high,
      titleKey: 'low_emergency_fund',
      metadataJson: {'monthsCovered': snapshot.emergencyFundMonths},
    ),
  if (snapshot.pfContributionBps < 1200) // < 12%
    Insight(
      type: InsightType.suggestion,
      priority: InsightPriority.medium,
      titleKey: 'increase_pf',
    ),
];
```
