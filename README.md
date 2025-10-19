# Workflow IaC + LLM

Git Repo → LLM Code Gen → Platform (Terraform Cloud/Spacelift) → AWS Deploy
         ↓ Review & Edit
      LLM Validation → Auto Plan → CI/CD Apply


## Flows
🇻🇳 Prompt tiếng Việt 
    ↓ GitHub Actions
🤖 LLM (Grok) auto-generate TF code
    ↓ Commit auto
☁️ Terraform Cloud auto-plan/apply
    ↓ AWS LIVE!