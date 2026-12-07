# conditional-probability
# Bayes' Theorem – Two Solved Problems

## 1. Project Overview

This assignment demonstrates the application of Bayes' Theorem to solve two real-world probability problems.

The problems are based on:
1. Diabetes prediction using medical screening test results.
2. Candidate qualification using company eligibility test results.

Bayes' Theorem helps calculate the probability of an event occurring based on new available evidence.

## 2. Objective

- Understand the concept of Bayes' Theorem.
- Identify events A and B in a given problem.
- Calculate prior probabilities.
- Calculate conditional probabilities (likelihoods).
- Find the total probability of the observed evidence.
- Apply Bayes' Theorem to calculate posterior probability.
- Express the final probability as a percentage.

## 3. Bayes' Theorem Formula

Bayes' Theorem is represented as:

**P(A | B) = [P(B | A) × P(A)] / P(B)**

Where:

- **P(A)** = Prior probability of event A.
- **P(B)** = Total probability of event B.
- **P(B | A)** = Probability of B occurring when A has occurred.
- **P(A | B)** = Probability of A occurring given that B has occurred.

### Total Probability Formula

**P(B) = P(B | A) × P(A) + P(B | not A) × P(not A)**

## 4. Question 1 – Diabetes Prediction

### Problem Description

A hospital conducts a diabetes screening test on 1,000 people.

- Total people tested = 1,000
- People with diabetes = 100
- People without diabetes = 900
- Diabetic people who tested positive = 90
- Non-diabetic people who tested positive = 90

### Events

- A = Person actually has diabetes.
- B = Person tested positive.

### Step 1: Prior Probability

P(A) = 100 / 1000 = 0.10

P(not A) = 900 / 1000 = 0.90

### Step 2: Likelihood

P(B | A) = 90 / 100 = 0.90

P(B | not A) = 90 / 900 = 0.10

### Step 3: Total Probability of Evidence

P(B) = (0.90 × 0.10) + (0.10 × 0.90)

P(B) = 0.09 + 0.09

P(B) = 0.18

### Step 4: Apply Bayes' Theorem

P(A | B) = (0.90 × 0.10) / 0.18

P(A | B) = 0.09 / 0.18

P(A | B) = 0.50

**Final Answer = 50.00%**

Therefore, the probability that a randomly selected person actually has diabetes, given a positive test result, is **50%**.

## 5. Question 2 – Candidate Qualification

### Problem Description

A company conducts an eligibility test for 500 candidates.

- Total candidates = 500
- Qualified candidates = 200
- Unqualified candidates = 300
- Qualified candidates who passed = 180
- Unqualified candidates who passed = 30

### Events

- A = Candidate is actually qualified.
- B = Candidate passed the test.

### Step 1: Prior Probability

P(A) = 200 / 500 = 0.40

P(not A) = 300 / 500 = 0.60

### Step 2: Likelihood

P(B | A) = 180 / 200 = 0.90

P(B | not A) = 30 / 300 = 0.10

### Step 3: Total Probability of Evidence

P(B) = (0.90 × 0.40) + (0.10 × 0.60)

P(B) = 0.36 + 0.06

P(B) = 0.42

### Step 4: Apply Bayes' Theorem

P(A | B) = (0.90 × 0.40) / 0.42

P(A | B) = 0.36 / 0.42

P(A | B) = 0.8571

**Final Answer = 85.71%**

Therefore, the probability that a randomly selected candidate is actually qualified, given that the candidate passed the test, is approximately **85.71%**.

## 6. Final Results

| Question | Required Probability | Final Result |
|---|---|---:|
| Question 1 | P(Diabetes \| Positive) | 50.00% |
| Question 2 | P(Qualified \| Passed) | 85.71% |

## 7. Concepts Used

1. Bayes' Theorem
2. Conditional Probability
3. Prior Probability
4. Likelihood
5. Total Probability
6. Posterior Probability
7. Percentage Conversion

## 8. Solution Methodology

The following steps were followed to solve both problems:

1. Read and understand the given problem.
2. Identify events A and B.
3. Calculate the prior probability of A and not A.
4. Calculate the likelihood of the evidence.
5. Calculate the total probability of the evidence.
6. Substitute the values into Bayes' Theorem.
7. Calculate the posterior probability.
8. Convert the result into a percentage.

## 9. Files Included

- **Bayes_Theorem_Two_Solved_Problems.docx** – Contains both questions, formulas, step-by-step calculations, and final answers.
- **README.md** – Contains the assignment overview, objectives, formulas, concepts, methodology, and results.

## 10. Conclusion

This assignment helped me understand the practical application of Bayes' Theorem in probability and statistics.

By solving the two problems, I learned how to calculate prior probabilities, likelihoods, total probabilities, and posterior probabilities. I also understood how new evidence changes the probability of an event.

Bayes' Theorem is useful in medical diagnosis, candidate selection, decision-making, risk analysis, and many other real-world applications.

**Assignment Status: Completed – 2 Problems Solved**
