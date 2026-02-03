# Contributing Guidelines - Adding New Rules

**Purpose**: Instructions for adding new rules, specs, and documentation to this project

---

## 📋 BEFORE ADDING NEW CONTENT

### 1. Check for Duplication
- ✅ Search existing files for similar rules
- ✅ Verify the rule doesn't already exist
- ❌ DON'T duplicate content across files

### 2. Determine Correct Location
```
Is it framework-agnostic? → detailed-docs/core/
Is it a specialized pattern? → detailed-docs/spec/
Is it documentation template? → detailed-docs/docs/
Is it framework-specific? → detailed-docs/framework/
```

### 3. Choose Correct File Type
```
Base PHP rule? → Add to existing CORE file or create new CORE-XX
Pattern/approach? → Create new SPEC-XX
Template? → Create new DOCS-XX
Laravel/Symfony? → Add to existing FRAMEWORK file
```

---

## 🆕 ADDING NEW CORE FILE

### Numbering
- Check last CORE number in `detailed-docs/core/`
- Use next sequential number (e.g., if last is 07, use 08)
- Format: `CORE-XX-descriptive-name.md`

### Template
```markdown
# [Title] - Core Rules

**Target Audience**: GitHub Copilot + Developers
**Priority**: [HIGHEST/HIGH/MEDIUM] - [When to apply]

---

## ⚠️ IMPORTANT: Do NOT Create .md Files

When implementing code, **DO NOT** automatically create markdown documentation files.

- ✅ Create code files (.php, .js, etc.)
- ❌ DON'T create .md files unless explicitly requested

---

## MANDATORY RULES (Apply Always)

### Rule 1: [Name]
```php
// Example code
```

**Apply**: [When to apply]
**Why**: [Reasoning]

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Related**: `../spec/SPEC-XX-related.md`

---
```

### Steps
1. Create file: `detailed-docs/core/CORE-XX-name.md`
2. Add content using template above
3. Update `README.md` Documentation Index
4. Update `.github/copilot-instructions.md` if rule is ALWAYS APPLY
5. Update references in related files

---

## 🆕 ADDING NEW SPEC FILE

### Numbering
- Check last SPEC number in `detailed-docs/spec/`
- Use next sequential number (e.g., if last is 02, use 03)
- Format: `SPEC-XX-descriptive-name.md`

### Template
```markdown
# [Title] - Specialized Pattern

**Target Audience**: GitHub Copilot + Developers
**Priority**: [MANDATORY/RECOMMENDED/OPTIONAL]

---

## WHEN TO USE

### Decision Tree
```
Condition? → Use this pattern
Otherwise? → Use alternative
```

---

## PATTERN STRUCTURE

### Implementation
```php
// Example implementation
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Related patterns**: `../spec/SPEC-XX-related.md`

---
```

### Steps
1. Create file: `detailed-docs/spec/SPEC-XX-name.md`
2. Add content using template above
3. Update `README.md` Documentation Index
4. Update `.github/copilot-instructions.md` if critical
5. Update references in related files

---

## 🆕 ADDING NEW DOCS FILE

### Numbering
- Check last DOCS number in `detailed-docs/docs/`
- Use next sequential number
- Format: `DOCS-XX-descriptive-name.md`

### Template
```markdown
# [Title] - Documentation Templates

**Target Audience**: Developers
**Purpose**: Templates for documenting [what]

---

## TEMPLATE 1: [Name]

```markdown
# [Template Title]

[Template content]
```

---

## USAGE

When to use: [Explanation]

---
```

### Steps
1. Create file: `detailed-docs/docs/DOCS-XX-name.md`
2. Add templates
3. Update `README.md` Documentation Index

---

## ✏️ UPDATING COPILOT-INSTRUCTIONS.MD

### When to Update
Update `.github/copilot-instructions.md` ONLY if:
- ✅ Rule is ALWAYS APPLY (mandatory, automatic)
- ✅ Rule is part of base PHP standards
- ✅ Rule is critical security/architecture
- ❌ DON'T add if rule is optional/contextual

### What to Add
```markdown
### [Section]: New Rule
```
[Condensed version - NO examples]
Apply: [When]
```

**Important**: Keep copilot-instructions.md under 400 lines

### Where to Add
- PHP Standards? → Add to "ALWAYS APPLY" section
- Architecture? → Add to "ARCHITECTURE" section
- Security? → Add to "SECURITY" section
- Optional? → Add to "SUGGEST" section

---

## 📝 UPDATING README.MD

### Add to Documentation Index

```markdown
### [Category]
- **[FILE-XX-name.md]** - Brief description
```

### Update Structure Diagram
If adding new folder:
```markdown
└── detailed-docs/
    └── new-category/
        └── NEW-01-file.md
```

---

## 🔗 UPDATING CROSS-REFERENCES

### After Adding New File

1. **Find Related Files**
   - Search for related topics in existing files
   
2. **Add References**
   ```markdown
   ## REFERENCES
   
   - **New file**: `../category/NEW-XX-file.md`
   ```

