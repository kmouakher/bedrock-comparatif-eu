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

## ⚠️ Avertissement

Les prix et quotas évoluent régulièrement. Vérifiez toujours la [documentation officielle](https://docs.aws.amazon.com/bedrock/latest/userguide/) avant toute décision. L'empreinte carbone est une estimation indicative, AWS ne publiant pas de données par modèle.

## Licence

MIT
