# Kit de Dados — ODS & TRLa (Sandbox CAIXA)

Este pacote traz dois CSVs prontos para upload/integração na plataforma:
- `datasets/TRLA_CATALOG.csv` — níveis TRLa 1–9 com definições, palavras‑chave e mapeamento às fases do Sandbox.
- `datasets/ODS_TAXONOMY.csv` — 17 ODS com nomes PT/EN, termos‑chave para roteamento e exemplos de aplicação bancária.

## Sugestão de uso
- **Classificador TRL/TRLa:** faça regex/stemming sobre `palavras_chave` e gere feature TF‑IDF; ou crie prompts few‑shot usando `definicao` + `evidencias`.
- **Roteamento por ODS:** cruze termos do texto do usuário com `termos_chave`; retorne o `ods` mais provável e apresente `exemplos_banco` como inspiração.

> As descrições de TRL/TRLa estão alinhadas a referências ISO 16290 e à tese enviada pelo usuário. Os nomes oficiais dos ODS seguem ONU.