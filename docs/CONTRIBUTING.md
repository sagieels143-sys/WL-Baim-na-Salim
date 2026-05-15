# Contributing Guidelines

Thank you for your interest in contributing to WL-Baim-na-Salim! We welcome contributions from everyone. Please read these guidelines carefully to help make our community welcoming, supportive, and productive.

## Code of Conduct

### Our Pledge
We are committed to providing a welcoming and inclusive environment for all contributors. We pledge to:
- Be respectful and inclusive
- Listen and communicate constructively
- Focus on making the community safe for everyone

### Our Standards
Examples of behavior that contribute to a positive environment:
- Using welcoming and inclusive language
- Being respectful of differing opinions
- Accepting constructive criticism gracefully
- Focusing on what is best for the community
- Showing empathy towards other community members

Examples of unacceptable behavior:
- Harassment or discrimination
- Trolling or insulting/derogatory comments
- Personal attacks
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

---

## How to Contribute

### Reporting Bugs

Before creating a bug report, please check the issue list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

**Title:** Clear and descriptive title

**Description should include:**
- Steps to reproduce the behavior
- Specific examples to demonstrate the steps
- Describe the observed behavior and what's wrong with it
- Explain the expected behavior
- Include screenshots if applicable
- Your environment (OS, Node version, etc.)
- Relevant error messages or logs

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub Issues. When creating an enhancement suggestion, please include:

- **Clear and descriptive title**
- **Detailed description** of the suggested enhancement
- **Step-by-step description** of how the feature should work
- **Possible use cases** that demonstrate the value
- **Implementation notes** if you have any ideas

### Pull Requests

1. **Fork the repository** and create your branch from `main`
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the coding standards

3. **Test your changes** thoroughly
   ```bash
   npm test
   ```

4. **Commit your changes** with clear commit messages
   ```bash
   git commit -m "feat: add your feature description"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request** with a clear title and description:
   - Reference any related issues (e.g., "Closes #123")
   - Describe what changes you made and why
   - Include any relevant screenshots or examples

---

## Development Setup

See [SETUP.md](./SETUP.md) for detailed instructions on setting up your local development environment.

## Coding Standards

### JavaScript/TypeScript

- Use ESLint configuration provided in the project
- Use Prettier for code formatting
- Follow naming conventions:
  - `camelCase` for variables and functions
  - `PascalCase` for components and classes
  - `UPPER_SNAKE_CASE` for constants

### Commit Message Format

Follow this format for commit messages:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type:**
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that don't affect code logic (formatting, semicolons, etc.)
- `refactor`: Code change that doesn't fix a bug or add a feature
- `perf`: Code change that improves performance
- `test`: Adding or updating tests
- `chore`: Changes to build process, dependencies, etc.

**Example:**
```
feat(auth): add user registration endpoint

Add a new POST /api/auth/register endpoint for user registration.
Includes password validation and email verification.

Closes #123
```

### File Structure

```
src/
├── components/      # React components
├── pages/          # Page components
├── services/       # API services
├── utils/          # Utility functions
├── hooks/          # Custom React hooks
├── store/          # State management
└── styles/         # Global styles
```

---

## Testing

### Running Tests
```bash
npm test
```

### Writing Tests
- Write tests for new features
- Maintain test coverage above 80%
- Use meaningful test descriptions
- Follow AAA pattern (Arrange, Act, Assert)

Example:
```javascript
describe('UserService', () => {
  it('should create a new user with valid data', () => {
    // Arrange
    const userData = { name: 'John', email: 'john@example.com' };
    
    // Act
    const user = UserService.create(userData);
    
    // Assert
    expect(user.id).toBeDefined();
    expect(user.name).toBe('John');
  });
});
```

---

## Documentation

- Update README.md if you change functionality
- Document new features in relevant docs
- Include code comments for complex logic
- Update API documentation for endpoint changes
- Keep examples up-to-date

---

## Pull Request Process

1. **Ensure all tests pass:** `npm test`
2. **Update documentation** if needed
3. **Add your changes** to CHANGELOG.md
4. **Request reviews** from maintainers
5. **Address feedback** and push updates
6. **Maintainers merge** when approved

### PR Title Format
```
[TYPE] Brief description

- Change 1
- Change 2
```

### PR Description Template
```markdown
## Description
Brief description of the changes

## Related Issue
Closes #123

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Change 1
- Change 2

## Testing Done
- Test 1
- Test 2

## Checklist
- [ ] Tests pass
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] No new warnings generated
```

---

## Review Process

- Maintainers will review your PR within 2-3 days
- Be responsive to feedback
- Don't be discouraged by revision requests (it's part of the process!)
- Once approved, your PR will be merged

---

## Recognition

Contributors will be:
- Added to the project's contributors list
- Thanked in release notes for significant contributions
- Invited to join the core team for active contributors

---

## Additional Notes

### Project Boards
Check our [Project Boards](https://github.com/sagieels143-sys/WL-Baim-na-Salim/projects) for:
- Roadmap and milestones
- Current priorities
- In-progress work

### Discussions
Join our [GitHub Discussions](https://github.com/sagieels143-sys/WL-Baim-na-Salim/discussions) for:
- Feature suggestions
- Architecture discussions
- Community feedback

### Issues
View [Open Issues](https://github.com/sagieels143-sys/WL-Baim-na-Salim/issues) to:
- Find tasks labeled `good first issue`
- See what the team is working on
- Report or discuss bugs

---

## Contact

For questions, reach out to:
- Create a GitHub Issue
- Start a GitHub Discussion
- Email: [Add your email]

---

## License

By contributing to this project, you agree that your contributions will be licensed under its MIT License.

---

**Thank you for contributing to WL-Baim-na-Salim! 🎉**

**Last Updated:** 2026-05-15
