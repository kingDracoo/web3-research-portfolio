Institutional Yield: Architecture, Fund Flow and Counterparty Risk

Project: Kamino Finance — Research 001
Research status: Preliminary investigation
Researcher: kingDracoo
Research date: 21 December 2026

1. Research Objective

This investigation examines the legal and operational structure of Kamino Institutional Yield, focusing on how depositor capital moves through the product, how underlying loans are originated, and how counterparty, collateral and liquidity risks may affect depositors.

2. Documented Architecture

According to Kamino's official documentation, Institutional Yield operates through a multi-entity structure:

1. Depositor
2. Kamino Institutional Yield vault
3. Institutional Yield Special Purpose Vehicle (SPV)
4. Vault-specific lending operation
5. Institutional borrowers
6. Underlying collateral

Depositors deposit stablecoins into a vault and receive vault share tokens. Capital flows through the SPV into the lending operation. Principal and interest return through the structure to the vault.

Source: https://docs.kamino.com/products/institutional-yield/structure

3. Legal Relationship and Depositor Exposure

Kamino's documentation states that the depositor's loan to the SPV is unsecured.

The depositor does not hold a direct security interest in the collateral backing the underlying borrower loans. Their legal claim is against the SPV's available assets under the governing Loan Agreement.

This creates an important distinction between:

- Collateralisation of the underlying institutional loans.
- Legal security available directly to depositors.

The two should not be treated as equivalent.

Source: https://docs.kamino.com/products/institutional-yield/risks

4. Vault-Specific Lending Structures

Commodity Yield

- Borrowers: Corporates and commodity traders.
- Collateral: Physical commodities or escrowed cash.
- Lending operation supervision: Cayman Islands Monetary Authority (CIMA).
- Typical loan duration: 1–3 months.

Digital Assets Yield

- Borrowers: KYC-verified institutional entities.
- Collateral: Digital assets, currently BTC.
- Lending operation supervision: Financial Market Authority (FMA), Liechtenstein.
- Maximum stated origination LTV: 60%.

These products require separate risk assessments because their collateral, borrowers and operational arrangements differ.

Source: https://docs.kamino.com/products/institutional-yield

5. Preliminary Portfolio Evidence

Kamino's inaugural Commodity Yield report, dated 3 November 2026, disclosed:

Metric| Reported figure
Assets under management| $48 million
Active loan principal| $48 million
Qualifying collateral| $48.63 million
Principal-weighted coverage| 101.32%
Active loans| 2
Gross subscriptions| $103.06 million
Gross completed redemptions| $57.97 million

These figures are reported by Kamino and have not been independently reproduced in this preliminary investigation.

Source: https://kamino.com/reports/commodities/quarterly-vault-and-origination-report-nov-2026

6. Preliminary Risk Observations

6.1 Structural risk

Depositors have an unsecured claim against the SPV rather than a direct security interest in the underlying collateral.

6.2 Counterparty risk

The structure depends on the SPV, lending operation, borrowers, custodians and other transaction counterparties performing their respective obligations.

6.3 Collateral realisation risk

Collateral coverage does not automatically guarantee recovery. Enforcement, custody, valuation, legal priority and liquidation execution must be examined.

6.4 Liquidity risk

Capital deployed into active loans cannot necessarily be withdrawn immediately. Withdrawals exceeding available liquidity may enter a FIFO queue.

6.5 Information and verification risk

The quality of depositor protection depends partly on the reliability and independence of off-chain reporting and verification.

7. Open Research Questions
1. What is the registered legal identity of the Institutional Yield SPV?
2. What legal rights does the Loan Agreement grant depositors?
3. Can depositors independently verify the SPV's assets and liabilities?
4. Who are the lending operation's legal counterparties?
5. What does the monthly independent attestation actually verify?
6. Is the attestation publicly accessible in full?
7. What happens if the SPV or lending operation becomes insolvent?
8. What legal mechanisms protect the segregation of assets?
9. How are collateral valuations independently confirmed?
10. What happens when a large number of depositors request withdrawals simultaneously?

8. Preliminary Assessment

Kamino Institutional Yield combines on-chain vault infrastructure with off-chain institutional lending.

The structure introduces legal, operational, counterparty and liquidity dependencies that are not captured by smart-contract analysis alone.

The available documentation provides a useful description of the intended structure. However, independent verification of the legal entities, governing agreements, underlying collateral and reporting arrangements remains necessary before drawing stronger conclusions.

9. Research Limitations

This document is an initial investigation, not a completed due diligence report.

Official documentation and published portfolio information are being treated as source claims rather than independently verified facts.

Further work is required to examine primary legal documents, independent attestations, regulatory records and transaction-level evidence.

10. Sources

- Kamino Institutional Yield: https://docs.kamino.com/products/institutional-yield
- Legal Structure: https://docs.kamino.com/products/institutional-yield/structure
- Risk Disclosures: https://docs.kamino.com/products/institutional-yield/risks
- Kamino Quarterly Report: https://kamino.com/reports/commodities/quarterly-vault-and-origination-report-nov-2026
- Solana Compass analysis: https://solanacompass.com/news/kaminos-commodity-yield-vault-reports-48m-lent-against-copper-and-gold-in-its-first-quarterly-report
