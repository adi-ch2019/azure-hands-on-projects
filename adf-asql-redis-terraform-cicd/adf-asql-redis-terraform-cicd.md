# 🦾 JARVIS Suit Brain - Cloud-Native Suit Management System

## 🎯 What This Demonstrates

✅ **Backing Services (12-Factor App)**

- Azure SQL (persistent suit telemetry)
- Azure Redis Cache (real-time suit status)
- Azure Service Bus (async JARVIS coordination)

✅ **DevOps & CI/CD**

- GitHub Actions (build, test, deploy)
- Infrastructure as Code with Terraform
- GitOps principles (infrastructure in repo)

✅ **Cloud-Native .NET 8**

- ASP.NET Core Web API
- Background workers
- Distributed caching patterns
- Message-driven architecture

```text
┌─────────────────────────────────────────────────────────────┐
│  AZURE SUBSCRIPTION │
├─────────────────────────────────────────────────────────────┤
│  Service Principal (from AZURE_CREDENTIALS) has:           │
│  ✅ Contributor access to ENTIRE subscription              │
│  ✅ Can create resource groups ANYWHERE                    │
│  ✅ Can create resources in ANY resource group             │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Resource Group: rg-jarvis-abc123 (created by TF)   │   │
│  │ ✅ SQL Database                                     │   │
│  │ ✅ Redis Cache                                      │   │
│  │ ✅ Service Bus                                      │   │
│  │ ✅ App Service                                      │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Resource Group: rg-jarvis-def456 (another deploy)  │   │
│  │ ✅ New set of resources                            │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```
