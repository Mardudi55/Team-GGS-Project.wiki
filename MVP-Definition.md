# MVP Business Requirements

## 1. Product Goal

The application will connect to the public Ethereum test network (Sepolia), monitor it in real-time, collect data about blocks and transactions, and then present the results in the console and generate a final report. The following APIs will be used to connect to the network:

## 2. Functional Requirements (Must-Have MVP)

### 2.1 Technology Used to Build the Application

- The application will be written in Java 25 (LTS).
- The application establishes a connection with the Sepolia public test network via the Web3j library (HTTPS or WebSocket)
  - [https://www.web3labs.com/web3j-sdk](https://www.web3labs.com/web3j-sdk)
  - [https://docs.web3j.io/latest/quickstart/](https://docs.web3j.io/latest/quickstart/)
- The application verifies the connection's validity before starting the monitoring process.

### 2.2 Fetching Block and Transaction Data

| Technology |                             Valuable Links                              |
|:-----------:|:-----------------------------------------------------------------------:|
| Etherscan   | [https://etherscan.io/apis](https://etherscan.io/apis)<br>[https://docs.etherscan.io/introduction](https://docs.etherscan.io/introduction) |
| Alchemy     | [https://www.alchemy.com/](https://www.alchemy.com/)<br>[https://www.alchemy.com/docs](https://www.alchemy.com/docs) |

- The system fetches data for at least the 100 latest blocks.
- Three fields are collected for each block: block number, block hash, and the number of transactions in the block.
- Detailed transaction data is fetched for the 10 latest blocks.
- The following are collected for each transaction: transaction hash, sender address, receiver address, value (ETH), and gas used.

### 2.3 Console Reporting

- The application continuously displays data for each newly processed block and monitored transaction in the console.
- The displayed information is readable and contains all required data fields.
- The following tools will be used to format data in the console:
  - [SLF4J](https://www.slf4j.org/manual.html) - logger facade,
  - [Logback](https://logback.qos.ch/documentation.html) - logger backend,
  - [jansi](https://fusesource.github.io/jansi/) - text coloring in the console.

### 2.4 Summary Report

- Upon application shutdown, a text summary report is generated.
- The report contains at least:
  - the total number of processed blocks,
  - the total number of processed transactions,
  - key aggregated statistics.

## 3. Non-Functional Requirements

### 3.1 Architecture

The application must be built using a three-tier architecture:

| Layer | Responsibility |
|---|---|
| Access Layer | All network communication via Web3j; isolation of network code |
| Business Logic Layer | Filtering, aggregating, and analyzing raw data; calculating statistics |
| Reporting Layer | Displaying output in the console; generating the final report |

No layer can directly depend on the implementation details of a layer that does not reside immediately below it.

### 3.2 Code Quality

- The code follows SOLID, Clean Code, DRY, KISS, and YAGNI principles.
- Consistent naming conventions are applied (camelCase for variables/methods, PascalCase for classes).
- Every public class and method has documentation (Javadoc or block comments).

### 3.3 Testing

- Unit tests are written in JUnit 5.
- Code coverage is measured using JaCoCo.
- The minimum required code coverage for the Business Logic Layer is **70–80%**.
- Tests cover edge cases (empty blocks, missing fields, zero values).

### 3.4 Error Handling

- The application handles network exceptions (connection loss, timeouts) without crashing.
- In case of API rate limiting, a delay (`Thread.sleep()`) is applied.
- All critical errors are logged to the console with a readable, clear message.

### 3.5 Team and Collaboration

[Wiki page dedicated to this topic](https://github.com/Mardudi55/Team-GGS-Project/wiki/Version-Control-and-Collaboration)

## 4. Out-of-Scope (for MVP)

The following elements are intentionally excluded from the MVP, but represent potential improvements in subsequent iterations:
- saving reports to a CSV/JSON file,
- database integration, mempool monitoring,
- tracking gas prices (Gas Tracker),
- graphical dashboard,
- monitoring Smart Contracts via The Graph.