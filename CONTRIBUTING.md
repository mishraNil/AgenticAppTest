# Contributing Guidelines

Thank you for considering contributing to this project! By participating, you help make the project better for everyone.

## How to Contribute

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/your-username/your-fork.git
   cd your-fork
   ```
3. **Create a new branch**
   ```bash
   git checkout -b my-feature-or-fix
   ```
4. **Make your changes**
   - Follow the existing code style and conventions.
5. **Run tests (if any)**
   ```bash
   # Example (adjust to the project's test runner)
   pytest
   ```
6. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
7. **Push to your fork**
   ```bash
   git push origin my-feature-or-fix
   ```
8. **Open a Pull Request**
   - Go to the original repository and click "New Pull Request".
   - Provide a clear title and description of your changes.
   - Reference any related issues (e.g., `closes #123`).

## Code Style

- Use **PEP 8** style guidelines for Python code.
- Run `ruff` or `flake8` to lint your code before committing.
- Keep line lengths to a maximum of 88 characters.

## Commit Messages

- Use the present tense (“Add feature”, not “Added feature”).
- Keep the subject line under 50 characters.
- Provide a more detailed description in the body if necessary.

## Pull Request Guidelines

- Ensure that your PR is focused on a single purpose.
- Include tests for new functionality when applicable.
- Update documentation if you add or change public APIs.
- The CI pipeline will run automatically; make sure all checks pass before merging.

## Reporting Issues

If you encounter a bug or have a feature request, please open an issue with:
- A clear title.
- A description of the problem or desired feature.
- Steps to reproduce (for bugs).
- Any relevant logs or screenshots.

## Community

- Be respectful and inclusive.
- Ask questions and help others when you can.

Thank you for your contributions!
