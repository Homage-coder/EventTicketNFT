# Deployment Guide

## EventTicketNFT Deployment to Sepolia

This guide walks through deploying the EventTicketNFT contract to the Sepolia testnet.

## Prerequisites

1. **Foundry Installation**: [Get Foundry](https://book.getfoundry.sh/getting-started/installation)
2. **Sepolia ETH**: Get testnet ETH from [Sepolia Faucet](https://sepoliafaucet.com/)
3. **API Keys**:
   - Infura API Key: https://app.infura.io/
   - Etherscan API Key: https://sepolia.etherscan.io/apis

## Setup

### 1. Clone and Install

```bash
git clone https://github.com/Homage-coder/EventTicketNFT.git
cd EventTicketNFT
forge install openzeppelin/openzeppelin-contracts
```

### 2. Configure Environment Variables

Create a `.env` file from the template:

```bash
cp .env.example .env
```

Edit `.env` with your credentials:

```env
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
PRIVATE_KEY=YOUR_PRIVATE_KEY_WITHOUT_0x_PREFIX
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_API_KEY
```

⚠️ **WARNING**: Never commit `.env` to version control!

### 3. Test Locally

```bash
forge test
```

Expected output: All tests pass ✅

### 4. Deploy to Sepolia

#### Option A: Deploy with Automatic Verification

```bash
source .env
forge script script/Deploy.s.sol:DeployEventTicketNFT \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

#### Option B: Deploy First, Verify Later

```bash
source .env
forge script script/Deploy.s.sol:DeployEventTicketNFT \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --broadcast
```

Then verify:

```bash
forge verify-contract <CONTRACT_ADDRESS> EventTicketNFT \
  --rpc-url $SEPOLIA_RPC_URL \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

## After Deployment

1. **Note the Contract Address** from the deployment output
2. **Verify on Etherscan**: https://sepolia.etherscan.io/address/YOUR_CONTRACT_ADDRESS
3. **Test on Sepolia** (optional):

```bash
# Check ticket price
cast call YOUR_CONTRACT_ADDRESS "ticketPrice()" --rpc-url $SEPOLIA_RPC_URL

# Mint a ticket (requires 0.1 ETH)
cast send YOUR_CONTRACT_ADDRESS "mintTicket()" --value 0.1ether --private-key $PRIVATE_KEY --rpc-url $SEPOLIA_RPC_URL
```

## Deployment Parameters

The current deployment script uses:

| Parameter | Value | Description |
|-----------|-------|-------------|
| Event Name | TechConf 2024 | The name of the event |
| Symbol | TICKET | NFT symbol |
| Price | 0.1 ETH | Cost per ticket |
| Max Supply | 1000 | Total tickets available |
| Max Per Wallet | 5 | Limit per buyer |
| Payment Token | address(0) | ETH payment (not ERC20) |

## Customization

Edit `script/Deploy.s.sol` to change deployment parameters:

```solidity
EventTicketNFT eventTicket = new EventTicketNFT(
    "Your Event Name",     // Change event name
    "YEV",                 // Change symbol
    0.05 ether,            // Change price (0.05 ETH = 50 milli-ETH)
    5000,                  // Change max supply
    10,                    // Change max per wallet
    address(0)             // Change to ERC20 token address for token payments
);
```

## Common Issues

### "insufficient funds for gas"
- Not enough ETH on your Sepolia account
- Get more from [Sepolia Faucet](https://sepoliafaucet.com/)

### "invalid private key"
- Remove `0x` prefix from private key in `.env`
- Ensure it's 64 hex characters

### "contract verification failed"
- Wait 30 seconds after deployment before verifying
- Check Etherscan API key is correct
- Ensure `solc_version` in `foundry.toml` matches contract

## Support

- Foundry Docs: https://book.getfoundry.sh/
- OpenZeppelin Docs: https://docs.openzeppelin.com/
- Sepolia Testnet: https://sepolia.etherscan.io/

