# SKILLS.md

## Code Adjustments

### General Principles

- **Isolated Changes**: Every code adjustment must be isolated and focused on a single concern. Do not combine unrelated changes in a single edit.
- **Minimal Scope**: Make the smallest possible change that addresses the requirement. Avoid refactoring or restructuring code unless explicitly required.
- **Preserve Existing Behavior**: Changes must not alter existing functionality unless that is the explicit goal of the adjustment.
- **Follow Existing Patterns**: Use the same coding style, patterns, and conventions already present in the codebase.
- **No Invention**: Do not create new components, modules, or abstractions that do not already exist in the repository.

### Change Process

1. **Understand the Context**: Read the relevant files to understand the existing implementation before making changes.
2. **Identify the Minimal Change**: Determine the smallest edit that achieves the desired outcome.
3. **Implement the Change**: Apply the change using the edit or multi_edit tools.
4. **Verify the Change**: Ensure the change compiles and does not introduce syntax errors.
5. **Run Tests**: Execute the test suite to verify the change does not break existing tests.
6. **Add or Extend Tests**: If the change introduces new behavior or modifies existing behavior, add or extend unit tests accordingly.

### Unit Testing

- **Test Coverage**: Every code adjustment must be accompanied by appropriate unit tests.
- **Extend Existing Tests**: If a test file already exists for the modified code, extend the existing test class or add new test methods.
- **Create New Tests**: If no test file exists for the modified code, create a new test file following Django's testing conventions.
- **Test Naming**: Use descriptive test method names that clearly indicate what is being tested.
- **Test Isolation**: Each test must be independent and not rely on the state of other tests.
- **Run All Tests**: After making changes, run the complete test suite using `uv run python manage.py test`.

### Testing Commands

- Run all tests: `uv run python manage.py test`
- Run specific app tests: `uv run python manage.py test <app_name>`
- Run specific test class: `uv run python manage.py test <app_name>.tests.<TestClass>`
- Run specific test method: `uv run python manage.py test <app_name>.tests.<TestClass>.test_method`

### Change Verification

After every code adjustment:
1. Run the linter to ensure no linting violations (see Linting section).
2. Run the test suite to ensure all tests pass.
3. Start the development server: `uv run python manage.py runserver`
4. Access all known pages of the application to verify they work correctly.
5. Test error pages by accessing invalid URLs to ensure proper error handling.

## Linting

### Linter Configuration

This project uses **ruff** as the linter and formatter. The configuration is defined in `pyproject.toml`:

- **Line Length**: 120 characters
- **Target Python Version**: Python 3.12+
- **Enabled Rules**:
  - `E`: pycodestyle (error checking)
  - `F`: Pyflakes (detecting various errors)
  - `I`: isort (import sorting)
  - `B`: flake8-bugbear (detecting common bugs)
  - `UP`: pyupgrade (modernizing Python syntax)

### Linting Requirements

- **Every Code Adjustment Must Pass Linting**: Before considering a code adjustment complete, the linter must report no violations.
- **Automatic Linting Check**: After each code change, run the linter to verify compliance.
- **Fix All Violations**: If the linter reports any violations, fix them immediately before proceeding.
- **No Exceptions**: Do not commit or consider a change complete if it has linting violations.

### Linting Commands

- Check for linting issues: `uv run ruff check .`
- Automatically fix linting issues: `uv run ruff check --fix .`
- Format code according to ruff's rules: `uv run ruff format .`
- Check specific file: `uv run ruff check <file_path>`
- Format specific file: `uv run ruff format <file_path>`

### Linting Workflow

1. **Before Making Changes**: Run `uv run ruff check .` to establish a baseline of the current code state.
2. **After Making Changes**: Run `uv run ruff check .` to verify no new violations were introduced.
3. **If Violations Exist**: Run `uv run ruff check --fix .` to automatically fix fixable issues.
4. **Manual Fixes**: For issues that cannot be automatically fixed, manually correct them to comply with ruff's rules.
5. **Final Verification**: Run `uv run ruff check .` again to ensure all violations are resolved.
6. **Format Code**: Run `uv run ruff format .` to ensure consistent code formatting.

### Common Linting Issues

- **Import Order**: Imports must be sorted correctly (standard library, third-party, local imports).
- **Line Length**: No line should exceed 120 characters.
- **Unused Imports**: Remove any import statements that are not used in the file.
- **Unused Variables**: Remove any variable assignments that are never used.
- **Syntax Modernization**: Use modern Python syntax (e.g., f-strings instead of % formatting or .format()).
- **Code Style**: Follow PEP 8 style guidelines as enforced by ruff.

### Pre-Commit Checklist

Before considering any code adjustment complete, verify:
- [ ] Code change is minimal and isolated
- [ ] No linting violations: `uv run ruff check .` passes
- [ ] Code is formatted: `uv run ruff format .` has been run
- [ ] All unit tests pass: `uv run test` succeeds
- [ ] New or modified functionality has corresponding tests
- [ ] Application runs without errors
- [ ] All accessible pages work correctly
