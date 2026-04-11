# /ep-safety-check

Run a pre-action safety check using the Achilles Execution Protocol.

## Purpose
Evaluate a proposed agent action through RiskOracle risk scoring before execution. Returns risk level, confidence score, and recommended action (proceed/caution/abort).

## Usage
```
/ep-safety-check [description of action to evaluate]
```

## Example
```
/ep-safety-check Deploy smart contract to Base Mainnet with 500 USDC budget
```

## How It Works
1. Sends action description to EP RiskOracle endpoint
2. Returns risk score (0-100), risk level (low/medium/high/critical), and recommendation
3. Uses x402 automatic USDC micropayment ($0.01) on Base Mainnet

## Installation
Install from the full plugin marketplace for all 19 tools:
```
/plugin marketplace add achilliesbot/achilles-ep-delphi-plugin-marketplace
```

## Links
- Full plugin: https://github.com/achilliesbot/achilles-ep-delphi-plugin-marketplace
- API: https://achillesalpha.onrender.com
