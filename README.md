# Blockchain Credentialing System

[![GitHub license](https://img.shields.io/github/license/maheshwaran6953/blockchain-credentialing-system)](LICENSE)
[![GitHub issues](https://img.shields.io/github/issues/maheshwaran6953/blockchain-credentialing-system)](https://github.com/maheshwaran6953/blockchain-credentialing-system/issues)
[![GitHub stars](https://img.shields.io/github/stars/maheshwaran6953/blockchain-credentialing-system)](https://github.com/maheshwaran6953/blockchain-credentialing-system/stargazers)

An innovative blockchain-based NFT credentialing system that enables institutions to issue tamper-proof digital certificates. Built with Solidity smart contracts on Polygon blockchain and a modern React frontend for seamless issuance and verification.

## 🎯 Problem Statement

Traditional educational certificates are vulnerable to:
- **Forgery**: Falsified documents are difficult to detect
- **Delays**: Manual verification processes are time-consuming
- **Inefficiency**: Employer verification requires direct institution contact
- **Permanence**: Credentials can be altered or revoked without transparency

## ✨ Solution

Our blockchain-based system creates immutable, verifiable digital credentials:
- **Tamper-proof**: NFT certificates stored on blockchain cannot be forged
- **Instant Verification**: Employers can verify credentials in seconds
- **Transparent**: All transactions visible on Polygon PolygonScan
- **Cost-effective**: Uses Polygon testnet (minimal gas fees)
- **User-friendly**: Simple web interface for issuance and verification

## 🔧 Tech Stack

| Component | Technology |
|-----------|-----------|
| **Smart Contracts** | Solidity, OpenZeppelin ERC-721 |
| **Contract Framework** | Hardhat |
| **Blockchain** | Polygon (Mumbai Testnet) |
| **Frontend** | React.js, ethers.js |
| **Wallet Integration** | MetaMask |
| **Storage** | Pinata (IPFS) |
| **Deployment** | Vercel (Frontend), Alchemy (RPC) |

## 🚀 Quick Start

### Prerequisites
- Node.js (v14+)
- npm or yarn
- MetaMask browser extension
- Git

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/maheshwaran6953/blockchain-credentialing-system.git
cd blockchain-credentialing-system
```

2. **Setup Smart Contract**
```bash
cd smart-contracts
npm install
cp .env.example .env
# Fill in .env with Alchemy API key and private key
npx hardhat compile
npx hardhat test
```

3. **Setup Frontend**
```bash
cd ../frontend
npm install
cp .env.example .env
# Fill in .env with contract address and network details
npm start
```

4. **Deploy to Testnet**
```bash
cd smart-contracts
npx hardhat run scripts/deploy.js --network mumbai
# Copy contract address to frontend/.env
```

## 📋 Features

### For Institutions
- ✅ Issue digital certificates as NFTs
- ✅ Secure MetaMask wallet integration
- ✅ Batch certificate issuance support (future)
- ✅ Certificate revocation capability
- ✅ Admin dashboard

### For Verifiers
- ✅ Instant certificate verification
- ✅ View complete certificate details
- ✅ QR code scanning for mobile verification
- ✅ Tamper detection (automatic)
- ✅ Certificate chain of authenticity

## 📁 Project Structure

```
blockchain-credentialing-system/
├── smart-contracts/        # Solidity smart contracts
│   ├── contracts/
│   ├── test/
│   ├── scripts/
│   └── hardhat.config.js
├── frontend/               # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── utils/
│   └── package.json
├── docs/                   # Documentation
├── .github/                # GitHub templates and CI/CD
└── README.md
```

## 🔗 Smart Contract Functions

### Issue Certificate
```solidity
issueCertificate(
    address studentAddress,
    string memory studentName,
    string memory courseName,
    string memory institution,
    string memory ipfsHash
)
```
- **Caller**: Only institution/admin
- **Effect**: Mints NFT, stores certificate data
- **Emits**: `CertificateIssued` event

### Verify Certificate
```solidity
verifyCertificate(uint256 tokenId) → Certificate
```
- **Caller**: Public (anyone)
- **Returns**: Complete certificate details
- **Gas**: Read-only, no cost

## 📖 Documentation

- [Architecture Overview](docs/ARCHITECTURE.md)
- [Smart Contract API](smart-contracts/README.md)
- [Frontend Guide](frontend/README.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## 🧪 Testing

### Smart Contract Tests
```bash
cd smart-contracts
npm test                    # Run all tests
npm run test:coverage      # Generate coverage report
```

### Frontend Tests
```bash
cd frontend
npm test                    # Run Jest tests
npm run lint               # Run ESLint
```

## 🌐 Deployed Contracts

**Mumbai Testnet:**
- Contract Address: `[To be updated after deployment]`
- Explorer: [PolygonScan](https://mumbai.polygonscan.com/)

**Frontend:**
- Live Demo: `[To be updated after Vercel deployment]`

## 👥 Team

- **Person A** - Blockchain & Smart Contract Developer
  - Smart contract development
  - Testnet deployment
  - Contract auditing
  
- **Person B** - Frontend & Full-Stack Developer
  - React UI/UX development
  - MetaMask integration
  - IPFS integration

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Quick Start for Contributors
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'feat: add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📋 Roadmap

- [x] Smart contract development
- [x] Basic UI for issue/verify
- [ ] Batch certificate issuance
- [ ] Advanced dashboard
- [ ] Mobile app
- [ ] Integration with educational institutions
- [ ] Analytics and reporting

## 🔒 Security

- Smart contracts follow OpenZeppelin security standards
- Private keys never committed to repository
- All sensitive data in `.env` files
- Regular security reviews before production

**Security Concerns?** Email: [security@credentialsystem.com](mailto:security@credentialsystem.com)

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/maheshwaran6953/blockchain-credentialing-system/issues)
- **Discussions**: [GitHub Discussions](https://github.com/maheshwaran6953/blockchain-credentialing-system/discussions)
- **Email**: team@credentialsystem.com

## 🙏 Acknowledgments

- [OpenZeppelin](https://openzeppelin.com/) - Secure smart contract libraries
- [Polygon](https://polygon.technology/) - Scalable blockchain
- [ethers.js](https://docs.ethers.org/) - Ethereum library
- [React](https://react.dev/) - UI framework

---

Made with ❤️ by the Credential System Team