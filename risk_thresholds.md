# Risk Thresholds for Student Dropout

## 1. Attendance
| Rule ID | Trigger        | Condition             | Risk  | Reason Code |
|---------|---------------|---------------------|-------|-------------|
| R1      | Low attendance | attendance_pct < 75% | High  | LOW_ATT    |

## 2. Academic Performance
| Rule ID | Trigger         | Condition                                        | Risk   | Reason Code |
|---------|----------------|-------------------------------------------------|--------|-------------|
| R2      | Falling Scores  | Last 3 test average decline > 10%              | Medium | SCORE_DROP |
| R3      | Multiple Attempts | Number of attempts in a subject >= 3         | High   | MULT_ATT   |

## 3. Fees / Financial
| Rule ID | Trigger      | Condition               | Risk  | Reason Code |
|---------|-------------|------------------------|-------|-------------|
| R4      | Fee Overdue | days_overdue > 30       | Medium | FEE_OVERDUE |

## 4. Combined Rule
| Rule ID | Trigger         | Condition                     | Risk  | Reason Code |
|---------|----------------|-------------------------------|-------|-------------|
| R5      | Combined Rule   | (R1 or R2) & R4               | High  | MULTI_FACTOR |

