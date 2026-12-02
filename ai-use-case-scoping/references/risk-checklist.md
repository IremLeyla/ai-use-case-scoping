# Risk checklist

Pick only the risks that apply to the use case. For each one you include, say why it matters here and how to check or reduce it.

## Data
- **Not enough data or wrong data:** The data needed does not exist, is too small, or measures something else than the real goal.
- **Labels you cannot trust:** e.g. "fraud" only includes cases someone found, so the model learns what inspectors look for, not what fraud looks like.
- **Leakage:** information from the future or from the answer itself sneaks into the input, so test results look better than reality.
- **Data quality:** missing values, different definitions across tools (e.g. ad platform vs. shop system count sales differently).

## Model and output
- **Hallucinations:** an LLM states facts, numbers or policies that are not true. Reduce with retrieval from trusted sources, code for calculations, and checks before output is used.
- **Confident but wrong:** the output looks finished, so people stop checking. Decide who reviews what.
- **Drift:** behaviour or data changes over time (seasons, new products, new customers), and results get worse unnoticed.
- **Bias and fairness:** the system treats groups of people differently, especially in hiring, credit, pricing or access decisions.

## People and process
- **Nobody owns it:** no one is responsible for results, updates and errors after launch.
- **Adoption:** the team does not trust or use it, or works around it. Involve users early and keep the first version simple.
- **Wrong incentives:** the metric can be gamed or improves while the real goal gets worse.

## Legal and security (EU context)
- **Personal data (GDPR):** names, emails, health, HR or customer data. Check legal basis, data minimisation, where data is processed, and whether the AI provider stores or trains on it.
- **EU AI Act:** some uses count as high-risk, e.g. AI in hiring and employee management, credit scoring, education, or access to essential services. These need extra documentation, human oversight and risk management. Systems that interact with people (chatbots) must make clear that it is an AI.
- **Confidential data and access rights:** an assistant must not show information to people who are not allowed to see it.
- **Actions with consequences:** an agent that sends emails, changes data or spends money needs limits and approval steps.

This checklist gives orientation, not legal advice. For high-risk or legally sensitive cases, recommend involving the data protection officer or legal team.
