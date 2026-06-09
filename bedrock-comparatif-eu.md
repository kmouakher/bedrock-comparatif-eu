# Comparatif des modèles Amazon Bedrock — Régions EU

> **Date** : 9 juin 2026 | **Source** : `aws bedrock list-foundation-models` + `list-inference-profiles` sur compte AWS personnel
> Les modèles listés sont ceux **réellement disponibles dans la région via API** (status `ACTIVE`). Les modèles `LEGACY` proches de leur EOL sont exclus.
> Les quotas RPM/TPM sont les **valeurs par défaut** observées via Service Quotas. Ils peuvent être augmentés via une demande de quota.

## Légende

| Symbole | Signification |
|---------|---------------|
| ✅ | Disponible nativement dans la région (on-demand ou cross-region) |
| 🔁 | Disponible uniquement via inference profile (cross-region routing) |
| ❌ | Non disponible dans cette région |
| ★ | Routage « Global cross-region » (multi-régions au-delà de l'EU) |
| 🆕 | Nouveau modèle depuis la dernière revue (mars 2026) |
| 🟢 | Empreinte carbone faible (modèle < 20B paramètres) |
| 🟡 | Empreinte carbone moyenne (20B–200B paramètres) |
| 🔴 | Empreinte carbone élevée (> 200B paramètres) |

> **Note prix** : Les prix sont en USD/1M tokens. Anthropic applique un prix identique dans toutes les régions. Les autres fournisseurs appliquent un surcoût EU de ~15-20% par rapport aux prix US.
> Les prix marqués `—¹` ne sont pas publiés sur la page pricing officielle pour la région concernée (modèle en preview, ou tarifé uniquement en bundle).

---

## 🇮🇪 eu-west-1 (Irlande) — 49 modèles ACTIVE

### Modèles génératifs (TEXT/IMAGE/SPEECH/VIDEO → TEXT)

| Fournisseur | Modèle | Modalités d'entrée | Inférence | Cross-Region | Prix Input ($/1M) | Prix Output ($/1M) | CO₂ |
|---|---|---|---|---|---:|---:|:---:|
| **Anthropic** | Claude Haiku 4.5 | Text+Image | 🔁 | EU + Global | $1.00 | $5.00 | 🟢 |
| **Anthropic** | Claude Sonnet 4 | Text+Image | 🔁 LEGACY | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.5 | Text+Image | 🔁 | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.6 | Text+Image | 🔁 | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Opus 4.5 | Text+Image | 🔁 | EU + Global ★ | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.6 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.7 🆕 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.8 🆕 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Amazon** | Nova Micro | Text | 🔁 | EU 4 régions | $0.04 | $0.14 | 🟢 |
| **Amazon** | Nova Lite | Text+Image+Video | 🔁 | EU 4 régions | $0.06 | $0.24 | 🟢 |
| **Amazon** | Nova Pro | Text+Image+Video | 🔁 | EU 4 régions | $0.80 | $3.20 | 🟡 |
| **Amazon** | Nova 2 Lite | Text+Image+Video | 🔁 | EU + Global ★ | —¹ | —¹ | 🟢 |
| **Mistral AI** | Mistral 7B Instruct | Text | ✅ on-demand | — | $0.15 | $0.20 | 🟢 |
| **Mistral AI** | Mixtral 8x7B Instruct | Text | ✅ on-demand | — | $0.45 | $0.70 | 🟡 |
| **Mistral AI** | Mistral Large 24.02 | Text | ✅ on-demand | — | $4.00 | $12.00 | 🟡 |
| **Mistral AI** | Pixtral Large 25.02 | Text+Image | 🔁 | EU 4 régions | $2.00 | $6.00 | 🔴 |
| **Mistral AI** | Ministral 3B | Text+Image | ✅ on-demand | — | $0.12 | $0.12 | 🟢 |
| **Mistral AI** | Ministral 3 8B | Text+Image | ✅ on-demand | — | $0.18 | $0.18 | 🟢 |
| **Mistral AI** | Ministral 14B 3.0 | Text+Image | ✅ on-demand | — | $0.24 | $0.24 | 🟢 |
| **Mistral AI** | Magistral Small 2509 | Text+Image | ✅ on-demand | — | $0.59 | $1.76 | 🟡 |
| **Mistral AI** | Devstral 2 123B | Text | ✅ on-demand | — | $0.48 | $2.40 | 🟡 |
| **Mistral AI** | Voxtral Mini 3B 2507 | Speech+Text | ✅ on-demand | — | $0.04 | $0.10 | 🟢 |
| **Mistral AI** | Voxtral Small 24B 2507 | Speech+Text | ✅ on-demand | — | $0.10 | $0.30 | 🟡 |
| **OpenAI** | gpt-oss-20b | Text | ✅ on-demand | — | $0.08 | $0.23 | 🟢 |
| **OpenAI** | gpt-oss-120b | Text | ✅ on-demand | — | $0.18 | $0.70 | 🟡 |
| **OpenAI** | GPT OSS Safeguard 20B | Text | ✅ on-demand | — | $0.08 | $0.23 | 🟢 |
| **OpenAI** | GPT OSS Safeguard 120B | Text | ✅ on-demand | — | $0.18 | $0.70 | 🟡 |
| **Google** | Gemma 3 4B IT | Text+Image | ✅ on-demand | — | $0.05 | $0.09 | 🟢 |
| **Google** | Gemma 3 12B IT | Text+Image | ✅ on-demand | — | $0.11 | $0.34 | 🟢 |
| **Google** | Gemma 3 27B PT | Text+Image | ✅ on-demand | — | $0.27 | $0.45 | 🟡 |
| **MiniMax** | MiniMax M2 | Text | ✅ on-demand | — | $0.35 | $1.41 | 🟡 |
| **MiniMax** | MiniMax M2.1 | Text | ✅ on-demand | — | $0.36 | $1.44 | 🟡 |
| **MiniMax** | MiniMax M2.5 🆕 | Text | ✅ on-demand | — | $0.40 | $1.60 | 🟡 |
| **NVIDIA** | Nemotron Nano 9B v2 | Text | ✅ on-demand | — | $0.07 | $0.27 | 🟢 |
| **NVIDIA** | Nemotron Nano 12B v2 VL | Text+Image | ✅ on-demand | — | $0.10 | $0.40 | 🟢 |
| **NVIDIA** | Nemotron Nano 3 30B 🆕 | Text | ✅ on-demand | — | $0.15 | $0.60 | 🟡 |
| **NVIDIA** | Nemotron 3 Super 120B A12B 🆕 | Text | ✅ on-demand | — | $0.30 | $1.20 | 🟡 |
| **Qwen** | Qwen3 32B (dense) | Text | ✅ on-demand | — | $0.15 | $0.60 | 🟡 |
| **Qwen** | Qwen3-Coder-30B-A3B | Text | ✅ on-demand | — | $0.60 | $1.44 | 🟡 |
| **Qwen** | Qwen3 Next 80B A3B | Text | ✅ on-demand | — | $0.18 | $1.41 | 🟡 |
| **Qwen** | Qwen3 VL 235B A22B | Text+Image | ✅ on-demand | — | $0.62 | $3.13 | 🔴 |
| **Z.AI** | GLM 4.7 Flash | Text | ✅ on-demand | — | $0.08 | $0.48 | 🟢 |
| **TwelveLabs** | Pegasus v1.2 | Text+Video | 🔁 | EU + Global ★ | $0.50 | $1.50 | 🟡 |

### Modèles d'embeddings

| Fournisseur | Modèle | Modalités | Inférence | Prix Input ($/1M) |
|---|---|---|---|---:|
| **Cohere** | Embed v4 | Text+Image | ✅ on-demand + 🔁 EU/Global ★ | $0.10 |
| **Cohere** | Embed English v3 | Text | ✅ on-demand | $0.10 |
| **Cohere** | Embed Multilingual v3 | Text | ✅ on-demand | $0.10 |
| **Amazon** | Titan Text Embeddings V2 | Text | ✅ on-demand | $0.02 |
| **Amazon** | Titan Multimodal Embeddings G1 | Text+Image | ✅ on-demand | $0.06 |
| **TwelveLabs** | Marengo Embed v2.7 | Text+Image+Speech+Video | 🔁 EU 6 régions | $0.04 |
| **TwelveLabs** | Marengo Embed 3.0 🆕 | Text+Image+Speech+Video | 🔁 EU 6 régions | $0.05 |

---

## 🇫🇷 eu-west-3 (Paris) — 22 modèles ACTIVE

### Modèles génératifs

| Fournisseur | Modèle | Modalités d'entrée | Inférence | Cross-Region | Prix Input ($/1M) | Prix Output ($/1M) | CO₂ |
|---|---|---|---|---|---:|---:|:---:|
| **Anthropic** | Claude Haiku 4.5 | Text+Image | 🔁 | EU 6 régions | $1.00 | $5.00 | 🟢 |
| **Anthropic** | Claude Sonnet 4 | Text+Image | 🔁 LEGACY | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.5 | Text+Image | 🔁 | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Sonnet 4.6 | Text+Image | 🔁 | EU 6 régions | $3.00 | $15.00 | 🟡 |
| **Anthropic** | Claude Opus 4.5 | Text+Image | 🔁 | EU + Global ★ | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.6 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.7 🆕 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Anthropic** | Claude Opus 4.8 🆕 | Text+Image | 🔁 | EU 6 régions | $5.00 | $25.00 | 🔴 |
| **Amazon** | Nova Micro | Text | 🔁 | EU 4 régions | $0.04 | $0.14 | 🟢 |
| **Amazon** | Nova Lite | Text+Image+Video | 🔁 | EU 4 régions | $0.06 | $0.24 | 🟢 |
| **Amazon** | Nova Pro | Text+Image+Video | 🔁 | EU 4 régions | $0.80 | $3.20 | 🟡 |
| **Amazon** | Nova 2 Lite | Text+Image+Video | 🔁 | EU + Global ★ | —¹ | —¹ | 🟢 |
| **Mistral AI** | Mistral 7B Instruct | Text | ✅ on-demand | — | $0.15 | $0.20 | 🟢 |
| **Mistral AI** | Mixtral 8x7B Instruct | Text | ✅ on-demand | — | $0.45 | $0.70 | 🟡 |
| **Mistral AI** | Mistral Large 24.02 | Text | ✅ on-demand | — | $4.00 | $12.00 | 🟡 |
| **Mistral AI** | Pixtral Large 25.02 | Text+Image | 🔁 | EU 4 régions | $2.00 | $6.00 | 🔴 |
| **TwelveLabs** | Pegasus v1.2 | Text+Video | 🔁 | EU + Global ★ | $0.50 | $1.50 | 🟡 |

### Modèles d'embeddings

| Fournisseur | Modèle | Modalités | Inférence | Prix Input ($/1M) |
|---|---|---|---|---:|
| **Cohere** | Embed v4 | Text+Image | 🔁 EU/Global ★ | $0.10 |
| **Cohere** | Embed English v3 | Text | ✅ on-demand | $0.10 |
| **Cohere** | Embed Multilingual v3 | Text | ✅ on-demand | $0.10 |
| **Amazon** | Titan Text Embeddings V2 | Text | ✅ on-demand | $0.02 |
| **Amazon** | Titan Multimodal Embeddings G1 | Text+Image | ✅ on-demand | $0.06 |

---

## 🆕 Nouveautés depuis la dernière revue (mars 2026)

### Nouveaux modèles disponibles dans les régions EU

| Modèle | Fournisseur | Disponibilité | Date GA | Note |
|---|---|---|---|---|
| **Claude Opus 4.7** | Anthropic | EU-W1 + EU-W3 (cross-region) | 16 avril 2026 | Itération suivante d'Opus 4.6, capacités de raisonnement renforcées |
| **Claude Opus 4.8** | Anthropic | EU-W1 + EU-W3 (cross-region) | 28 mai 2026 | Dernier état de l'art Anthropic. À privilégier pour les agents complexes. |
| **MiniMax M2.5** | MiniMax | EU-W1 (on-demand) | 18 mars 2026 | Évolution de M2.1. Toujours pas de cross-region. |
| **Nemotron 3 Super 120B A12B** | NVIDIA | EU-W1 (on-demand) | 18 mars 2026 | Mixture-of-Experts (12B activé), bon rapport perf/prix |
| **Nemotron Nano 3 30B** | NVIDIA | EU-W1 (on-demand) | 23 décembre 2025 | Petit modèle dense, faible latence |
| **Marengo Embed 3.0** | TwelveLabs | EU-W1 + EU-W3 (cross-region) | 24 octobre 2025 | Embeddings multimodaux (Text+Image+Speech+Video) |

### Modèles annoncés sur la page pricing publique mais NON disponibles via API EU

Au moment de cette mise à jour (9 juin 2026), les modèles suivants apparaissent sur la [page pricing officielle Bedrock](https://aws.amazon.com/bedrock/pricing/) mais ne sont pas listés via `list-foundation-models` dans eu-west-1 / eu-west-3 :

- **Llama 3.3 70B Instruct**, **Llama 4 Scout**, **Llama 4 Maverick** (Meta)
- **Nova Premier** (Amazon)
- **DeepSeek V3.2**
- **Moonshot Kimi K2 Thinking**, **Kimi K2.5**
- **Writer Palmyra X4**, **Palmyra X5**
- **Claude 3.5 Haiku**, **Claude 3.5 Sonnet V1/V2**, **Claude 3.7 Sonnet**, **Claude Sonnet 4.6 1M**, **Claude Opus 4.6 1M** (versions étendues 1M context)

> 💡 Ces modèles sont peut-être disponibles dans d'autres régions (us-east-1, us-west-2). En EU, ils nécessitent soit une demande d'accès explicite, soit ne sont simplement pas onboardés.

---

## Synthèse comparative : Irlande vs Paris

### Disponibilité par fournisseur

| Catégorie | eu-west-1 (Irlande) | eu-west-3 (Paris) |
|---|---|---|
| **Anthropic Claude** | ✅ 8 modèles (Sonnet 4 → Opus 4.8) | ✅ 8 modèles (idem, via cross-region) |
| **Amazon Nova** | ✅ Micro, Lite, Pro, Nova 2 Lite | ✅ Micro, Lite, Pro, Nova 2 Lite |
| **Mistral AI** | ✅ 11 modèles (Ministral, Magistral, Devstral, Voxtral, Pixtral...) | ⚠️ 4 modèles (Mistral 7B, Mixtral, Mistral Large, Pixtral) |
| **OpenAI GPT OSS** | ✅ 4 modèles (20B, 120B, Safeguard 20B/120B) | ❌ |
| **Google Gemma 3** | ✅ 3 tailles (4B, 12B, 27B) | ❌ |
| **MiniMax** | ✅ M2, M2.1, M2.5 | ❌ |
| **NVIDIA Nemotron** | ✅ 4 modèles (Nano 9B/12B/30B, Super 120B) | ❌ |
| **Qwen3** | ✅ 4 modèles (32B, Coder 30B, Next 80B, VL 235B) | ❌ |
| **Z.AI** | ✅ GLM 4.7 Flash | ❌ |
| **TwelveLabs** | ✅ Pegasus + Marengo (v2.7 + 3.0) | ✅ Pegasus + Marengo (via cross-region) |
| **Cohere** | ✅ Embed v4, English, Multilingual | ✅ Embed v4, English, Multilingual |

### Recommandation

- **eu-west-1 (Irlande)** : région EU la plus complète pour Bedrock (49 modèles ACTIVE). Tous les fournisseurs et modèles y sont disponibles, en on-demand ou cross-region. **Région principale recommandée pour la production GenAI en EU.**
- **eu-west-3 (Paris)** : catalogue restreint (22 modèles ACTIVE) mais inclut désormais **toute la gamme Anthropic Claude 4.x** via cross-region (Sonnet 4/4.5/4.6, Haiku 4.5, Opus 4.5/4.6/4.7/4.8). À privilégier pour la **résidence des données en France** ou comme région secondaire pour le routage cross-region.
- **Cross-region via inference profile** : la majorité des modèles Anthropic, Amazon Nova et TwelveLabs ne sont accessibles qu'en cross-region. Quotas généralement plus élevés que l'on-demand. Le routage inclut **6 régions EU** (eu-central-1, eu-north-1, eu-south-1, eu-south-2, eu-west-1, eu-west-3) pour les modèles récents.

---

## 🎯 Recommandations par cas d'usage (mise à jour juin 2026)

| Cas d'usage | Modèle recommandé | Pourquoi |
|---|---|---|
| **Raisonnement complexe / agents** | Claude Opus 4.8 🆕 | État de l'art Anthropic, dispo EU-W1 + EU-W3 cross-region |
| **Génération de code** | Claude Sonnet 4.6 ou Qwen3-Coder-30B | Sonnet 4.6 pour la qualité, Qwen3-Coder pour le rapport prix |
| **Chatbot / assistant client** | Claude Haiku 4.5 | Excellent rapport qualité/prix ($1/$5), 10K RPM cross-region |
| **RAG / résumé de documents** | Claude Sonnet 4.5 ou Nova Lite | Bon équilibre performance/coût |
| **Vision / multimodal** | Claude Sonnet 4.6 ou Qwen3 VL 235B | Sonnet pour la qualité, Qwen3 VL pour le coût ($0.62/$3.13) |
| **Speech-to-Text** | Mistral Voxtral Small 24B | Modèle natif speech, $0.10/$0.30 |
| **Analyse vidéo** | TwelveLabs Pegasus v1.2 | Spécialisé vidéo, dispo EU-W1 + EU-W3 |
| **Embeddings multimodaux** | TwelveLabs Marengo 3.0 🆕 | Text+Image+Speech+Video, supérieur à v2.7 |
| **Embeddings texte (multilingue)** | Cohere Embed v4 ou Multilingual | $0.10/1M, dispo dans les 2 régions |
| **Traitement à très haut débit** | MiniMax M2.5 🆕 | EU-W1 on-demand, ~$0.40/$1.60 |
| **Budget minimal** | Amazon Nova Micro ou Gemma 3 4B | $0.04/$0.14 (Nova) ou $0.05/$0.09 (Gemma) |
| **Tâches simples / classification** | Nova Micro ou Ministral 3B | < $0.15 input, suffisant pour routing/classification |
| **Code review / refactoring** | Qwen3-Coder-30B-A3B | Spécialisé code, $0.60/$1.44, dispo EU-W1 only |
| **Résidence des données en France** | Toute la gamme Anthropic Claude 4.x | Cross-region inclut eu-west-3 (Paris) |
| **Modèle open-source / sovereignty** | Mistral Magistral, Llama via VPC, Qwen3 | Modèles ouverts hébergés sur infra AWS EU |
| **Safeguarding / modération** | OpenAI GPT OSS Safeguard 20B/120B | Spécialisés modération de contenu |

> 💡 **Conseil** : Pour la production, privilégiez le **cross-region inference** qui offre des quotas RPM/TPM nettement supérieurs à l'on-demand, avec un routage automatique vers la région la plus disponible parmi les 6 régions EU pour les modèles Anthropic/Nova/TwelveLabs récents.

---

## ⚠️ Avertissement

- Les prix et quotas évoluent régulièrement. Vérifiez toujours la [documentation officielle](https://docs.aws.amazon.com/bedrock/latest/userguide/) avant toute décision d'architecture.
- L'empreinte carbone est une estimation indicative basée sur la taille du modèle. AWS ne publie pas de données par modèle.
- Cette liste reflète l'état de l'API au 9 juin 2026 sur le compte AWS personnel. **L'accès aux modèles peut nécessiter une demande explicite** dans la console Bedrock (Model access).
- Les modèles `LEGACY` ont une date d'EOL annoncée. Ne pas démarrer de nouveau projet dessus (Claude Sonnet 4 → EOL 14 oct 2026).

## Sources

- API AWS Bedrock : `aws bedrock list-foundation-models --region eu-west-1` / `eu-west-3`
- API AWS Bedrock : `aws bedrock list-inference-profiles --region eu-west-1` / `eu-west-3`
- [Page pricing officielle Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/)
- [Documentation Cross-region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html)
