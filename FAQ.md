# FAQ

## Why are commits created in two phases?

When a work session ends, there's a potential circular dependency if you try to track the commit containing documentation inside the documentation itself:

- You need the code commit hash to document what was changed
- But the work session summary file itself needs to be added to the commit
- That commit hash can't be known until after the file is created and committed, so you're unable to reference the commit inside the documentation

**Solution**: Work sessions document code commits only. The work session summary references the code commit (which is known), and the documentation files (work session summary + CHANGELOG) are committed separately as a housekeeping step. This avoids self-reference.
