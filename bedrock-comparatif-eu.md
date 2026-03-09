# Comparatif des modèles Amazon Bedrock — Régions EU

> **Date** : 9 mars 2026 | **Sources** : API Service Quotas AWS + page pricing officielle Bedrock  
> Les quotas affichés sont les **quotas par défaut du compte**. Ils peuvent être augmentés via une demande de quota.

## Légende

| Symbole | Signification |
|---------|---------------|
| — | Non disponible dans cette région / pas de quota trouvé |
| ★ | Quota « Global cross-region » (routage mondial) |
| 🟢 | Empreinte carbone faible (modèle < 20B paramètres) |
| 🟡 | Empreinte carbone moyenne (20B–200B paramètres) |
| 🔴 | Empreinte carbone élevée (> 200B paramètres) |

> **Note prix** : Les prix sont en USD/1M tokens. Anthropic applique un prix identique dans toutes les régions. Les autres fournisseurs appliquent un surcoût EU de ~15-20% par rapport aux prix US.

---

## 🇮🇪 eu-west-1 (Irlande)

| Fournisseur | Modèle | On-demand RPM | On-demand TPM | Cross-Region RPM | Cross-Region TPM | Prix Input ($/1M) | Prix Output ($/1M) | CO₂ |
|---|---|---:|---:|---:|---:|---:|---:|:---:|
| **Anthropic** | Claude 3.5 Haiku | 1 000 | 2 000 000 | — | — | $1.00 | $5.00 | 🟢 |
| **Anthropic** | Claude Haiku 4.5 | — | — | 10 000 | 5 000 000 | $1.00 | $5.00 | 🟢 |
| **Anthropic** | Claude 3.5 Sonnet V1 | 20 | 200 000 | 40 | — | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude 3.5 Sonnet V2 | 50 | — | 100 | 800 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude 3.7 Sonnet | — | — | 250 | — | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4 | — | — | 200 | 200 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.5 | — | — | 10 000 ★ | 2 500 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.6 | — | — | 10 000 ★ | — | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Opus 4.5 | — | — | 10 000 | 2 000 000 | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.6 | — | — | 10 000 ★ | 2 000 000 | $5.00 | $25.00 | 🔴 |
| **Amazon** | Nova Micro | — | — | — | 400 000 | $0.04 | $0.14 | 🟢 |
| **Amazon** | Nova Lite | — | — | 400 | — | $0.06 | $0.24 | 🟢 |
| **Amazon** | Nova Pro | — | — | — | — | $0.80 | $3.20 | 🟡 |
| **Amazon** | Nova Premier | — | — | — | — | $2.50 | $12.50 | 🔴 |
| **Amazon** | Nova 2 Lite | — | — | 2 000 ★ | — | — ¹ | — ¹ | 🟢 |
| **Meta** | Llama 4 Scout 17B | — | — | — | — | $0.17 | $0.66 | 🟢 |
| **Meta** | Llama 4 Maverick 17B | — | — | — | — | $0.24 | $0.97 | 🟡 |
| **Meta** | Llama 3.3 70B Instruct | — | — | — | — | $0.72 | $0.72 | 🟡 |
| **Mistral** | Ministral 3B | — | — | — | — | $0.12 | $0.12 | 🟢 |
| **Mistral** | Ministral 8B | — | — | — | — | $0.18 | $0.18 | 🟢 |
| **Mistral** | Ministral 14B | — | — | — | — | $0.24 | $0.24 | 🟢 |
| **Mistral** | Devstral 2 135B | — | — | — | — | $0.48 | $2.40 | 🟡 |
| **Mistral** | Magistral Small 1.2 | — | — | — | — | $0.59 | $1.76 | 🟡 |
| **Mistral** | Pixtral Large | — | — | 10 | 80 000 | — ¹ | — ¹ | 🔴 |
| **DeepSeek** | DeepSeek V3.2 | — | — | — | — | $0.62 | $1.85 | 🟡 |
| **OpenAI** | GPT OSS 20B | 10 000 | — | — | — | $0.08 | $0.23 | 🟢 |
| **OpenAI** | GPT OSS 120B | — | — | — | — | $0.18 | $0.70 | 🟡 |
| **OpenAI** | GPT OSS Safeguard 20B | 10 000 | — | — | — | $0.08 | $0.23 | 🟢 |
| **Google** | Gemma 3 4B | — | — | — | — | $0.05 | $0.09 | 🟢 |
| **Google** | Gemma 3 12B | — | — | — | — | $0.11 | $0.34 | 🟢 |
| **Google** | Gemma 3 27B | — | — | — | — | $0.27 | $0.45 | 🟡 |
| **MiniMax** | M2 | 10 000 | — | — | — | $0.35 | $1.41 | 🟡 |
| **MiniMax** | M2.1 | 10 000 | 100 000 000 | — | — | $0.36 | $1.44 | 🟡 |
| **NVIDIA** | Nemotron Nano 2 | 10 000 | — | — | — | $0.07 | $0.27 | 🟢 |
| **NVIDIA** | Nemotron Nano 2 VL | — | — | — | — | $0.24 | $0.71 | 🟢 |
| **Qwen** | Qwen3 Next 80B | — | 100 000 000 | — | — | $0.18 | $1.41 | 🟡 |
| **Qwen** | Qwen3 VL 235B | — | — | — | — | $0.62 | $3.13 | 🔴 |
| **Qwen** | Qwen3 Coder Next | — | — | — | — | $0.60 | $1.44 | 🟡 |
| **Moonshot** | Kimi K2 Thinking | — | — | — | — | $0.60 | $2.50 | 🟡 |
| **Moonshot** | Kimi K2.5 | — | — | — | — | $0.60 | $3.00 | 🟡 |
| **Z AI** | GLM 4.7 | — | — | — | — | $0.60 | $2.20 | 🟡 |
| **Z AI** | GLM 4.7 Flash | — | 100 000 000 | — | — | $0.08 | $0.48 | 🟢 |
| **Writer** | Palmyra X4 | — | — | — | — | $2.50 | $10.00 | 🔴 |
| **Writer** | Palmyra X5 | — | — | — | — | $0.60 | $6.00 | 🟡 |

