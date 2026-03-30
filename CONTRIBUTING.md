# Contributing to Blockchain Credentialing System

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to this project.

## 📋 Code of Conduct

This project adheres to a Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to [team@credentialsystem.com](mailto:team@credentialsystem.com).

## 🎯 How to Contribute

### Reporting Bugs

Before creating bug reports, check the [issue list](https://github.com/maheshwaran6953/blockchain-credentialing-system/issues) as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

- **Use a clear, descriptive title**
- **Describe the exact steps to reproduce**
- **Provide specific examples**
- **Describe the behavior you observed**
- **Explain which behavior you expected**
- **Include screenshots if applicable**
- **Include your environment** (OS, Node version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear, descriptive title**
- **Provide a step-by-step description**
- **Provide specific examples**
- **Describe the current behavior**
- **Explain the expected behavior**
- **List some other projects that implement this feature** (if applicable)

### Pull Requests

- Follow the [Git Workflow](#git-workflow) section below
- Include appropriate test cases
- Update documentation as needed
- Follow the code style guidelines
- Ensure all tests pass before submitting

## 🔄 Git Workflow

### Branch Strategy: Git Flow

We use a modified Git Flow strategy:

```
main          → Production releases
develop       → Integration branch
feature/*     → New features
bugfix/*      → Bug fixes
hotfix/*      → Critical production fixes
```

### Creating a Feature Branch

1. **Sync with develop**
```bash
git checkout develop
git pull origin develop
```

2. **Create feature branch**
```bash
git checkout -b feature/your-feature-name
# OR for bug fixes:
git checkout -b bugfix/your-bug-name
```

3. **Make your changes** and commit regularly with clear messages

4. **Push to remote**
```bash
git push origin feature/your-feature-name
```

5. **Create Pull Request** via GitHub

### Commit Message Convention

Follow this format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, semicolons, etc.)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Build process, dependencies, etc.
- `ci` - CI/CD configuration changes

**Scope:** (optional)
- `smart-contract` - Smart contract changes
- `frontend` - React frontend changes
- `deployment` - Deployment-related
- `docs` - Documentation
- `ci` - CI/CD
- `package` - Package/dependency updates

**Examples:**
```
feat(smart-contract): add certificate revocation functionality
fix(frontend): resolve MetaMask connection issue on page reload
docs: update deployment guide with Vercel steps
test(smart-contract): add test cases for batch issuance
chore(dependencies): update ethers.js to v6.0.0
```

## 💻 Development Setup

### Smart Contract Development

1. **Install dependencies**
```bash
cd smart-contracts
npm install
```

2. **Setup environment**
```bash
cp .env.example .env
# Edit .env with your Alchemy API key
```

3. **Compile contracts**
```bash
npx hardhat compile
```

4. **Run tests**
```bash
npx hardhat test
```

5. **Check test coverage**
```bash
npx hardhat coverage
```

### Frontend Development

1. **Install dependencies**
```bash
cd frontend
npm install
```

2. **Setup environment**
```bash
cp .env.example .env
# Edit .env with contract address and network details
```

3. **Start development server**
```bash
npm start
```

4. **Run linting**
```bash
npm run lint
npm run lint:fix  # Auto-fix linting issues
```

5. **Run tests**
```bash
npm test
```

6. **Build for production**
```bash
npm run build
```

## 📝 Code Style Guidelines

### General Rules

- Use 2-space indentation
- Use camelCase for variables and functions
- Use PascalCase for classes and components
- Use UPPER_CASE for constants
- Write meaningful variable and function names
- Add comments for complex logic
- Maximum line length: 100 characters

### Solidity Code Style

- Follow [Solidity Style Guide](https://docs.soliditylang.org/en/latest/style-guide.html)
- Use consistent naming: `functionName()`, `VariableName`, `CONSTANT_NAME`
- Add NatSpec comments for all public functions:
```solidity
/// @notice Explains what the function does
/// @param parameter Description of parameter
/// @return Description of return value
function example(uint256 parameter) public returns (uint256) {
    // Implementation
}
```

### React Code Style

- Functional components with hooks
- PropTypes or TypeScript for type checking
- Use meaningful component names
- Keep components focused (single responsibility)
- Example:
```javascript
// Good
const CertificateCard = ({ certificate, onVerify }) => {
  const [isLoading, setIsLoading] = useState(false);
  
  const handleVerify = async () => {
    setIsLoading(true);
    try {
      await onVerify(certificate.tokenId);
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <div className="certificate-card">
      {/* JSX */}
    </div>
  );
};
```

## 🧪 Testing Requirements

### Smart Contracts

- Test coverage should be ≥ 90%
- Test all public functions
- Test edge cases and error scenarios
- Use descriptive test names:
```javascript
describe('CredentialNFT - Certificate Issuance', () => {
  it('should issue certificate only if caller is owner', async () => {
    // Test code
  });
  
  it('should emit CertificateIssued event when issuing', async () => {
    // Test code
  });
});
```

### Frontend

- Test critical components
- Test user interactions
- Test error states
- Aim for ≥ 70% code coverage
- Use React Testing Library

## 📋 Pull Request Process

1. **Before submitting:**
   - Run tests: `npm test`
   - Check linting: `npm run lint`
   - Check coverage is sufficient
   - Update documentation
   - Rebase on develop: `git rebase origin/develop`

2. **Create Pull Request:**
   - Use the PR template
   - Link related issues: `Closes #123`
   - Add descriptive title and body
   - Add appropriate labels
   - Request review from both team members

3. **Address Review Feedback:**
   - Make changes in same branch
   - Push changes (auto-updates PR)
   - Resolve conversations when addressed
   - Request re-review after changes

4. **Merge:**
   - Use "Squash and merge" to keep history clean
   - Delete branch after merge
   - Update related issues

## 🔍 Code Review Guidelines

As a reviewer:

- Check code follows style guidelines
- Verify tests are included and pass
- Check for security vulnerabilities
- Ensure documentation is updated
- Look for performance issues
- Leave constructive, helpful comments
- Approve or request changes

As a contributor:

- Be open to feedback
- Respond to all comments
- Ask questions if unclear
- Update code based on feedback
- Re-request review after changes

## 📚 Documentation

### Update Docs When:

- Adding new features
- Changing API/functions
- Modifying deployment process
- Adding new environment variables
- Fixing unclear documentation

### Documentation Location:

- `/docs/` - Architecture, deployment, guides
- `smart-contracts/README.md` - Contract documentation
- `frontend/README.md` - Frontend documentation
- Inline comments for complex code
- This file for contribution guidelines

## 🐛 Git Tips

### Keep Your Branch Up to Date
```bash
git fetch origin
git rebase origin/develop
```

### Interactive Rebase (Squash Commits)
```bash
git rebase -i origin/develop
# Mark commits as 'squash' or 's' to combine them
```

### Undo Last Commit (Not Pushed)
```bash
git reset --soft HEAD~1
```

### View Commit History
```bash
git log --oneline --graph --all
```

## 🚀 Deployment Guidelines

- Only maintainers can deploy
- Deployments happen from `main` branch
- Create release notes in GitHub
- Tag releases: `v1.0.0`, `v1.0.1`, etc.
- Notify team before production deployments

## ❓ Questions or Need Help?

- Open a GitHub Discussion
- Check existing issues and PRs
- Email: team@credentialsystem.com
- Mention a maintainer in comments

## 📊 Recognition

Contributors will be recognized in:
- Project README
- Release notes
- GitHub contributors page
- Project presentations

---

Thank you for contributing to making blockchain credentialing better! 🙏