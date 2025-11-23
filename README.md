# EVM Calculator

> Complete Earned Value Management metrics calculator with forecasting

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://reactjs.org/)

## 🎯 Overview

Finally, **EVM calculations you can understand**. This calculator computes all 8 standard Earned Value Management metrics with clear explanations and project forecasts.

### ✨ Key Features

- **Complete EVM Suite** - All 8 metrics: CV, SV, CPI, SPI, EAC, ETC, VAC, TCPI
- **PMI-Compliant Formulas** - Industry-standard calculations per PMBOK Guide
- **Clear Interpretations** - Plain English explanations of each metric
- **Project Forecasting** - Automatic calculation of final cost and completion estimates
- **Status Indicators** - Health assessment (Healthy/Warning/Critical)
- **Export Reports** - Download comprehensive EVM analysis
- **Privacy First** - All calculations client-side

## 🚀 Live Demo

**Try it now:** [EVM Calculator](https://github.com/Erickuby/portfolio-evm-calculator)

## 📊 EVM Metrics Explained

### Input Values

1. **PV (Planned Value)** - Budget for work scheduled to be completed
2. **EV (Earned Value)** - Budget for work actually completed
3. **AC (Actual Cost)** - Actual cost of work completed
4. **BAC (Budget at Completion)** - Total project budget

### Calculated Metrics

#### Variance Metrics

**Cost Variance (CV)**
```
CV = EV - AC
```
- Positive = Under budget ✅
- Negative = Over budget ❌

**Schedule Variance (SV)**
```
SV = EV - PV
```
- Positive = Ahead of schedule ✅
- Negative = Behind schedule ❌

#### Performance Indices

**Cost Performance Index (CPI)**
```
CPI = EV / AC
```
- CPI > 1.0 = Cost efficient ✅
- CPI < 1.0 = Cost inefficient ❌
- Example: CPI of 1.20 = Getting $1.20 value per $1 spent

**Schedule Performance Index (SPI)**
```
SPI = EV / PV
```
- SPI > 1.0 = Schedule efficient ✅
- SPI < 1.0 = Schedule inefficient ❌

#### Forecasting Metrics

**Estimate at Completion (EAC)**
```
EAC = BAC / CPI
```
- Projected total cost at project completion

**Estimate to Complete (ETC)**
```
ETC = EAC - AC
```
- Projected remaining cost

**Variance at Completion (VAC)**
```
VAC = BAC - EAC
```
- Projected final budget variance
- Positive = Under budget at completion ✅
- Negative = Over budget at completion ❌

**To-Complete Performance Index (TCPI)**
```
TCPI = (BAC - EV) / (BAC - AC)
```
- Required CPI for remaining work to meet budget
- TCPI > 1.1 = Challenging, consider budget revision ⚠️

## 💻 Installation

```bash
# Clone the repository
git clone https://github.com/Erickuby/portfolio-evm-calculator.git
cd portfolio-evm-calculator

# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 🔧 Usage

### Basic Example

```tsx
import { EVMCalculator } from './EVMCalculator';

function App() {
  return (
    <div>
      <h1>Project Performance Tracking</h1>
      <EVMCalculator />
    </div>
  );
}
```

### Sample Scenarios

**Healthy Project**
- PV: $250,000
- EV: $240,000
- AC: $230,000
- BAC: $500,000
- Result: CPI = 1.04, SPI = 0.96 ✅ Healthy

**Warning Project**
- PV: $250,000
- EV: $200,000
- AC: $220,000
- BAC: $500,000
- Result: CPI = 0.91, SPI = 0.80 ⚠️ Warning

**Critical Project**
- PV: $250,000
- EV: $180,000
- AC: $240,000
- BAC: $500,000
- Result: CPI = 0.75, SPI = 0.72 🚨 Critical

## 🎓 When to Use

### ✅ Use EVM When:
- Managing projects with defined budgets and schedules
- Need to report project health to executives
- Required for compliance (many government contracts)
- Want data-driven performance tracking
- Comparing multiple projects objectively

### ❌ Don't Use When:
- Project lacks baseline schedule
- No budget tracking exists
- Work packets aren't measurable
- Project is too small (< 1 month)

## 🛠️ Tech Stack

- **React** - UI framework
- **TypeScript** - Type safety
- **Framer Motion** - Animations
- **Lucide React** - Icons

## 📚 Resources

- [PMBOK Guide - Earned Value Management](https://www.pmi.org/learning/library/earned-value-management-systems-analysis-8026)
- [EVM Wikipedia](https://en.wikipedia.org/wiki/Earned_value_management)
- [Practice Standard for EVM](https://www.pmi.org/pmbok-guide-standards/practice-guides/evm)

## 📄 License

MIT License - Free for personal and commercial use.

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).

## 🔗 Related Tools

Part of the **Portfolio Intelligence** suite:

- [Monte Carlo Simulator](https://github.com/Erickuby/portfolio-monte-carlo) - Probabilistic estimation
- [Budget Burn Rate Analyzer](https://github.com/Erickuby/portfolio-burn-rate) - Budget tracking
- [Risk Prioritization Matrix](https://github.com/Erickuby/portfolio-risk-matrix) - Risk scoring
- [Three-Point PERT Estimator](https://github.com/Erickuby/portfolio-pert-estimator) - Batch estimation

## ⭐ Show Your Support

Star this repo if EVM made sense for the first time!

---

**Built with ❤️ for Project Managers by [@Erickuby](https://github.com/Erickuby)**
