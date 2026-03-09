# 📊 Comparatif des modèles Amazon Bedrock — Régions EU

Tableau comparatif exhaustif des modèles d'IA fondationnels disponibles sur **Amazon Bedrock** dans les régions européennes **eu-west-1 (Irlande)** et **eu-west-3 (Paris)**.

## Contenu

Le fichier [`bedrock-comparatif-eu.md`](bedrock-comparatif-eu.md) regroupe pour chaque modèle :

| Colonne | Description |
|---|---|
| Fournisseur | Anthropic, Amazon, Meta, Mistral, DeepSeek, OpenAI, Google, MiniMax, NVIDIA, Qwen, Moonshot, Z AI, Writer |
| Modèle | Nom et version du modèle |
| On-demand RPM / TPM | Quotas par défaut en requêtes et tokens par minute (inférence on-demand) |
| Cross-Region RPM / TPM | Quotas par défaut en requêtes et tokens par minute (inférence cross-region) |
| Prix Input / Output | Tarification en USD par million de tokens |
| Empreinte carbone | Estimation relative (🟢 🟡 🔴) basée sur la taille du modèle |

## Points clés

- **40+ modèles** comparés sur 13 fournisseurs
- **Irlande** : région EU la plus complète — tous les fournisseurs disponibles
- **Paris** : catalogue restreint — principalement Anthropic Claude via cross-region
- Synthèse comparative Irlande vs Paris incluse avec recommandations

## Sources

- [Page pricing officielle Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/)
- API AWS Service Quotas (`service-quotas list-service-quotas --service-code bedrock`)
- Quotas par défaut au 9 mars 2026 — les quotas réels de votre compte peuvent différer

## 🎯 Recommandations par cas d'usage

| Cas d'usage | Modèle recommandé | Pourquoi |
|---|---|---|
| **Chatbot / assistant client** | Claude Haiku 4.5 | Excellent rapport qualité/prix ($1/$5), très rapide, 10K RPM cross-region |
| **Génération de code** | Claude Sonnet 4.6 | Meilleur modèle code d'Anthropic, 5M TPM cross-region depuis Paris |
| **Raisonnement complexe / agents** | Claude Opus 4.6 | Capacités de raisonnement avancées, 2M TPM cross-region |
| **RAG / résumé de documents** | Claude Sonnet 4.5 | Bon équilibre performance/coût, contexte 1M tokens disponible |
| **Traitement à très haut débit** | MiniMax M2.1 | 100M TPM on-demand en Irlande, $0.36/$1.44 |
| **Budget minimal** | Amazon Nova Micro | $0.04/$0.14, le moins cher du catalogue |
| **Tâches simples / classification** | Gemma 3 4B ou Nova Micro | < $0.10 en input, suffisant pour du routing ou de la classification |
| **Vision / multimodal** | Claude Sonnet 4.6 ou Qwen3 VL | Sonnet pour la qualité, Qwen VL pour le coût ($0.62/$3.13) |
| **Code review / refactoring** | Qwen3 Coder Next | Spécialisé code, $0.60/$1.44, bon rapport qualité/prix |
| **Résidence des données en France** | Claude Sonnet 4.6 (cross-region Paris) | Seul fournisseur premium disponible depuis eu-west-3 |
| **Modèle open-source / souveraineté** | Llama 4 Scout ou Mistral Magistral | Modèles ouverts, hébergés sur infra AWS EU |

> 💡 **Conseil** : Pour la production, privilégiez le **cross-region inference** qui offre des quotas RPM/TPM nettement supérieurs à l'on-demand, avec un routage automatique vers la région la plus disponible.

## ⚠️ Avertissement

Les prix et quotas évoluent régulièrement. Vérifiez toujours la [documentation officielle](https://docs.aws.amazon.com/bedrock/latest/userguide/) avant toute décision. L'empreinte carbone est une estimation indicative, AWS ne publiant pas de données par modèle.

## Licence

MIT
