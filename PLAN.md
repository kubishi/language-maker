Yaduha is a type-safe, AI-powered Python framework for structured language translation that combines Large Language Models with formal linguistic grammars to guarantee grammatically correct outputs. It implements LLM-assisted rule-based machine translation (LLM-RBMT) specifically designed for low-resource and endangered languages like Owens Valley Paiute, requiring only a lexicon and grammatical rules rather than parallel text corpora. The framework provides multiple translation strategies (pipeline-based and agentic), type-safe tool frameworks, and automatic back-translation verification for quality assurance.

My goal: to create tools for people to use our translation tools on their own data, making it easy for them to model their own language. We need to make it easy for people to "install" their own languages (separate python packages of a specific format) and then use them with our translation tools. People can host their own repositories on whatever git hosting service they want (even a self-deployed) one. Once they install their language package, they can use our translation tools.

We will also want tools to help them develop their own language packages:
- quickstart, etc.
- MCP server so they can create/retrieve/update/delete their language data (sentence types, vocabulary, etc.) in a user-friendly way. Would include prompts/skills for adding support for more sentence structures
- Tests to make sure their language is working correctly (unit tests, auto-generating example sentences and asking user to verify correctness, etc.)

## Tech Stack Decision

**Python core + TypeScript web**: Maintain Python for translation logic (LLM integration, linguistic processing, Pydantic models) while building TypeScript web platform. This avoids rewriting working code, allows for better LLM ecosystem integration, and enables a clean separation between core tools and user interface.

---

## Phased Development Plan

### Phase 1: Language Package Format & Installation (4-6 weeks)

#### 1.1 Language Package Specification

A language package is a self-contained Python package that extends Yaduha with support for a new language. **Only requirement: Sentence types that inherit from Yaduha's Sentence class.**

Minimal recommended structure:

```
my-language/
├── README.md                    # Language overview, contact info
├── pyproject.toml              # Python package metadata
├── LICENSE
└── my_language/                # Main package directory
    ├── __init__.py             # Export sentence types and metadata
    └── sentence_types.py       # (or any structure you want)
```

That's it. Everything else is optional and can be organized however the language creator prefers.

#### 1.2 Core Requirement: Sentence Types

