Bank Ontology – Semantic Web Project

A banking domain ontology developed using Protégé and OWL 2, designed to represent banking entities, their relationships, business rules, and constraints through formal knowledge representation.

Project Overview

This project consists of designing and implementing a Bank Ontology to model the banking domain using Semantic Web technologies.

The ontology represents customers, banks, accounts, financial products, loans, transactions, branches, and other related entities. It also defines logical constraints and business rules that allow an automated reasoner to infer new knowledge and detect inconsistencies.

Technologies Used

* Protégé – Ontology development and visualization.
* OWL 2 – Ontology representation language.
* RDF/XML – Ontology serialization format.
* HermiT – Description Logic reasoner.
* SPARQL / DL Query concepts – Ontology querying and knowledge retrieval.

Ontology Architecture

The ontology is organized around several main concepts:

Domain	Main Classes
Banking institutions	Bank, Branch
People and organizations	Person, Organisation, Party
Financial products	FinancialProduct, BankingPackage
Accounts	Account, CurrentAccount, SavingsAccount
Loans	Loan, Mortgage, CarLoan, PersonalLoan
Cards	Card, DebitCard, CreditCard
Transactions	Transaction, Transfer, Deposit, Withdrawal
Other entities	Asset, Currency, RiskLevel

Key Features

1. Class Hierarchy

* Definition of banking concepts and their subclasses.
* Organization of the ontology through inheritance.
* Disjoint class definitions to prevent incompatible classifications.

2. Object Properties

* Relationships between customers, accounts, banks, loans, and transactions.
* Property domains and ranges.
* Inverse properties and transitive relationships.
* Functional properties and property chains.

3. Data Properties

* Representation of numerical and textual attributes.
* Functional data properties.
* Datatypes such as xsd:string, xsd:integer, and xsd:decimal.

4. Logical Restrictions and Business Rules

* Existential and universal restrictions.
* Minimum, maximum, and exact cardinality constraints.
* Data value restrictions.
* Defined classes using equivalent class expressions.
* Closure axioms to implement closed-world-like constraints in selected cases.

5. Automated Reasoning

The HermiT reasoner is used to:

* Classify the ontology.
* Infer implicit class memberships.
* Detect logical inconsistencies.
* Validate business rules and constraints.

6. Individuals and DL Queries

The ontology includes 26 individuals representing banks, customers, accounts, currencies, loans, and transactions.

DL Queries are used to retrieve individuals based on logical conditions and relationships.

Example Scenarios

The project includes several reasoning and validation scenarios:

* Identifying premium customers based on account balances.
* Classifying customers according to their risk levels.
* Inferring secured and unsecured loans.
* Detecting inconsistencies caused by functional properties.
* Understanding the Open World Assumption and the absence of the Unique Name Assumption in OWL.
* Validating business constraints involving customers and loans.

Project Structure

bank-ontology-protege/
│
├── BankOntology.owl
├── README.md
└── .gitignore

How to Run

1. Install Protégé.
2. Clone this repository:

git clone https://github.com/YOUR_USERNAME/bank-ontology-protege.git

3. Open Protégé.
4. Select File → Open.
5. Open BankOntology.owl.
6. Activate the HermiT reasoner through Reasoner → HermiT.
7. Start the reasoner and explore the inferred ontology hierarchy.

Learning Outcomes

Through this project, I gained practical experience in:

* Knowledge representation and ontology engineering.
* Semantic Web technologies and OWL 2.
* Description Logic and logical restrictions.
* Automated reasoning and consistency checking.
* Modeling complex relationships in a banking domain.

Author

Jadeen Alabi

Engineering student in Big Data Analytics
Université Euromed de Fès

GitHub Profile

⸻

This project was developed as part of an academic practical session on ontology engineering and Semantic Web technologies.