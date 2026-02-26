# Grill’d Relish Loyalty Program – Retention Stress Test

## 1. Business Problem

Grill’d’s Relish loyalty program incentivises repeat visits through milestone-based rewards:

- Visit 2 → Free Chips  
- Visit 5 → Free Drink  

Loyalty programs only generate value if customers continue progressing through milestones.

This project evaluates whether structural drop-off exists between early and mid-stage rewards, and whether friction themes observed in public feedback could materially impact milestone completion.

---

## 2. Why This Matters (Business Value)

If customers disengage before reaching higher-value milestones:

- Repeat visit frequency declines  
- Loyalty ROI weakens  
- Reward economics become inefficient  
- Mid-funnel attrition reduces lifetime value  

Understanding where and why customers drop off enables optimisation of milestone design.

---

## 3. Key Findings

Using a Monte Carlo simulation (10,000 customers):

- ~60% of customers return for Visit 2  
- ~18% reach Visit 5  
- ~40% structural drop-off exists between Visit 2 and Visit 5  

Sensitivity testing shows this drop window remains stable (~39–41%) under varying friction assumptions.

Public review analysis identified recurring loyalty-related friction themes:

- 45% reward-related mentions  
- 32% app-related mentions  

These signals were incorporated into retention stress testing.

---

## 4. Methodology

### Step 1 – Public Feedback Structuring
- Extracted review text from public sources
- Engineered keyword-based friction indicators
- Quantified loyalty-related issue rates

### Step 2 – Behavioural Simulation
- Built a Monte Carlo loyalty progression model
- Simulated Visit 1 → Visit 2 → Visit 5 progression
- Applied friction-adjusted retention multipliers

### Step 3 – Sensitivity Analysis
- Tested multiple friction intensity scenarios
- Evaluated milestone gap stability

---

## 5. Strategic Implication

The Visit 5 milestone may be structurally distant under compounded friction conditions.

Potential optimisation opportunities:

- Introduce intermediate micro-rewards  
- Test milestone compression (e.g., Visit 4 reward)  
- Reduce friction within loyalty mechanics  

Further validation would require internal transaction-level data.

---

## Project Structure
