# Bank Ontology — Semantic Web Project

A banking-domain ontology developed with **Protégé and OWL 2**. It models
customers, financial products, accounts, loans, cards, transactions, and
branches, together with the relationships and constraints that describe them.

## Technologies

- **Protégé** — ontology editing and visualization
- **OWL 2** — ontology representation
- **RDF/XML** — serialization format
- **HermiT** — Description Logic reasoning
- **DL Query** — querying inferred knowledge

## Ontology overview

The ontology contains 71 classes, 22 object properties, 7 datatype properties,
and 26 named individuals.

| Domain | Main classes |
| --- | --- |
| Banking institutions | `Bank`, `Branch` |
| People and organizations | `Person`, `Organisation`, `Party` |
| Financial products | `FinancialProduct`, `BankingPackage` |
| Accounts | `Account`, `CurrentAccount`, `SavingsAccount` |
| Loans | `Loan`, `Mortgage`, `CarLoan`, `PersonalLoan` |
| Cards | `Card`, `DebitCard`, `CreditCard` |
| Transactions | `Transaction`, `Transfer`, `Deposit`, `Withdrawal` |
| Other entities | `Asset`, `Currency`, `RiskLevel` |

## Key features

- Class hierarchies and disjoint classes
- Object-property domains, ranges, inverses, functionality, and chains
- Datatype properties for account numbers, age, balance, amount, credit limit,
  interest rate, and term
- Existential, universal, cardinality, and data-value restrictions
- Equivalent classes and closure-style constraints
- HermiT-based classification and consistency checking
- Named individuals for banks, customers, accounts, currencies, loans, and
  transactions

## Example reasoning scenarios

- Identify premium customers from account balances
- Classify customers by risk level
- Infer secured and unsecured loans
- Detect inconsistencies caused by functional properties
- Explore the OWL Open World Assumption and the absence of a Unique Name
  Assumption
- Validate business constraints involving customers and loans

## Project structure

```text
bank-ontology-protege-/
├── BankOntology.owl
├── README.md
└── .gitignore
```

## Open the ontology

1. Install [Protégé](https://protege.stanford.edu/) and the HermiT reasoner
   plugin, if it is not included.
2. Clone the repository:

   ```bash
   git clone https://github.com/Chen729689OUGK/bank-ontology-protege.git
   cd bank-ontology-protege-
   ```

3. In Protégé, select **File → Open** and choose `BankOntology.owl`.
4. Under **Reasoner**, select **HermiT**, then start the reasoner.
5. Inspect the inferred class hierarchy and run DL Queries to test the ontology.

## Author

**Jadeen Alabi**

Engineering student in Big Data Analytics, Université Euromed de Fès

This project was developed as part of an academic practical session on ontology
engineering and Semantic Web technologies.
