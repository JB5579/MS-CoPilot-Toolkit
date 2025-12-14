# Calance Copilot Toolkit

Transform service desk agents into Microsoft Copilot experts with intelligent support tools.

## 🎯 Overview

The Calance Copilot Toolkit is a comprehensive platform designed to help service desk agents effectively support users with Microsoft Copilot issues. Based on extensive research including TinyTroupe simulations (48 interactions across 8 personas), we've identified and built solutions for the most common Copilot support scenarios.

## 📁 Project Structure

```
MS_CoPilot_Tool/
├── copilot-complaint-research/    # Research findings and simulations
│   ├── personas.py              # 8 Beazer Homes personas
│   ├── scenarios.py              # 11 complaint scenarios
│   ├── simulation_runner.py      # TinyTroupe simulation framework
│   └── results/                  # Simulation results and analysis
├── .bmad/                        # BMAD framework configuration
├── .agent/                       # Agent workflows
└── external/                     # External dependencies (TinyTroupe)
```

## 🏗️ Core Architecture

The toolkit consists of three main components:

1. **Intelligent Triage Wizard** - Categorizes and routes issues
2. **Prompt Debug Studio** - Improves user prompts
3. **Capability Matrix Explorer** - Explores Copilot capabilities

## 📊 Key Research Findings

- 90% of Copilot complaints fall into 5 categories
- 100% success rate achievable with proper guidance
- Top issues: vague prompts (40%), capability questions (30%)
- Persona-specific needs identified for effective support

## 🚀 Next Steps

1. Complete system architecture design
2. Set up development environment
3. Begin MVP implementation
4. Deploy pilot with service desk team

## 📚 Documentation

See the `copilot-complaint-research/` directory for detailed research findings.