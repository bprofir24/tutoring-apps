# Thermodynamics Practice Worksheet: Answer Key

Tutor copy. Temperatures converted with T(K) = T(°C) + 273.15.

## Question 1

η\_Carnot = 1 − T\_L/T\_H = 1 − 313.15/1173.15 = 0.733

Ẇ\_max = η × Q̇\_H = 0.733 × 120 = **88.0 kW**

## Question 2

Q̇\_L = 9000 kJ/h ÷ 3600 = 2.5 kW

Ẇ = Q̇\_L / COP = 2.5 / 2.5 = 1.0 kW = **1000 W**

(The temperatures are not needed. Check: Carnot COP = 277.15/28 ≈ 9.9 > 2.5, so the stated COP is possible.)

## Question 3

T₂s = T₁ (p₂/p₁)^((γ−1)/γ) = 293.15 × 5^0.2857 = 464.3 K

η\_C = (T₂s − T₁)/(T₂ − T₁) = (464.3 − 293.15)/(503.15 − 293.15) = 171.1/210 = **0.815 (81.5%)**

## Question 4

Maximum velocity occurs for isentropic expansion:

T₂ = T₁ (p₂/p₁)^0.2857 = 723.15 × (100/700)^0.2857 = 414.7 K

V₂ = √(2 cp (T₁ − T₂)) = √(2 × 1005 × 308.4) = **787 m/s**

## Question 5

Data: ηC = 0.88, ηT = 0.90, combustor pressure drop 4% of p₂.

**Compressor:** T₂s = 290 × 12^0.2857 = 589.8 K, so T₂ = 290 + (589.8 − 290)/0.88 = **630.7 K**

**Turbine:** p₃ = 0.96 p₂, so p₃/p₄ = 0.96 × 12 = 11.52

T₄s = 1400 × (1/11.52)^(0.3/1.3) = 796.5 K, so T₄ = 1400 − 0.90 × (1400 − 796.5) = **856.8 K**

**Specific work:**

- w\_C = 1005 × (630.7 − 290) = 342.4 kJ/kg
- w\_T = 1244 × (1400 − 856.8) = 675.7 kJ/kg
- w\_net = 675.7 − 342.4 = 333.3 kJ/kg

**Back work ratio:** r\_bw = w\_C / w\_T = 342.4/675.7 = **0.507**

**Thermal efficiency:** q\_in = cp,gas (T₃ − T₂) = 1244 × (1400 − 630.7) = 957.0 kJ/kg, so η\_th = 333.3/957.0 = **0.348 (34.8%)**

**Mass flow rate:** ṁ = Ẇ\_net / w\_net = 1500/333.3 = **4.50 kg/s**

(q\_in uses cp,gas for the combustor, matching the original exam’s approach. If your course uses cp,air there, η\_th changes slightly.)