> ¹ Prix non listé pour eu-west-1 sur la page pricing (modèle en preview ou non encore tarifé en EU)

---

## 🇫🇷 eu-west-3 (Paris)

| Fournisseur | Modèle | On-demand RPM | On-demand TPM | Cross-Region RPM | Cross-Region TPM | Prix Input ($/1M) | Prix Output ($/1M) | CO₂ |
|---|---|---:|---:|---:|---:|---:|---:|:---:|
| **Anthropic** | Claude 3.5 Sonnet V1 | 20 | 200 000 | 40 | — | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude 3.5 Sonnet V2 | — | — | 100 | 800 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude 3.7 Sonnet | — | — | 250 | 1 000 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4 | — | — | 200 | 200 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.5 | — | — | 10 000 | — | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.6 | — | — | 10 000 ★ | 5 000 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.6 1M | — | — | 1 000 | 1 000 000 | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Haiku 4.5 | — | — | 10 000 | 5 000 000 | $1.00 | $5.00 | 🟢 |
| **Anthropic** | Claude Opus 4.5 | — | — | 10 000 | 2 000 000 | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.6 | — | — | — | 2 000 000 | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.6 1M | — | — | 1 000 | 1 000 000 | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude 3 Haiku | — | — | 800 | — | $0.25 | $1.25 | 🟢 |
| **Amazon** | Nova Micro | — | — | — | 400 000 | $0.04 | $0.14 | 🟢 |
| **Amazon** | Nova Lite | — | — | 400 | — | $0.06 | $0.24 | 🟢 |
| **Amazon** | Nova 2 Lite | — | — | 2 000 ★ | 8 000 000 ★ | — ¹ | — ¹ | 🟢 |
| **Amazon** | Nova 2 Omni | — | — | — | 8 000 000 ★ | — ¹ | — ¹ | 🟡 |
| **Amazon** | Titan Text Lite | 800 | — | — | — | $0.15 | $0.20 | 🟢 |
| **Amazon** | Titan Text Express | — | 300 000 | — | — | $0.20 | $0.60 | 🟢 |
| **Meta** | Llama 3.2 1B Instruct | — | 300 000 | 1 600 | 600 000 | $0.10 | $0.10 | 🟢 |
| **Meta** | Llama 3.2 3B Instruct | — | 300 000 | 1 600 | — | $0.15 | $0.15 | 🟢 |
| **Mistral** | Mistral 7B Instruct | 800 | — | — | — | $0.15 | $0.20 | 🟢 |
| **Mistral** | Pixtral Large | — | — | 10 | 80 000 | — ¹ | — ¹ | 🔴 |
| **Anthropic** | Claude 3 Sonnet | 100 | 200 000 | — | — | $3.00 | $15.00 | 🟡 |

> ¹ Prix non listé pour eu-west-3 sur la page pricing (modèle en preview ou non encore tarifé en EU)

---

## Synthèse comparative : Irlande vs Paris

### Disponibilité des modèles

| Catégorie | eu-west-1 (Irlande) | eu-west-3 (Paris) |
|---|---|---|
| **Anthropic Claude** | ✅ Tous les modèles (3.5 → 4.6) | ✅ Principalement via cross-region |
| **Amazon Nova** | ✅ Micro, Lite, Pro, Premier, Nova 2 | ⚠️ Micro, Lite, Nova 2 uniquement |
| **Meta Llama** | ✅ Llama 3.3, Llama 4 Scout/Maverick | ⚠️ Llama 3.2 (1B, 3B) uniquement |
| **Mistral** | ✅ Ministral, Devstral, Magistral, Pixtral | ⚠️ Mistral 7B + Pixtral Large uniquement |
| **DeepSeek** | ✅ V3.2 | ❌ Non disponible |
| **OpenAI GPT OSS** | ✅ 20B, 120B, Safeguard | ❌ Non disponible |
| **Google Gemma** | ✅ 4B, 12B, 27B | ❌ Non disponible |
| **MiniMax** | ✅ M2, M2.1 | ❌ Non disponible |
| **NVIDIA** | ✅ Nemotron Nano 2, Nano 2 VL | ❌ Non disponible |
| **Qwen** | ✅ Qwen3 Next, VL, Coder | ❌ Non disponible |
| **Moonshot** | ✅ Kimi K2, K2.5 | ❌ Non disponible |
| **Z AI** | ✅ GLM 4.7, Flash | ❌ Non disponible |
| **Writer** | ✅ Palmyra X4, X5 | ❌ Non disponible |

### Recommandation

- **eu-west-1 (Irlande)** : Région EU la plus complète pour Bedrock. Tous les fournisseurs et modèles y sont disponibles (on-demand ou cross-region). **Recommandée comme région principale.**
- **eu-west-3 (Paris)** : Catalogue limité. Principalement Anthropic Claude (via cross-region), quelques modèles Amazon/Meta/Mistral legacy. Utile pour la **résidence des données en France** ou comme région secondaire pour le cross-region routing.
- **Cross-region** : La majorité des modèles récents (Sonnet 4.5+, Opus 4.5+, Nova 2) ne sont accessibles qu'en cross-region, avec des quotas RPM/TPM généralement plus élevés que l'on-demand.
