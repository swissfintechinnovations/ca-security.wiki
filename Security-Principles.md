This page covers common API security principles based on recommendations such as those from OWASP.

# API Security in the Swiss Financial Industry

API security in the context of the Swiss financial industry refers to the measures and practices implemented to protect the integrity, confidentiality, and availability of data and resources accessed through Application Programming Interfaces (APIs) in financial systems. As Switzerland aims to standardize and secure its open banking initiatives, robust API security becomes crucial for safeguarding sensitive financial information and maintaining trust in the digital financial ecosystem.

In the Swiss market, API security is particularly important in the context of interactions between Financial Institutions (FIs) like banks and Third Party Providers (TPPs) such as fintech companies. These TPPs often offer innovative services that require secure access to customer data held by FIs. For example, a robo-advisor service provided by a fintech company might need to securely access and manage a client's bank portfolio to make automated trades.

Secure access to customer data held by FIs always always requires the explicit consent of the customer to this data exchange. More details about this kind of authorization can be found under [Consent Management](https://github.com/swissfintechinnovations/ca-security/wiki/Consent-Management).

While there are no specific Swiss regulations for API security, it's essential to adhere to global best practices. The Open Web Application Security Project (OWASP) provides a comprehensive list of the [top 10 API security risks](https://owasp.org/API-Security/editions/2023/en/0x11-t10/), which serve as a valuable reference for identifying and mitigating potential vulnerabilities in financial APIs.

# Categorizing Security Needs

To effectively implement security measures, it's important to categorize security needs based on the sensitivity of the data and the potential impact of a security breach. The following table outlines the general categories of security needs:

| Category | Description | Examples |
|----------|-------------|----------|
| Low      | Basic security measures for non-sensitive, publicly accessible information | Public bank product information, TPP service descriptions |
| Medium   | Enhanced security for protected data with limited access | Account balances, transaction history, portfolio composition |
| High     | Stringent security for highly sensitive data or critical operations | Stock order placement, payment initiation, fund transfers, changing account settings |

FAPI 2.0 requirements must be fulfilled across all security levels, with particular emphasis on medium and high categories due to the sensitive nature of financial data and operations involved in TPP-FI interactions.

# Security Levels in the Swiss Profile

[This section will be completed later with specific details on how different security levels are addressed in the Swiss Profile of FAPI 2.0]
