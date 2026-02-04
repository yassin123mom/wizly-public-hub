# Wizly Documentation Repository

Welcome to **Wizly**, your AI-powered prompt wizard for terminal-based workflows.  
This repo contains **full setup instructions, CLI usage, experiences, errors & solutions, and prompt tips**.

---

##  Table of Contents

- [About](#about)  
- [Setup](#setup)  
- [Errors & Solutions](#errors--solutions)  
- [Prompts Examples](#prompts-examples)  
- [Contributing](#contributing)  
- [License](#license)

- Sorry if links is not working

---

##  About

Wizly is a **terminal-first AI tool** that helps coders refine their prompts, ask clarifying questions, and get perfect AI outputs.  

Key Features:  
- Terminal-based CLI (no UI required)  
- Auth via GitHub on wizly.sh  
- Automatic API token generation  
- Prompt refinement with detailed questioning  

---

##  Setup

Follow these steps to get Wizly running in your terminal:

1. **Create an account**  
   Go to [wizly.sh](https://wizly.sh) and sign up using GitHub.

2. **Install the CLI**  
   Run the install command from the terminal (copy from the website):

   ```bash
   npx i -g wizly
3. **Authinticate**
   ```bash
   wizly auth

3. **Copy your API token from the dashboard and paste it when prompted**

4. **Run**
   ```bash
   wizly

5. **You are all setup now🎉**

6. **You can now write you prompt after you ran wizly (even if it is bad wizly job is to make it better)**

## Errors & Solutions

| Error | Cause | Solution / Prompt |
|-------|-------|-----------------|
| 401 Unauthorized | Wrong/expired API token | Copy token from dashboard → `wizly auth` → paste token |
| CLI command not found | CLI not installed or PATH issue | Re-run install script and ensure PATH includes `/usr/local/bin` |
| Network Error | Internet disconnected | Check connection and retry |
| Bad prompt refinement | Prompt too vague | Add more context or examples in your prompt |



## Prompt Examples

| Use Case | Bad Prompt | Refined Prompt (Wizly) |
|----------|------------|-----------------------|
| Explain code | `Explain this function` | `Explain this JavaScript function line by line, including variables, return values, and edge cases.` |
| Bug fix | `Fix my error` | `I have a TypeError in this snippet [...code]. Suggest a minimal fix and explain why it works.` |
| Refactor | `Make this better` | `Refactor this Python function for clarity, efficiency, and PEP8 compliance while keeping functionality.` |



## Contributing Notes

This repo is for documentation **only**, not open-source development.  
You can contribute by:
- Suggesting improvements to examples
- Adding new errors & solutions
- Updating experiences or recommendations

Please keep the existing format consistent.

