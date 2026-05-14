# Technical Documentation: Business Logic Layer (BLL)

## 1. Layer Overview
The Business Logic Layer (BLL) acts as an intermediary between the **Access Layer** (Data Retrieval) and the **Presentation Layer**. Its primary responsibility is to transform raw Ethereum blockchain data into structured reports and calculate essential network statistics.

## 2. Applied Design Patterns

### Strategy / Composition Pattern
The `BlockProcessor` class does not implement mathematical logic itself; instead, it delegates these tasks to the specialized `StatisticsCalculator` class. This composition-based approach allows for easy swapping or updating of calculation algorithms in the future without modifying the core block-processing workflow.

### Separation of Concerns (SoC)
* **BlockProcessor**: Acts as the **Orchestrator**. It manages the data flow, validates the existence of input data, and constructs the final `BlockReport` object.
* **StatisticsCalculator**: Serves as the **Pure Calculation Engine**. It remains agnostic of the data source, focusing solely on mathematical analysis and data filtering.

## 3. Data Structures
The following structures are utilized within the BLL to ensure data integrity and performance:
* **List<T>**: Used for sequential processing of transaction sets and report collections.
* **BigDecimal**: Crucial for financial data. Due to the high precision of Ethereum units (Wei), `BigDecimal` combined with `RoundingMode.HALF_UP` is used to prevent rounding errors during average gas usage and total value calculations.
* **Java Stream API**: Leveraged for functional data processing, providing a declarative and readable way to handle complex filtering and mapping operations.

## 4. Filtering Engine
At the core of the BLL is a robust transaction validation mechanism implemented in the `getValidTransactions` method. Following the technical requirements (Issue #23), the engine discards transactions that do not meet "business utility" criteria.

### Filtering Rules:
Every transaction must pass through the following pipeline before being included in statistics:

1.  **Null Check**: Discards any null transaction objects.
2.  **Value Filter**: Excludes "empty" transfers where ETH <= 0.
3.  **Address Integrity**: 
    * **Sender Verification**: Ensures the sender address is present and not blank.
    * **Receiver Verification**: Ensures the receiver address is present and not blank.

This ensures that statistics like "Average Gas Used" are not skewed by technical artifacts or incomplete records retrieved from the network.

## 5. Key Method Definitions

| Method | Description |
| :--- | :--- |
| `process()` | The main entry point. Aggregates raw data into a summarized `BlockReport`. |
| `calcTotalTransactions()` | Aggregates the total count of transactions across multiple processed reports. |
| `calcAvgGasUsed()` | Computes the mean gas consumption using only validated, high-integrity transactions. |
| `calcTotalValueEth()` | Sums the total Ethereum value transferred using safe `BigDecimal` arithmetic. |