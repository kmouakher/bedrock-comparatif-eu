# 📊 Comparatif des modèles Amazon Bedrock — Régions EU

Tableau comparatif des modèles d'IA fondationnels disponibles sur **Amazon Bedrock** dans les régions européennes **eu-west-1 (Irlande)** et **eu-west-3 (Paris)**.

## Contenu

Le fichier [`bedrock-comparatif-eu.md`](bedrock-comparatif-eu.md) regroupe pour chaque modèle :

| Colonne | Description |
|---|---|
| Fournisseur | Anthropic, Amazon, Mistral AI, OpenAI, Google, MiniMax, NVIDIA, Qwen, Z.AI, TwelveLabs, Cohere |
| Modèle | Nom et version du modèle |
| Modalités d'entrée | Text, Image, Speech, Video |
| Inférence | ✅ on-demand / 🔁 cross-region inference profile |
| Cross-Region | Couverture EU (3, 4, ou 6 régions) + Global ★ |
| Prix Input / Output | Tarification en USD par million de tokens |
| Empreinte carbone | Estimation relative (🟢 🟡 🔴) basée sur la taille du modèle |

## Points clés

- **49 modèles ACTIVE** en eu-west-1 (Irlande), **22** en eu-west-3 (Paris)
- **11 fournisseurs** couverts : Anthropic, Amazon, Mistral, OpenAI, Google, MiniMax, NVIDIA, Qwen, Z.AI, TwelveLabs, Cohere
- **Irlande** : catalogue le plus complet, tous les fournisseurs
- **Paris** : Anthropic complet (Sonnet 4.x + Opus 4.5/4.6/4.7/4.8 via cross-region) + Amazon Nova + Mistral legacy
- Cross-region inference profile désormais sur **6 régions EU** pour les modèles Anthropic/Amazon/TwelveLabs récents

## 🆕 Nouveautés depuis mars 2026

- **Claude Opus 4.7** (16 avril 2026) et **Claude Opus 4.8** (28 mai 2026) — disponibles dans EU-W1 et EU-W3 via cross-region
- **MiniMax M2.5** (18 mars 2026) — EU-W1 on-demand
- **NVIDIA Nemotron 3 Super 120B A12B** (18 mars 2026) — EU-W1 on-demand
- **NVIDIA Nemotron Nano 3 30B** (23 décembre 2025) — EU-W1 on-demand
- **TwelveLabs Marengo Embed 3.0** (24 octobre 2025) — embeddings multimodaux

## Sources

- API AWS Bedrock : `aws bedrock list-foundation-models --region eu-west-1` / `eu-west-3`
- API AWS Bedrock : `aws bedrock list-inference-profiles --region eu-west-1` / `eu-west-3`
- [Page pricing officielle Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/)
- État au **9 juin 2026**

## 🎯 Recommandations par cas d'usage

| Cas d'usage | Modèle recommandé | Pourquoi |
|---|---|---|
| **Raisonnement complexe / agents** | Claude Opus 4.8 | État de l'art Anthropic, dispo EU-W1 + EU-W3 cross-region |
| **Génération de code** | Claude Sonnet 4.6 ou Qwen3-Coder-30B | Sonnet 4.6 pour la qualité, Qwen3-Coder pour le rapport prix |
| **Chatbot / assistant client** | Claude Haiku 4.5 | Excellent rapport qualité/prix ($1/$5), 10K RPM cross-region |
| **RAG / résumé de documents** | Claude Sonnet 4.5 ou Nova Lite | Bon équilibre performance/coût |
| **Vision / multimodal** | Claude Sonnet 4.6 ou Qwen3 VL 235B | Sonnet pour la qualité, Qwen3 VL pour le coût ($0.62/$3.13) |
| **Speech-to-Text** | Mistral Voxtral Small 24B | Modèle natif speech, $0.10/$0.30 |
| **Analyse vidéo** | TwelveLabs Pegasus v1.2 | Spécialisé vidéo, dispo EU-W1 + EU-W3 |
| **Embeddings multimodaux** | TwelveLabs Marengo 3.0 | Text+Image+Speech+Video, supérieur à v2.7 |
| **Embeddings texte (multilingue)** | Cohere Embed v4 ou Multilingual | $0.10/1M, dispo dans les 2 régions |
| **Traitement à très haut débit** | MiniMax M2.5 | EU-W1 on-demand, ~$0.40/$1.60 |
| **Budget minimal** | Amazon Nova Micro ou Gemma 3 4B | $0.04/$0.14 (Nova) ou $0.05/$0.09 (Gemma) |
| **Tâches simples / classification** | Nova Micro ou Ministral 3B | < $0.15 input, suffisant pour routing/classification |
| **Code review / refactoring** | Qwen3-Coder-30B-A3B | Spécialisé code, $0.60/$1.44, dispo EU-W1 only |
| **Résidence des données en France** | Toute la gamme Anthropic Claude 4.x | Cross-region inclut eu-west-3 (Paris) |
| **Modèle open-source / sovereignty** | Mistral Magistral, Qwen3 | Modèles ouverts hébergés sur infra AWS EU |
| **Safeguarding / modération** | OpenAI GPT OSS Safeguard 20B/120B | Spécialisés modération de contenu |

> 💡 **Conseil** : Pour la production, privilégiez le **cross-region inference** qui offre des quotas RPM/TPM nettement supérieurs à l'on-demand, avec un routage automatique vers la région la plus disponible.

## ⚠️ Avertissement

Les prix et quotas évoluent régulièrement. Vérifiez toujours la [documentation officielle](https://docs.aws.amazon.com/bedrock/latest/userguide/) avant toute décision. L'empreinte carbone est une estimation indicative, AWS ne publiant pas de données par modèle.

## Licence

MIT
