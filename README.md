# BitBalance Pro

## Advanced Bitcoin DeFi Portfolio Manager

[![Clarity Version](https://img.shields.io/badge/Clarity-3.0-blue.svg)](https://book.clarity-lang.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Vitest-yellow.svg)](https://vitest.dev/)

BitBalance Pro is a sophisticated multi-asset portfolio management protocol built for the Bitcoin ecosystem via Stacks. It enables users to create, manage, and automatically rebalance diversified cryptocurrency portfolios with precision targeting and risk management capabilities.

## 🌟 Features

### Core Functionality

- **Multi-Asset Portfolio Management**: Support for up to 10 different tokens per portfolio
- **Automated Rebalancing**: Time-based triggers for portfolio rebalancing (24-hour intervals)
- **Precision Allocation**: Basis point precision for portfolio allocations (0.01% accuracy)
- **User Portfolio Tracking**: Each user can manage up to 20 portfolios simultaneously

### Security & Governance

- **Bitcoin-Secured**: All operations secured by Bitcoin's proof-of-work consensus
- **Ownership Controls**: Strict authorization checks for portfolio modifications
- **Protocol Fee Management**: Configurable protocol fees (default 0.25%)
- **Administrative Functions**: Protocol owner controls for system parameters

### Risk Management

- **Allocation Validation**: Comprehensive percentage validation to prevent over-allocation
- **Token Limits**: Maximum token limits per portfolio to maintain manageable complexity
- **Active Status Tracking**: Portfolio activation/deactivation controls

## 🏗️ Architecture

### Smart Contract Structure

#### Data Storage

- **Portfolios Map**: Core portfolio metadata and status
- **PortfolioAssets Map**: Individual asset allocations and balances
- **UserPortfolios Map**: User-to-portfolio relationship mapping

#### Key Constants

```clarity
MAX-TOKENS-PER-PORTFOLIO: u10    ;; Maximum assets per portfolio
BASIS-POINTS: u10000              ;; 100% in basis points
```

#### Error Handling

Comprehensive error codes for all failure scenarios:

- Authorization failures
- Invalid portfolio states  
- Insufficient balances
- Token validation errors
- Rebalancing failures

## 🚀 Getting Started

### Prerequisites

- [Clarinet CLI](https://github.com/hirosystems/clarinet) installed
- Node.js 16+ for testing
- Basic understanding of Stacks and Clarity

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd bit-balance
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify installation**

   ```bash
   clarinet check
   ```

### Development Setup

1. **Check contract syntax**

   ```bash
   clarinet check
   ```

2. **Run tests**

   ```bash
   npm test
   ```

3. **Run tests with coverage**

   ```bash
   npm run test:report
   ```

4. **Watch mode for development**

   ```bash
   npm run test:watch
   ```

## 📋 Usage Examples

### Creating a Portfolio

```clarity
;; Create a balanced portfolio with two tokens
(contract-call? .bit-balance create-portfolio
  (list 'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.wstx
        'SP3K8BC0PPEVCV7NZ6QSRWPQ2JE9E5B6N3PA0KBR9.alex-token)
  (list u5000 u5000))  ;; 50% each
```

### Rebalancing a Portfolio

```clarity
;; Rebalance portfolio ID 1
(contract-call? .bit-balance rebalance-portfolio u1)
```

### Updating Asset Allocation

```clarity
;; Update token 0 in portfolio 1 to 60% allocation
(contract-call? .bit-balance update-portfolio-allocation u1 u0 u6000)
```

### Reading Portfolio Data

```clarity
;; Get portfolio information
(contract-call? .bit-balance get-portfolio u1)

;; Get specific asset allocation
(contract-call? .bit-balance get-portfolio-asset u1 u0)

;; Get user's portfolios
(contract-call? .bit-balance get-user-portfolios tx-sender)
```

## 🔧 API Reference

### Public Functions

#### `create-portfolio`

Creates a new portfolio with specified token allocations.

**Parameters:**

- `initial-tokens`: List of token contract addresses (max 10)
- `percentages`: List of allocation percentages in basis points

**Returns:** Portfolio ID on success

#### `rebalance-portfolio`

Triggers rebalancing for a specific portfolio.

**Parameters:**

- `portfolio-id`: Target portfolio identifier

**Returns:** `(ok true)` on success

#### `update-portfolio-allocation`

Updates the target allocation for a specific token in a portfolio.

**Parameters:**

- `portfolio-id`: Target portfolio identifier
- `token-id`: Token index within the portfolio
- `new-percentage`: New allocation in basis points

**Returns:** `(ok true)` on success

### Read-Only Functions

#### `get-portfolio`

Retrieves complete portfolio information.

#### `get-portfolio-asset`

Gets specific asset allocation data.

#### `get-user-portfolios`

Returns list of portfolio IDs owned by a user.

#### `calculate-rebalance-amounts`

Calculates if a portfolio needs rebalancing based on time elapsed.

## 🧪 Testing

The project uses Vitest with Clarinet SDK for comprehensive testing.

### Test Structure

```
tests/
└── bit-balance.test.ts    # Main contract tests
```

### Running Specific Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:report

# Watch mode
npm run test:watch
```

## 🛠️ Development Workflow

### Contract Development

1. Make changes to `contracts/bit-balance.clar`
2. Run `clarinet check` to validate syntax
3. Run `npm test` to ensure functionality
4. Format code with `clarinet fmt --in-place`

### Testing Best Practices

- Test all public functions
- Include edge case scenarios
- Validate error conditions
- Test authorization controls

## 📁 Project Structure

```
bit-balance/
├── contracts/
│   └── bit-balance.clar      # Main contract
├── settings/
│   ├── Devnet.toml          # Development network config
│   ├── Testnet.toml         # Test network config
│   └── Mainnet.toml         # Production network config
├── tests/
│   └── bit-balance.test.ts   # Contract tests
├── Clarinet.toml            # Clarinet project config
├── package.json             # Node.js dependencies
├── tsconfig.json            # TypeScript config
├── vitest.config.js         # Test configuration
└── README.md               # This file
```

## 🔐 Security Considerations

### Authorization

- All portfolio modifications require owner authorization
- Protocol administrative functions restricted to protocol owner
- Strict validation on all user inputs

### Validation

- Comprehensive percentage validation prevents over-allocation
- Token count limits prevent excessive gas consumption
- Balance checks ensure sufficient funds for operations

### Best Practices

- Always validate portfolio ownership before modifications
- Check portfolio active status before operations
- Use proper error handling for all failure scenarios

## 🚦 Deployment

### Devnet Deployment

```bash
clarinet integrate --network devnet
```

### Testnet Deployment

```bash
clarinet deploy --network testnet
```

### Mainnet Deployment

```bash
clarinet deploy --network mainnet
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices
- Maintain comprehensive test coverage
- Document all public functions
- Use descriptive error messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🗺️ Roadmap

### Phase 1 (Current)

- [x] Core portfolio management
- [x] Basic rebalancing functionality
- [x] User portfolio tracking

### Phase 2 (Planned)

- [ ] Advanced rebalancing strategies
- [ ] Integration with major DeFi protocols
- [ ] Performance analytics dashboard

### Phase 3 (Future)

- [ ] Cross-chain portfolio support
- [ ] Automated yield farming
- [ ] Social trading features
