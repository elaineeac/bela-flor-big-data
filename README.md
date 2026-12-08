# Pipeline de Dados — Bela Flor Cosméticos (Empresa 21)

Pipeline ELT desenvolvido no **Databricks** (Arquitetura Medalhão: Bronze, Silver e Gold) para a disciplina **Big Data e Engenharia de Dados**.

* **Autora:** Elaine Alves de Carvalho (`20252TIA0082`)
* **Catálogo / Schema:** `sandbox.equipe21`
* **Volume:** `/Volumes/sandbox/equipe21/bela_flor`
* **Job:** `bela_flor_pipeline` (`01_bronze` $\rightarrow$ `02_silver` $\rightarrow$ `03_qualidade` $\rightarrow$ `04_gold`)

## Arquitetura e Tabelas

* **Bronze (`01_bronze`):** Ingestão incremental via Auto Loader (`vendas_loja_bronze`, `vendas_app_bronze`) com rastreabilidade (`_arquivo_origem`, `_ingerido_em`) e suporte a evolução de esquema (`cupom`), além da carga em lote dos cadastros (`produtos_bronze`, `clientes_loja_bronze`, `clientes_app_bronze`).
* **Silver (`02_silver`):** Padronização de tipos, deduplicação e `MERGE` idempotente por `item_id` (`vendas_silver`), isolamento de registros inválidos (`vendas_quarentena`) e unificação de clientes por CPF com chave pseudonimizada `cliente_sk` (`clientes_silver`).
* **Qualidade (`03_qualidade`):** *CHECK constraints* no Delta e testes automatizados (bloqueantes para completude, validade, unicidade e consistência; alerta para pontualidade).
* **Gold (`04_gold`):** Tabelas analíticas `gold_faturamento_dia` (por data e canal) e `gold_gasto_cliente` (por `cliente_sk`, sem dados pessoais diretos).

## Resultados Consolidados

| Indicador | Valor |
| :--- | :--- |
| Linhas na Bronze (vendas) | 126 (115 itens distintos) |
| Linhas válidas na Silver | 111 |
| Itens na Quarentena | 4 (`A210003`, `L210021`, `A210004`, `L210004`) |
| Faturamento Total | R$ 10.760,70 (R$ 7.088,90 loja + R$ 3.671,80 app) |
| Clientes únicos na Silver | 10 |

## Governança e LGPD

* **Catálogo:** Documentação e tags (`camada`, `contem_pii`, `dono`, `sensivel`) no Unity Catalog.
* **Segurança:** Máscara dinâmica (`mascara_cpf`) aplicada na coluna `cpf` de `clientes_silver` e pseudonimização via `SHA-256` com sal (`cliente_sk`) na camada Gold.