The **only mandatory requirement** is that a language package defines and exports sentence types (Pydantic models extending Yaduha's `Sentence` class):

```python
# my_language/__init__.py
from yaduha.language import Sentence

class SubjectVerbSentence(Sentence):
    """SV structure: Subject performs action"""
    subject: str  # Field name and type are up to the language creator
    verb: str

    def __str__(self) -> str:
        return f"{self.subject} {self.verb}"

    @classmethod
    def get_examples(cls):
        """Few-shot examples for LLM (optional but recommended)"""
        return [
            ("I sleep", SubjectVerbSentence(subject="nüü", verb="üwi")),
            ("You run", SubjectVerbSentence(subject="üü", verb="mipi")),
        ]

class SubjectVerbObjectSentence(Sentence):
    """SVO structure"""
    subject: str
    verb: str
    object: str

    def __str__(self) -> str:
        return f"{self.subject} {self.verb} {self.object}"

    @classmethod
    def get_examples(cls):
        return []

# Export sentence types
__all__ = ["SubjectVerbSentence", "SubjectVerbObjectSentence"]
```

That's it. Just export the sentence types and you're done.

#### 1.3 Metadata via pyproject.toml

Language metadata goes in `pyproject.toml` (standard Python package convention):

```toml
[project]
name = "yaduha-ovp"
version = "1.0.0"
description = "Owens Valley Paiute language package for Yaduha"
authors = [
    {name = "Your Name", email = "your.email@example.com"}
]
license = {text = "CC-BY-4.0"}

[tool.yaduha]
# Language-specific metadata (all optional)
language_name = "Owens Valley Paiute"
language_code = "ovp"
language_family = "Uto-Aztecan"
region = "California, USA"
native_speakers = 10
description = "A Uto-Aztecan language spoken in California"
```

`LanguageLoader.get_metadata()` will automatically parse `pyproject.toml` to retrieve this information. No extra files needed.

#### 1.4 Organizing Your Language (Suggestions, Not Requirements)

If you want to organize vocabulary, grammar rules, or other data, use whatever format makes sense:

```python
# Example: organize vocabulary however you want
# my_language/vocab.py
NOUNS = {
    "dog": "tipa",
    "water": "kupi",
    "mountain": "uma",
}

VERBS = {
    "sleep": "üwi",
    "run": "mipi",
}

# my_language/sentence_types.py
from yaduha.language import Sentence
from my_language.vocab import NOUNS, VERBS

class SubjectVerbSentence(Sentence):
    subject: str
    verb: str

    def __str__(self) -> str:
        return f"{self.subject} {self.verb}"
```

Or use classes, JSON, YAML, databases, whatever works. Yaduha doesn't care.

#### 1.5 Package Installation & Discovery

**1.5.1 Installation**

Language packages are standard Python packages (using standard `pip`):

```bash
# From PyPI with naming convention: yaduha-{language-code}
pip install yaduha-ovp

# From GitHub
pip install git+https://github.com/kubishi/yaduha-ovp

# From local directory
pip install ./my-language-package
```

**1.5.2 Language Registry (Optional)**

Yaduha maintains a simple registry of published packages (in the main repo):

```yaml
# yaduha/registry/languages.yaml
packages:
  - name: "Owens Valley Paiute"
    code: "ovp"
    package: "yaduha-ovp"
    repository: "https://github.com/kubishi/yaduha-ovp"
    author: "Jared Coleman"
```

(Just for discoverability; packages don't need to be in the registry to work)

**Note**: In Phase 4, this registry will evolve to connect with the National Data Platform, allowing language communities to publish their packages to a broader network for discovery and integration.

#### 1.6 Language Class & Entrypoints

Instead of naming conventions, language packages register via Python entrypoints in `pyproject.toml`:

```toml
[project.entry-points."yaduha.languages"]
ovp = "ovp:language"  # Points to a Language instance
```

Language packages define a `Language` class that wraps their sentence types:

```python
# ovp/__init__.py
from yaduha.language import Language, Sentence

class SubjectVerbSentence(Sentence):
    # ... sentence definition ...
    pass

class SubjectVerbObjectSentence(Sentence):
    # ... sentence definition ...
    pass

# Create language instance
language = Language(
    code="ovp",
    name="Owens Valley Paiute",
    sentence_types=(SubjectVerbSentence, SubjectVerbObjectSentence),
)
```

The `Language` class (in core Yaduha) is minimal:

```python
# yaduha/language/language.py
from typing import Tuple, Type

class Language:
    """Container for a language's sentence types and metadata"""

    def __init__(
        self,
        code: str,
        name: str,
        sentence_types: Tuple[Type['Sentence'], ...],
    ):
        self.code = code
        self.name = name
        self.sentence_types = sentence_types

    def __repr__(self) -> str:
        return f"Language(code={self.code}, types={len(self.sentence_types)})"
```

**Note**: A single language package repository can contain multiple languages. For example, a `yaduha-uto-aztecan` package could export multiple related languages via different entrypoints.

#### 1.6.1 Code Quality Standards

All code in Phase 1 must meet these standards:

- **Type Hints**: Every function parameter and return type must be fully typed (no `Any` unless unavoidable)
- **Linting**: Must pass `pylint` with strict settings (no warnings)
- **Testing**: Must have pytest test coverage with 90%+ line coverage
- **Type Checking**: Must pass `mypy --strict`
- **Documentation**:
  - All public classes/functions must have docstrings
  - Complex logic should have explanatory comments
  - Keep docstrings concise (1-2 sentences for simple functions)
- **Code Simplicity**:
  - Favor readability over cleverness
  - Keep functions small and focused
  - Avoid over-abstraction
  - Delete unused code immediately, don't leave TODOs

This applies to all code in both the core Yaduha repo and language packages.

#### 1.7 Language Loader

Core Yaduha includes a `LanguageLoader` that discovers languages via entrypoints and reads metadata from `pyproject.toml`:

```python
# yaduha/loader.py
import importlib.metadata
import tomllib
from pathlib import Path
from typing import Optional

class LanguageLoader:
    """Load languages via entrypoints from installed language packages"""

    @staticmethod
    def load_language(language_code: str) -> 'Language':
        """
        Load a language by code via entrypoints.

        Looks for: [project.entry-points."yaduha.languages"] in installed packages

        Raises LanguageNotFoundError if not found
        """
        try:
            entry_points = importlib.metadata.entry_points()
            yaduha_languages = entry_points.select(group="yaduha.languages")

            for ep in yaduha_languages:
                language = ep.load()
                if language.code == language_code:
                    return language

            raise LanguageNotFoundError(f"Language '{language_code}' not found")
        except Exception as e:
            raise LanguageNotFoundError(f"Failed to load language '{language_code}': {e}")

    @staticmethod
    def list_installed_languages() -> list['Language']:
        """List all installed language packages (via entrypoints)"""
        try:
            entry_points = importlib.metadata.entry_points()
            yaduha_languages = entry_points.select(group="yaduha.languages")

            languages = []
            for ep in yaduha_languages:
                try:
                    language = ep.load()
                    languages.append(language)
                except Exception:
                    continue

            return languages
        except Exception:
            return []

    @staticmethod
    def get_metadata(language_code: str) -> dict:
        """Get metadata from language package's pyproject.toml"""
        try:
            language = LanguageLoader.load_language(language_code)

            # Find the package that provides this language
            entry_points = importlib.metadata.entry_points()
            yaduha_languages = entry_points.select(group="yaduha.languages")

            for ep in yaduha_languages:
                if ep.load().code == language_code:
                    # Get the package's pyproject.toml
                    dist = importlib.metadata.distribution(ep.value.split(":")[0].split(".")[0])
                    # Read metadata from [tool.yaduha] section if available
                    # (This would require parsing the original pyproject.toml)
                    return {}
        except Exception:
            return {}

    @staticmethod
    def validate_language(language_code: str) -> tuple[bool, list[str]]:
        """
        Validate that a language package is properly implemented.

        Checks:
        - Language loads successfully
        - Has sentence types
        - Each type has __str__ method
        - Each type has get_examples() classmethod
        - Examples are valid instances
        - Sentence types are proper Pydantic models

        Returns: (is_valid, error_messages)
        """
        errors = []

        try:
            language = LanguageLoader.load_language(language_code)

            if not language.sentence_types:
                errors.append("Language has no sentence types")
                return (False, errors)

            for sentence_type in language.sentence_types:
                # Check 1: Has __str__ method
                if not hasattr(sentence_type, '__str__') or sentence_type.__str__ is Sentence.__str__:
                    errors.append(f"{sentence_type.__name__} missing custom __str__ method")

                # Check 2: Has get_examples classmethod
                if not hasattr(sentence_type, 'get_examples'):
                    errors.append(f"{sentence_type.__name__} missing get_examples() method")
                else:
                    # Check 3: Examples are valid
                    try:
                        examples = sentence_type.get_examples()
                        if not isinstance(examples, list):
                            errors.append(f"{sentence_type.__name__}.get_examples() should return list")

                        for i, (english, instance) in enumerate(examples):
                            if not isinstance(instance, sentence_type):
                                errors.append(f"{sentence_type.__name__} example {i} has wrong type")
                            # Verify __str__ works
                            str_result = str(instance)
                            if not str_result:
                                errors.append(f"{sentence_type.__name__} example {i} produces empty string")
                    except Exception as e:
                        errors.append(f"{sentence_type.__name__} examples validation failed: {e}")

                # Check 4: Can be instantiated (Pydantic validation)
                try:
                    # Try to create an empty instance to check schema
                    sentence_type.model_fields
                except Exception as e:
                    errors.append(f"{sentence_type.__name__} is not a valid Pydantic model: {e}")

        except LanguageNotFoundError as e:
            errors.append(str(e))
        except Exception as e:
            errors.append(f"Failed to validate language: {e}")

        return (len(errors) == 0, errors)
```

#### 1.7 CLI Tools for Language Management

```bash
# List installed languages
yaduha languages list

# Show language metadata (if available)
yaduha languages info ovp

# Validate a language package is properly implemented
yaduha languages validate ovp

# Show available languages in registry
yaduha languages search
yaduha languages search --query "Paiute"
```

#### 1.8 Integration with Yaduha Core

Users can now use installed languages directly:

```python
from yaduha import LanguageLoader
from yaduha.translator.pipeline import PipelineTranslator
from yaduha.agent.openai import OpenAIAgent

# Load sentence types from installed language package
sentence_types = LanguageLoader.load_language("ovp")

# Use them with translator
translator = PipelineTranslator(
    agent=OpenAIAgent(model="gpt-4o-mini"),
    SentenceType=sentence_types
)

result = translator("The dog is sleeping")
```

Or with a convenience constructor:

```python
# Shorthand: load directly by language code
translator = PipelineTranslator.from_language(
    "ovp",
    agent=OpenAIAgent(model="gpt-4o-mini")
)
```

#### 1.9 Implementation Steps

**Step 1: Core Language Class & Loader (with tests)**
- [ ] Implement `Language` class in `yaduha/language/language.py`
  - Write pytest tests for Language initialization and validation
- [ ] Implement `LanguageLoader` class in `yaduha/loader.py`
  - `load_language(code)` - load via entrypoints
  - `list_installed_languages()` - discover all languages
  - `validate_language(code)` - comprehensive validation
  - Write pytest tests for each method (mock entrypoints)
- [ ] Implement `PipelineTranslator.from_language(code, agent)` convenience method
  - Write pytest tests
- [ ] Create custom exceptions: `LanguageNotFoundError`, `LanguageValidationError`

**Step 2: CLI Commands**
- [ ] Add CLI group `yaduha languages` with subcommands:
  - `list` - show installed languages
  - `info CODE` - show language details
  - `validate CODE` - validate language implementation
  - `search [--query TEXT]` - search registry
- [ ] Write CLI tests

**Step 3: Move OVP to Separate Repository**
- [ ] Create new repo `kubishi/yaduha-ovp` using `gh repo create`
- [ ] Move all `yaduha/language/ovp/` code to new repo
- [ ] Create `ovp/__init__.py` that defines `language` instance using `Language` class
- [ ] Add entrypoint to `pyproject.toml`:
  ```toml
  [project.entry-points."yaduha.languages"]
  ovp = "ovp:language"
  ```
- [ ] Push to GitHub
- [ ] Remove `yaduha/language/ovp/` from main Yaduha repo

**Step 4: Integration Testing**
- [ ] Install yaduha-ovp package locally: `pip install git+https://github.com/kubishi/yaduha-ovp`
- [ ] Write integration tests:
  - `test_ovp_can_be_loaded()` - LanguageLoader discovers it
  - `test_ovp_can_be_validated()` - passes validation
  - `test_ovp_with_pipeline_translator()` - can translate with it
  - `test_ovp_with_from_language()` - convenience method works
- [ ] Test with real translations end-to-end
- [ ] Verify `yaduha languages list` shows OVP

**Step 5: Documentation & Registry**
- [ ] Write "Creating a Language Package" guide (1-2 pages)
  - Show Language class pattern
  - Explain entrypoints
  - Provide minimal example
- [ ] Create language registry YAML in main repo
- [ ] Add OVP to registry
- [ ] Update existing Yaduha docs to reference new system

#### 1.10 Deliverables for Phase 1

- [ ] `Language` class with tests
- [ ] `LanguageLoader` class with tests
- [ ] CLI commands with tests
- [ ] `PipelineTranslator.from_language()` with tests
- [ ] Remove OVP from main Yaduha repo
- [ ] New `kubishi/yaduha-ovp` repository with entrypoint
- [ ] Integration tests (end-to-end)
- [ ] "Creating a Language Package" documentation
- [ ] Language registry YAML file

---

### Phase 2: Developer Tools (4-6 weeks)

- `yaduha init` quickstart wizard for new languages
- MCP server for CRUD operations on language data (sentence types, vocab)
- Basic testing framework (unit tests, sentence generation verification)
- Deliverable: Non-technical users can interactively build language packages

### Phase 3: Web Platform MVP (8-10 weeks)

- GitHub OAuth authentication
- Language package management UI
- Translation tool UI (input → output → verify)
- GitHub integration (clone/push language package repos)
- Deliverable: Users can manage their languages and run translations in one place

### Phase 4: Federation & Platform Expansion (ongoing)

- Multi-git-hosting support (GitLab, Gitea, etc.)
- National Data Platform integration hooks
- Fine-grained access control
- Public instance deployment