3. **Update Relative Paths**
   - From core/ to new file: `../category/NEW-XX-file.md`
   - From spec/ to new file: `../category/NEW-XX-file.md`
   - From docs/ to new file: `../category/NEW-XX-file.md`

---

## ✅ CHECKLIST FOR NEW CONTENT

Before committing:

- [ ] File uses correct numbering (sequential)
- [ ] File name follows format: `CATEGORY-XX-descriptive-name.md`
- [ ] Content uses appropriate template
- [ ] No duplication with existing files
- [ ] References section includes related files
- [ ] README.md updated with new file
- [ ] copilot-instructions.md updated (if ALWAYS APPLY)
- [ ] Cross-references added to related files
- [ ] Examples use correct syntax
- [ ] No dates or version numbers in content
- [ ] File includes "Do NOT Create .md Files" warning (if CORE)

---

## 📊 CONTENT GUIDELINES

### Writing Style
- ✅ Concise and direct
- ✅ Use decision trees for complex logic
- ✅ Include good/bad examples
- ✅ Use tables for comparisons
- ❌ Avoid long explanations
- ❌ No marketing language

### Code Examples
- ✅ Short and focused (< 20 lines)
- ✅ Use comments sparingly
- ✅ Show good ✅ and bad ❌ examples
- ❌ No full class implementations
- ❌ No framework-specific in core/

### Formatting
```markdown
# Level 1 - File Title
## Level 2 - Major Sections
### Level 3 - Subsections

**Bold**: For emphasis
`code`: For inline code/filenames
```code block```: For multi-line code
```

---

## 🚫 COMMON MISTAKES TO AVOID

### ❌ DON'T
- Add dates or version numbers
- Duplicate content across files
- Use wrong numbering sequence
- Add framework-specific rules to core/
- Make copilot-instructions.md too long (max 400 lines)
- Forget to update README.md
- Skip cross-references

### ✅ DO
- Keep files focused and single-purpose
- Use consistent formatting
- Include decision trees
- Add practical examples
- Reference related files
- Update all indexes
- Test that references work

---

## 🔄 REFACTORING EXISTING CONTENT

### When to Refactor
- Content is duplicated across files
- File is too long (> 800 lines)
- Rules conflict with each other
- Numbering is incorrect

### How to Refactor
1. Create new file with correct content
2. Update all references to old file
3. Delete old file
4. Update README.md
5. Update copilot-instructions.md if needed

---

## 📞 QUESTIONS?

### Check First
1. Is there a similar file already?
2. Does README.md explain the structure?
3. Have you read existing files in the category?

### Still Unsure?
- Review existing files for patterns
- Check copilot-instructions.md for critical rules
- Consult with team

---

## 🎯 EXAMPLES

### Example 1: Adding API Design Rules

**Decision**: Specialized pattern → SPEC file

**File**: `detailed-docs/spec/SPEC-03-api-design.md`

**Updates needed**:
1. Create SPEC-03-api-design.md
2. Update README.md → Add to "Specialized Patterns"
3. Evaluate if critical → Update copilot-instructions.md
4. Add reference in CORE-01-php-standards.md
5. Add reference in FRAMEWORK-laravel.md (REST APIs)

---

### Example 2: Adding Database Design Rules

**Decision**: Specialized pattern → SPEC file

**File**: `detailed-docs/spec/SPEC-04-database-design.md`

**Updates needed**:
1. Create SPEC-04-database-design.md
2. Update README.md → Add to "Specialized Patterns"
3. DON'T update copilot-instructions.md (not always apply)
4. Add reference in CORE-07-performance.md (indexes)
5. Add reference in SPEC-01-error-handling.md (DB exceptions)

---

### Example 3: Adding Property Hooks (PHP 8.4+)

**Decision**: Base PHP rule → Add to existing CORE file

**File**: Update `detailed-docs/core/CORE-01-php-standards.md`

**Updates needed**:
1. Add section to CORE-01 (don't create new file)
2. Update copilot-instructions.md → Add to "ALWAYS APPLY"
3. Add examples of property hooks
4. No README update needed (file already listed)

---

## 🔍 VALIDATION BEFORE COMMIT

### Check File Structure
```powershell
# List all files to verify numbering
Get-ChildItem detailed-docs -Recurse -Filter "*.md" | Sort-Object FullName
```

### Check for Duplication
```powershell
# Search for duplicated content
Select-String -Path "detailed-docs\**\*.md" -Pattern "your-rule-text"
```

### Verify Links
```powershell
# Check that referenced files exist
# Manually verify relative paths work
```

### Check Line Count (copilot-instructions.md)
```powershell
# Should be under 500 lines
(Get-Content .github\copilot-instructions.md | Measure-Object -Line).Lines
```

---

## 🎓 BEST PRACTICES

1. **One Topic Per File**: Don't mix unrelated rules
2. **Clear Numbering**: Always use next sequential number
3. **Cross-Reference**: Link related files
4. **Update Everything**: README, copilot-instructions, cross-refs
5. **Test References**: Verify all links work
6. **Keep It Short**: Detailed docs can be long, copilot-instructions must be short
7. **No Duplication**: Each rule exists in ONE place only

---

**Keep this project organized and efficient!** 🚀
