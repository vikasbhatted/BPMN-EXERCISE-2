# Workflow Automation Engineering – Exercise 2

This repository contains the BPMN and DMN process models developed as part of the Workflow Automation Engineering elective.

The exercises demonstrate the use of BPMN 2.0, Business Rule Tasks, DMN decision tables, Exclusive Gateways (XOR), FEEL expressions, task routing, and decision-based workflow automation. The models were created and tested using Camunda Modeler.

---

## Exercise 1 – Loan Application Risk Routing

### Objective

The objective of this exercise is to model an end-to-end loan approval workflow in which a Business Rule Task evaluates the risk associated with a loan application using a DMN decision table. The resulting risk tier is then used by an Exclusive Gateway (XOR) to route the application to the appropriate processing path.

### Process Description

The process begins when a customer submits a loan application containing information such as:

- Applicant age
- Credit score
- Loan amount

The application is then passed to a **Business Rule Task – Evaluate Loan Risk**. This task invokes a DMN decision table that evaluates the customer's credit score and loan amount.

The DMN decision determines two outputs:

- **Risk Tier** – LOW, MEDIUM, or HIGH
- **Manual Review Required** – TRUE or FALSE

The process then reaches an **Exclusive Gateway (XOR)** that evaluates the decision result and selects exactly one appropriate path.

### Risk Routing

#### Low Risk

If the customer has a credit score of at least 750 and the loan amount is less than or equal to 50,000:

- Risk Tier = LOW
- Manual Review Required = FALSE
- The application is automatically approved and the loan is disbursed.

#### Medium Risk

If the customer has:

- A credit score of at least 750 with a loan amount greater than 50,000, or
- A credit score between 600 and 749,

the application is classified as MEDIUM risk and requires manual review.

The application is therefore sent to an **Underwriter Review** user task.

#### High Risk

If the credit score is below 600:

- Risk Tier = HIGH
- Manual Review Required = FALSE
- The system automatically rejects the application and sends an auto-rejection notification.

Each path terminates at its respective End Event.

### DMN Decision Table

The DMN decision table uses a **Unique (U)** hit policy.

The inputs are:

- Credit Score – integer
- Loan Amount – double

The outputs are:

- Risk Tier – string
- Manual Review Required – boolean

The decision rules are:

| Credit Score | Loan Amount | Risk Tier | Manual Review |
|--------------|-------------|-----------|---------------|
| >= 750 | <= 50000 | LOW | FALSE |
| >= 750 | > 50000 | MEDIUM | TRUE |
| [600..749] | Any | MEDIUM | TRUE |
| < 600 | Any | HIGH | FALSE |

FEEL unary tests are used to define the conditions in the DMN decision table.

### BPMN Concepts Used

The process demonstrates:

- Start Event
- Business Rule Task
- Exclusive Gateway (XOR)
- Service Tasks
- User Task
- Sequence Flow conditions
- Multiple alternative process paths
- End Events

The Business Rule Task uses the DMN decision result to provide the information required by the gateway. The outgoing sequence flows from the XOR Gateway use Camunda FEEL condition expressions to determine the correct route.

---

# Exercise 2 – Multi-Item Order Discount & Fulfillment Orchestration

### Objective

The objective of this exercise is to model an order processing workflow that uses a multi-hit DMN decision table to calculate the total discount applicable to an order.

Unlike Exercise 1, multiple DMN rules can match at the same time. The matching discount values are therefore aggregated using the **Collect Sum (C+)** hit policy.

The resulting discount is then used to calculate the final invoice amount and dynamically determine whether manager approval is required.

### Process Description

The process receives the following order information:

- Customer Tier – REGULAR or PREMIUM
- Cart Value – double
- Promo Code – string

The process begins by invoking a **Business Rule Task – Calculate Total Discount**.

This task calls a DMN decision table that evaluates all applicable discount rules.

The resulting discount values are aggregated to produce a single total discount percentage.

The process then calculates the final invoice amount using:

finalAmount = cartValue × (1 - (totalDiscount / 100))

An Exclusive Gateway (XOR) then determines whether manager sign-off is required.

Discount Rules

The DMN decision table uses the Collect Sum (C+) hit policy.

The inputs are:

Customer Tier – string
Cart Value – double
Promo Code – string

The output is:

Discount Percent – integer

The applicable rules are:

Condition	Discount
Customer Tier = PREMIUM	+10%
Cart Value >= 500	+5%
Promo Code = FESTIVE10 or SPECIAL10	+10%
Default case	+0%

Multiple rules can apply to the same order, and their discount values are added together.

Dynamic Process Routing

After the final invoice amount is calculated, an Exclusive Gateway determines the next step.

Final Amount >= 1000

If the final amount is greater than or equal to 1000:

The order is sent to a Manager Sign-off user task.
After approval, the order continues to fulfillment.
Final Amount < 1000

If the final amount is less than 1000:

Manager sign-off is not required.
The process proceeds directly toward fulfillment.

Both paths eventually reach the Send Order to Warehouse service task.

The process ends after the order is sent to the warehouse.

Sample Test

The workflow is tested using the following sample payload:

Customer Tier: PREMIUM
Cart Value: 600
Promo Code: FESTIVE10

The DMN evaluates all applicable rules:

PREMIUM       → +10%
Cart >= 500   → +5%
FESTIVE10     → +10%
Default       → +0%

Therefore:

Total Discount = 10 + 5 + 10 + 0
               = 25%

The final invoice amount is:

Final Amount = 600 × (1 - 25/100)
             = 600 × 0.75
             = 450

Since:

450 < 1000

the Manager Sign-off task is skipped and the order proceeds directly to the warehouse.

BPMN Concepts Used

The process demonstrates:

Start Event
Business Rule Task
DMN integration
Script/Service Task
Exclusive Gateway (XOR)
User Task
Service Task
Conditional sequence flows
Alternative process paths
End Event

The Business Rule Task uses Single Entry as the Map Decision Result because the Collect Sum (C+) hit policy aggregates all matching discount values into one numeric result.

Technologies and Concepts

The exercises demonstrate the following workflow automation technologies and concepts:

BPMN 2.0
DMN
Camunda Modeler
Business Rule Tasks
Exclusive Gateways (XOR)
User Tasks
Service Tasks
Script Tasks
FEEL expressions
DMN hit policies
DMN decision result mapping
Conditional sequence flows
Automated decision-making
Dynamic workflow routing
Conclusion

These exercises demonstrate how BPMN and DMN can be combined to create automated, decision-driven business processes.

Exercise 1 focuses on risk-based routing, where a DMN decision determines the risk tier of a loan application and an XOR gateway selects the appropriate approval or rejection path.

Exercise 2 focuses on multi-rule discount calculation, where multiple DMN rules are evaluated simultaneously using the Collect Sum hit policy. The aggregated discount is then used to calculate the final invoice amount and dynamically determine whether manager approval is required.

Together, the exercises demonstrate how business rules and workflow automation can be integrated to create flexible, logical, and automated business processes using Camunda.
