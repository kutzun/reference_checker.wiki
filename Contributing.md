Thank you for considering a contribution. Reference Checker is a small project, and every useful bug report, feature suggestion, or documentation improvement helps.

---

## Ways to contribute

- **Report a bug** — if something does not work as expected.
- **Suggest a feature** — if you find a real limitation the tool should address.
- **Improve the documentation** — correct errors, clarify wording, add examples.
- **Add a language profile** — if you work with a language other than English or Turkish.
- **Submit a pull request** — for code, tests, or documentation.

---

## Reporting a bug

Open an issue on the [Issues](https://github.com/kutzun/reference_checker/issues) page and include:

1. **What you did** — the steps to reproduce the problem.
2. **What you expected** — what should have happened.
3. **What actually happened** — including any error message.
4. **The app version** — shown in the **About** tab, or in the terminal if running from source.
5. **A sample manuscript** — if the problem is about parsing or citation detection. Redact anything sensitive. Even a five-line example helps.

If the problem involves a specific citation or reference, paste that exact line. The exact wording matters.

---

## Suggesting a feature

Open an issue and describe:

1. **The problem you are trying to solve.** Not the feature itself — the underlying need.
2. **How you currently work around it.**
3. **Why existing features are not sufficient.**

Feature requests that describe a real workflow limitation are much easier to act on than abstract feature ideas.

> **A note on scope.** The tool is considered feature-complete for its stated purpose. New features are added only when a real user reports a real limitation. This is deliberate — it keeps the tool maintainable and predictable.

---

## Adding a language profile

The Internal Check supports language profiles for narrative citations. Adding a new language means adding one block of data to:

```
src/internal_check/profiles/__init__.py
```

A profile has four fields:

| Field | Purpose | Example (German) |
|---|---|---|
| `conjunctions` | Author-list conjunctions | `und`, `&` |
| `et_al_markers` | "et al." equivalents | `et al.`, `u. a.` |
| `narrative_leading` | Phrases before the author | `nach`, `laut`, `gemäß` |
| `narrative_trailing` | Phrases after the year | `zufolge` |

Example:

```python
GERMAN = CitationProfile(
    name="de",
    conjunctions=frozenset({"und", "&"}),
    et_al_markers=frozenset({"et al.", "u. a."}),
    narrative_leading=frozenset({"nach", "laut", "gemäß"}),
    narrative_trailing=frozenset({"zufolge"}),
)
```

Then add it to the `PROFILES` lookup at the bottom of the same file, and to the dropdown options in `src/gui/app.py`.

Submit your profile with a few test sentences that demonstrate it working. A short test file is ideal.

---

## Submitting a pull request

### Before you start

- Open an issue first for anything larger than a small fix. This avoids duplicated effort.
- Check that the change is within the project's scope. See **Suggesting a feature** above.

### Working on a change

1. Fork the repository.
2. Create a branch with a descriptive name, for example `fix/author-parsing` or `feature/german-profile`.
3. Make your changes in small, focused commits.
4. Write tests for anything that changes behavior.
5. Run the full test suite before submitting.

```bash
python -m pytest tests -q
```

All tests must pass.

### Commit style

Use short, imperative commit messages, optionally with a scope prefix:

```
fix(extractor): handle lowercase surname particles
feat(internal_check): add German language profile
docs: clarify language profile selection
```

### Submitting

1. Push your branch to your fork.
2. Open a pull request against `main`.
3. Describe what changed and why.
4. Link the issue if there is one.

Pull requests that include tests and a clear description are reviewed and merged fastest.

---

## Code standards

The project follows the standards defined in `docs/CODING_STANDARDS.md`. In short:

- **Python 3.12+**.
- **Black** for formatting (line length 88).
- **Ruff** for linting.
- **Type hints** on all public functions.
- **Dataclasses** or Pydantic models for data structures.
- **One responsibility per module.**
- **Docstrings** on public functions and classes.

If your editor supports Black and Ruff, enable them and format on save. If not, run them manually before submitting:

```bash
black src tests
ruff check src tests
```

---

## Tests

Every new behavior needs a test. Tests live in `tests/` and follow the `test_<module>.py` naming convention.

Tests should:

- Be deterministic. No network calls, no external dependencies.
- Cover the happy path and at least one edge case.
- Fail with a clear message if the behavior regresses.

Mock external services. The repository already includes mocks for the verification providers.

---

## Documentation

If your change affects behavior users see, update the relevant page in this wiki or in `docs/`. The wiki and the code are expected to stay in sync.

---

## Licence

By contributing, you agree that your contributions are released under the same MIT Licence as the project.

---

## Related pages

- [[Language Profiles]] — how profiles work
- [[Internal Check Explained]] — what the internal check does
- [[Troubleshooting]] — before opening a bug report