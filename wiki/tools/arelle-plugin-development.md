---
title: Arelle Plugin Development
date: 2026-04-12
tags: [arelle, xbrl, plugin, development, hooks, python]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Python-API-Tutorial]], [[Formula-Asersi-XBRL]], [[Inline-XBRL]]
---

# Arelle Plugin Development

**Summary:** Arelle memiliki plugin architecture yang extensible. Developer bisa menambahkan custom validation rules, exporters, import loaders, dan hooks untuk use case spesifik — termasuk IDX Taxonomy 2020 specific plugins.

## Plugin Structure

### Minimal Plugin

```
my_plugin/
├── __init__.py
└── plugingnr.py   # Must start with "plugingnr"
```

### plugingnr.py

```python
from arelle.Plugin import PluginValidationUtils

__pluginInfo__ = {
    "name": "My Custom Plugin",
    "version": "1.0",
    "description": "Custom XBRL validation for IDX",
    "author": "Author Name",
    "license": "Apache 2.0",
    "import": None,
    "classes": [
        PluginValidationUtils
    ],
}
```

---

## Plugin Installation

### User-level Install

```bash
# Install from directory
arelleCmdLine --plugin "C:\path\to\my_plugin"

# Install from zip
arelleCmdLine --plugin "my_plugin.zip"
```

### Programmatic Install

```python
from arelle import CntlrCmdLine

controller = CntlrCmdLine()
controller.run([
    "--plugin", "/path/to/plugin",
    "--file", "instance.xml"
])
```

### Discovery Location

Arelle auto-discovers plugins from:
- `arelle/plugin/` (built-in)
- User's plugin directory
- Paths specified via `--plugin`

---

## Validation Plugins

### Creating a Validation Plugin

```python
from arelle.Plugin import PluginValidationUtils
from arelle.ModelValue import qname

def disoverTestcasesPlugin(valModel, *args, **kwargs):
    modelXbrl = valModel.modelXbrl
    cntlr = valModel.modelXbrl.modelManager

    class IDXValidation(PluginValidationUtils):
        name = "/LODE/IDX Validation"

        def __init__(self, *args, **kwargs):
            super().__init__(*args, **kwargs)

        @classmethod
        def getCode(cls, arcElement):
            return "IDX:custom-check"

        def run(self, modelXbrl, *args, **kwargs):
            errors = []
            # Check all facts
            for fact in modelXbrl.facts:
                # Custom rule: negative revenue not allowed
                if "Revenue" in str(fact.concept.name):
                    if float(fact.value) < 0:
                        errors.append(
                            f"Negative revenue: {fact.value}"
                        )
            return errors

    return IDXValidation()
```

### Registering Validation Rules

```python
class IDXAssertionSet:
    name = "/IDX/AssertionSet"

    @staticmethod
    def disoverTestcases(valModel):
        # Register custom assertions
        return [
            ("IDX:balance-sheet-check", "Balance sheet check"),
            ("IDX:context-check", "Context validity check"),
        ]
```

---

## Hook System

Arelle provides lifecycle hooks that plugins can intercept:

### Available Hooks

| Hook | When Called | Use Case |
|------|------------|----------|
| `CntlrCmdLine.prematter` | Before processing | Modify command line args |
| `CntlrCmdLine.run` | During execution | Custom processing |
| `ModelXbrl.load` | After file load | Modify loaded data |
| `ModelXbrl.save` | Before save | Transform output |
| `val.prematter` | Before validation | Setup custom validators |
| `val.run` | During validation | Custom rule execution |

### Hook Example

```python
def idxCntlrHook(cntlr, *args, **kwargs):
    """Called on every CntlrCmdLine run."""
    # Modify model after load
    cntlr.modelXbrl.myCustomAttr = "custom-value"
    return None

__pluginInfo__ = {
    "name": "IDX Controller Hook",
    "hooks": {
        "CntlrCmdLine.run": idxCntlrHook,
    }
}
```

---

## IDX-Specific Plugin Example

```python
"""
IDX Taxonomy 2020 Plugin for Arelle
Adds IDX-specific validation and IDXnet submission support.
"""
from arelle.Plugin import PluginValidationUtils
from arelle.ModelValue import qname
from arelle import ModelXbrl

__pluginInfo__ = {
    "name": "IDX Taxonomy 2020 Plugin",
    "version": "1.0",
    "description": "Validation and utilities for IDX Taxonomy 2020",
    "license": "Apache 2.0",
    "import": None,
    "classes": [PluginValidationUtils],
}

def idxTaxonomyLoader(modelXbrl, mapping):
    """Load IDX Taxonomy 2020 specific extensions."""
    if modelXbrl.isCustomLinkrole(modelXbrl):
        # Handle IDX custom linkroles
        pass

def idxFactValidator(modelXbrl):
    """Validate facts against IDX taxonomy rules."""
    errors = []

    for fact in modelXbrl.facts:
        concept = fact.concept

        # IDX Rule: CALK accounts must have disclosures
        if concept.isItem and concept.balance:
            if concept.name.startswith("idx:CALK"):
                # Check if note exists
                if not hasDisclosureNote(modelXbrl, fact):
                    errors.append(f"CALK missing note: {concept.name}")

    return errors

def hasDisclosureNote(modelXbrl, fact):
    """Check if fact has a corresponding note."""
    for rel in modelXbrl.relationshipSet(
        "http://www.xbrl.org/2009/role/disclosureNote",
        fact.concept
    ):
        if rel.target == fact:
            return True
    return False
```

---

## Packaging a Plugin

### As Directory

```bash
my_idx_plugin/
├── __init__.py
├── plugingnr.py      # Main plugin code
├── config.py         # Optional config
└── readme.md
```

### As ZIP

```bash
zip -r my_idx_plugin.zip my_idx_plugin/
```

Install via: `arelleCmdLine --plugin my_idx_plugin.zip`

### With Entry Points (setup.py)

```python
from setuptools import setup

setup(
    name="arelle-idx-plugin",
    version="1.0",
    packages=["idx_plugin"],
    entry_points={
        "arelle.plugins": [
            "idx-plugin=idx_plugin.plugingnr:pluginInfo",
        ]
    }
)
```

---

## Testing Plugins

### Local Test Script

```python
from arelle import CntlrCmdLine

# Test plugin in isolation
controller = CntlrCmdLine()
result = controller.run([
    "--plugin", "/path/to/my/plugin",
    "--file", "test_instance.xml",
    "--validate",
    "--testonly",  # Dry run
])

print(f"Exit code: {result}")
```

### Integration with CI/CD

```bash
#!/bin/bash
# GitHub Actions example
- name: Validate XBRL with Arelle IDX Plugin
  run: |
    pip install arelle
    arelleCmdLine \
      --plugin "./plugins/idx-validator" \
      --file "./test/data/instance.xml" \
      --validate \
      --testReport ./report.xml
```

---

## Related

- [[Arelle]] — Entity page
- [[Arelle-Python-API-Tutorial]] — API tutorial
- [[Formula-Asersi-XBRL]] — IDX formula assertions
- [[Inline-XBRL]] — iXBRL processing
- [[Odoo-XBRL-Integration]] — Integration roadmap

## Sources

- [Arelle Plugin Development](https://arelle.readthedocs.io/en/latest/plugins/development/development.html)
- [Arelle Hooks Reference](https://arelle.readthedocs.io/en/latest/plugins/development/hooks.html)
- [Arelle Validation Plugin](https://arelle.readthedocs.io/en/latest/plugins/development/validation.html)
