# Contributing to Project

🎉 First off, thanks for taking the time to contribute! 🎉

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## How to Contribute

### 🐛 Report a Bug

1. Check if the bug already exists in [Issues](https://github.com/yourusername/yourrepo/issues)
2. If not, create a new issue using the **Bug Report** template
3. Include as much detail as possible:
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Screenshots if applicable
   - Environment details (OS, Node version, etc.)

### ✨ Request a Feature

1. Check existing [Issues](https://github.com/yourusername/yourrepo/issues) for similar requests
2. Create a new issue using the **Feature Request** template
3. Describe the feature and why it would be valuable

### 🛠 Submit a Pull Request

#### 1. Setup

```bash
# Fork and clone the repo
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo

# Install dependencies
npm install

# Create a branch
git checkout -b feat/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

#### 2. Make Changes

```bash
# Make sure you're up to date
git pull origin main

# Run tests before making changes
npm test

# Make your changes...

# Run tests again
npm test

# Lint your code
npm run lint
```

#### 3. Commit

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new feature
fix: fix a bug
docs: update documentation
refactor: refactor code
test: add tests
chore: maintenance
```

#### 4. Push & PR

```bash
git push origin feat/your-feature-name
```

Then open a Pull Request using our [PR Template](.github/PULL_REQUEST_TEMPLATE.md).

### ✅ PR Guidelines

- Keep PRs focused — one feature/fix per PR
- Update documentation if needed
- Add/update tests for your changes
- Make sure CI passes
- Squash your commits before merging

### 🧪 Development Workflow

```bash
# Watch mode for development
npm run dev

# Run linting
npm run lint

# Run tests with coverage
npm run test:coverage

# Build
npm run build
```

### 📦 Release Process

1. Version bump follows [SemVer](https://semver.org/)
2. Update [CHANGELOG.md](CHANGELOG.md)
3. Create a GitHub Release
4. Publish to npm (if applicable)

## ❓ Questions?

Open a [Discussion](https://github.com/yourusername/yourrepo/discussions) or join our community.

---

**Thank you for contributing!** 🌟
