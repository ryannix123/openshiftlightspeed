# OpenShift Lightspeed: AI-Powered Kubernetes Assistance

## What is OpenShift Lightspeed?

OpenShift Lightspeed is an AI-powered virtual assistant that brings conversational AI directly into the OpenShift console. Instead of searching through documentation, Stack Overflow, or spending hours troubleshooting, you can simply ask questions in natural language and get instant, contextual answers about your OpenShift environment.

## Why OpenShift Lightspeed Changes Everything

### 🚀 **Accelerate Learning & Productivity**
- **Zero to Hero**: New team members become productive faster with AI guidance
- **Instant Answers**: No more hunting through documentation or waiting for senior engineers
- **Context-Aware**: Understands your specific OpenShift environment and configurations

### 🔧 **Smarter Troubleshooting**
- **Natural Language**: Ask "Why is my pod failing?" instead of deciphering cryptic error codes
- **Real-Time Help**: Get solutions while you're working, not after hours of research
- **Best Practices**: Receive current, secure, and OpenShift-optimized recommendations

### 🏢 **Enterprise-Ready Security**
- **RBAC Integration**: Control who can access AI assistance with role-based permissions
- **Data Privacy**: Your cluster data stays secure with configurable information filtering
- **Audit Trail**: Track AI interactions for compliance and governance

### 💡 **Continuous Innovation**
- **Stay Current**: AI knowledge includes latest OpenShift features and best practices
- **Reduce Cognitive Load**: Focus on innovation instead of memorizing syntax
- **Scale Expertise**: Make senior-level knowledge accessible across your entire team

---

## Quick Setup Guide

### Prerequisites
- OpenShift Container Platform 4.15+ with cluster-admin access
- OpenShift Lightspeed Operator installed
- AI provider account (OpenAI, Azure OpenAI, IBM watsonx, or Red Hat AI)

### Step 1: Create AI Provider Credentials

Create a secret with your AI provider's API token:

```bash
oc create secret generic credentials \
  --from-literal=apitoken=YOUR_API_TOKEN \
  -n openshift-lightspeed
```

### Step 2: Configure OpenShift Lightspeed

Create the `OLSConfig` custom resource:

```yaml
apiVersion: ols.openshift.io/v1alpha1
kind: OLSConfig
metadata:
  name: cluster
spec:
  llm:
    providers:
    - name: myOpenai
      type: openai
      credentialsSecretRef:
        name: credentials
      url: https://api.openai.com/v1
      models:
      - name: gpt-4
  ols:
    defaultModel: gpt-4
    defaultProvider: myOpenai
```

Apply the configuration:
```bash
oc apply -f lightspeed-config.yaml
```

### Step 3: Grant User Access

By default, only cluster admins can use Lightspeed. Grant access to users or groups:

```bash
# Grant access to individual user
oc adm policy add-cluster-role-to-user \
  lightspeed-operator-query-access USERNAME

# Grant access to user group
oc adm policy add-cluster-role-to-group \
  lightspeed-operator-query-access GROUPNAME
```

### Step 4: Verify Installation

Check that Lightspeed is running:

```bash
oc logs deployment/lightspeed-app-server \
  -c lightspeed-service-api \
  -n openshift-lightspeed | grep Uvicorn
```

Expected output:
```
INFO: Uvicorn running on https://0.0.0.0:8443 (Press CTRL+C to quit)
```

### Step 5: Start Using Lightspeed

1. Log into the OpenShift web console
2. Look for the Lightspeed button (💬) in the interface
3. Start asking questions like:
   - "How do I scale my deployment to 5 replicas?"
   - "Why is my pod stuck in Pending state?"
   - "Show me how to create a persistent volume claim"
   - "What's the best way to implement network policies?"

---

## Advanced Configuration Options

### Enable Cluster Introspection (Tech Preview)
Allow Lightspeed to query your cluster for enhanced context:

```yaml
spec:
  ols:
    introspectionEnabled: true
```

### Configure Information Filtering
Redact sensitive information before sending to AI provider:

```yaml
spec:
  ols:
    queryFilters:
    - name: ip-address
      pattern: '((25[0-5]|(2[0-4]|1\d|[1-9]|)\d)\.?\b){4}'
      replaceWith: <IP_ADDRESS>
```

### Enable PostgreSQL Persistence (Tech Preview)
Store conversation history and usage data:

```yaml
spec:
  ols:
    storage: {}
```

---

## Supported AI Providers

| Provider | Type | Best For |
|----------|------|----------|
| **OpenAI** | `openai` | Quick setup, proven performance |
| **Azure OpenAI** | `azure_openai` | Enterprise customers with Azure |
| **IBM watsonx** | `watsonx` | IBM ecosystem integration |
| **Red Hat OpenShift AI** | `rhoai_vllm` | Complete Red Hat AI stack |
| **Red Hat Enterprise Linux AI** | `rhelai_vllm` | RHEL-based AI deployment |

---

## Get Started Today

OpenShift Lightspeed transforms the Kubernetes experience from complex and intimidating to conversational and intuitive. Whether you're onboarding new team members, troubleshooting production issues, or exploring new features, Lightspeed makes everyone more productive.

**Ready to experience Kubernetes at lightspeed?** Install the OpenShift Lightspeed Operator from OperatorHub and follow this guide to get started in minutes.

---

*For detailed documentation, visit [Red Hat OpenShift Lightspeed Documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/)*