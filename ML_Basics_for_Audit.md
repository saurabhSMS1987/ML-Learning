# Machine Learning Basics for Audit

## What is machine learning?

Machine learning (ML) is a way of getting a computer to find patterns in data and use them to make predictions or decisions, without a person writing every rule by hand.

Traditional software follows rules you write:

> If invoice amount > $10,000 and posted on a Sunday, flag it.

Machine learning works the other way around. You give the computer many examples of past data, along with the outcome for each one, and it learns the rules itself:

> Here are 50,000 past journal entries. 300 were later found to be errors or fraud. Learn what those 300 have in common.

Think of it like training a new audit assistant by showing them hundreds of past cases and their results, until they can spot the warning signs on their own.

## The three main types

| Type | Simple idea | Audit example |
|---|---|---|
| **Supervised learning** | Learn from labelled examples (known answers) | Predict which journal entries are likely misstatements, using past entries marked as errors or clean |
| **Unsupervised learning** | Find groups or outliers with no labels | Cluster transactions and highlight the ones that look unlike anything else |
| **Reinforcement learning** | Learn by trial and reward | Rarely used in audit; mostly seen in games and robotics |

## Key terms in one line each

- **Model:** the learned pattern, stored as a formula or set of rules.
- **Training data:** the historical examples the model learns from.
- **Features:** the inputs the model looks at, such as amount, posting time, user ID, or account type.
- **Label:** the known answer in training data, such as "error" or "no error."
- **Prediction:** the model's output for new data it has not seen.
- **Overfitting:** the model memorises the training data, including its noise, and fails on new data. Always test on data it did not train on.
- **Underfitting:** the model is too simple to capture the real pattern, so it performs poorly on both training data and new data.

## Overfitting vs underfitting

Good models sit between these two extremes.

| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| **Analogy** | A student who skims the textbook and guesses | A student who understands the principles | A student who memorises last year's exam answers |
| **Training performance** | Poor | Good | Excellent |
| **New data performance** | Poor | Good | Poor |
| **Typical cause** | Model too simple, too few features, or too little training | Right model complexity and enough representative data | Model too complex, too many features, or too little data |
| **Audit example** | A rule that flags only entries over $1 million misses most fraud, which happens in smaller amounts | Flags entries using period-end timing, manual posting, and unusual user combinations | Flags entries matching the exact users, amounts, and dates of last year's known errors, so it misses new schemes |

**How to detect it:** compare performance on training data with performance on a separate test set. Poor results on both suggest underfitting. Strong results on training data but weak results on the test set suggest overfitting.

**How to reduce it:**
- *Underfitting:* use a more capable model, add relevant features, or train longer.
- *Overfitting:* gather more representative data, simplify the model, remove irrelevant features, or stop training earlier.

**Why it matters in audit:** an underfitted model gives false comfort by missing real risks, and an overfitted model may look accurate in testing but fail on next year's engagement. Either way, the auditor's evidence is weaker, so the model's test results should be validated on separate, recent data before the auditor relies on them.

## Real-life examples in financial statement audit

**1. Journal entry testing (fraud risk)**
Auditors must test manual journal entries for management override of controls (ISA 240 / AS 2401). An ML model can score every entry on features such as posting at period end, round-dollar amounts, weekend posting, and unusual user combinations. High-scoring entries go to the auditor for review, instead of a small random sample.

**2. Revenue cut-off and anomaly detection**
A model trained on normal sales transactions can flag sales recorded near year-end that differ from typical patterns, such as unusually large credit notes issued just after the balance sheet date.

**3. Allowance for doubtful accounts**
Models can estimate expected credit losses from customer payment history, aging, and economic indicators. The auditor then tests whether management's estimate is reasonable compared with the model's range.

**4. Bank and account reconciliation matching**
A model can learn how to match bank transactions to ledger entries when descriptions, amounts, and dates differ slightly (for example, "ACME LTD" vs "ACME Limited"). This reduces manual matching effort and highlights unmatched items for follow-up.

**5. Document classification**
Natural language models can read contracts, invoices, or board minutes and tag items relevant to the audit, such as change-of-control clauses or subsequent events, so the auditor can focus on the important documents.

## Important cautions for auditors

- **The model is evidence, not the conclusion.** The auditor still needs to understand, test, and document how the model works.
- **Garbage in, garbage out.** Biased or incomplete historical data gives biased predictions.
- **Explainability matters.** Auditors need to explain why an item was flagged. Simpler models are often easier to defend.
- **Data integrity and access.** Client data used for training must be handled under confidentiality and data-protection rules.
- **Model risk.** Models can drift as business processes change, so they need periodic re-validation.

## One-sentence summary

Machine learning lets a computer learn from past examples to spot patterns and predict outcomes, and in auditing it helps focus effort on the transactions and estimates most likely to contain errors or fraud.
