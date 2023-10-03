# Product

## Near-Term Roadmap

- [x] **Unified Model Configuration**
  - [x] Support configuring models via CLI, Python, and config file
  - [x] Standardize on a single `--model` flag instead of separate local/fast modes
  - [ ] Enable any API or script to be used as a model

- [x] **CLI & Python Parity**
  - [x] Make all CLI functionality mirror Python API
  - [x] Eliminate inconsistencies between the two interfaces

- [x] **Conversation Management**
  - [x] Enable saving, loading, and resuming conversations as JSON
  - [x] Add undo command to return to previous user message

- [x] **Refactoring**
  - [x] Modularize codebase for easier extensions
  - [x] Separate core interpreter loop from model interfaces

- [ ] **Testing & Stability**
  - [ ] Expand test suite coverage (Note: I used `y` because Markdown checkboxes only understand `[ ]` or `[x]`)
  - [ ] Fix Windows compatibility issues
  - [ ] Resolve Code Llama integration problems

- [x] **Documentation**
  - [x] Improved docs site with examples and tutorials
  - [ ] Segmented guides based on user personas

## Long-Term Roadmap

- [x] **Open Source Model Support**
  - [x] Integrations for Claude, Mixture of Experts, Code Llama, etc.
  - [x] Allow any model with a function API to be used

- [ ] **Desktop Application**
  - [ ] Bundle Open Interpreter and Whisper into an installable app

- [ ] **Custom Fine-Tuned Model**
  - [ ] Train a model optimized specifically for code interpretation
  - [ ] Tightly aligned with Open Interpreter's capabilities

- [ ] **Non-Programmer Support**
  - [ ] No-code mode to show explanations without full code
  - [ ] Curated use cases and examples for non-developers

# Management

- [ ] **Issues**
  - [x] Labels
    - [x] Enhancements
    - [x] Bugs
  - [x] Templates
  - [x] Pin Most Common Issues with Answers
  - [ ] Close Duplicates and Redirect

- [ ] **Discussions**
  - [ ] Q&A
  - [ ] Issues That Are Q&A or Resolved Issues Should Be Moved to Discussions

- [ ] **Wiki**
  - [ ] Ensure It Is Restricted to Collaborators
  - [ ] Prefer Docs Folder, But Wiki Can Be Used for Meta Like Roadmap

- [x] **Docs**
  - [x] Create Dedicated Folder for Docs
  - [x] Add Links to Most Important Docs in README

- [x] **Discord**
  - [x] Enable Community
  - [x] Add Forum for Q&A
  - [x] Add Forum for Feature Requests/Feedback
  - [ ] GitHub Should Be Source of Truth
    - [ ] Discord Answers Should Point to GitHub Answers
    - [ ] If an Answer Does Not Exist on GitHub, It Should Be Created There
