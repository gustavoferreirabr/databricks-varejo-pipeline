# Dicionário de dados: dataset Olist

**Fonte:** Brazilian E-Commerce Public Dataset by Olist, publicado no Kaggle (`olistbr/brazilian-ecommerce`).
**Natureza dos dados:** pedidos reais de e-commerce brasileiro, anonimizados (aproximadamente 2016 a 2018).
**Licença:** conferir na página do dataset no Kaggle e registrar aqui antes de publicar o repositório.
**Local dos arquivos:** Volume `varejo_projeto.bronze.arquivos_olist`, pasta `olist/`.

> **Status do documento: rascunho a validar.**
> Nomes de colunas, tipos e quantidades de linhas foram conferidos na exploração dos arquivos (dezembro de 2026).
> Os significados e os relacionamentos foram escritos a partir da descrição conhecida do dataset e devem ser confirmados na página do Kaggle.
> Os tipos listados são os que o Spark inferiu na exploração. Na camada bronze, todas as colunas serão gravadas como texto, e a tipagem acontece na silver.

---

## Visão geral dos arquivos

| Arquivo | Tabela bronze prevista | Uma linha representa | Linhas |
|---|---|---|---|
| `olist_orders_dataset.csv` | `bronze_olist_pedidos` | um pedido | 99.441 |
| `olist_order_items_dataset.csv` | `bronze_olist_itens_pedido` | um item de um pedido | 112.650 |
| `olist_order_payments_dataset.csv` | `bronze_olist_pagamentos` | um pagamento de um pedido | 103.886 |
| `olist_order_reviews_dataset.csv` | `bronze_olist_avaliacoes` | uma avaliação de um pedido | a confirmar (ver observação) |
| `olist_customers_dataset.csv` | `bronze_olist_clientes` | um cliente em um pedido | 99.441 |
| `olist_products_dataset.csv` | `bronze_olist_produtos` | um produto | 32.951 |
| `olist_sellers_dataset.csv` | `bronze_olist_vendedores` | um vendedor | 3.095 |
| `olist_geolocation_dataset.csv` | `bronze_olist_geolocalizacao` | um ponto de coordenadas por prefixo de CEP | 1.000.163 |
| `product_category_name_translation.csv` | `bronze_olist_traducao_categorias` | uma categoria (português e inglês) | a confirmar |

Os nomes das tabelas bronze são sugestões e podem mudar quando a ingestão for escrita.

---

## 1. Pedidos (`olist_orders_dataset.csv`)

Tabela central: cada linha é um pedido, com a situação e as datas de cada etapa.

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `order_id` | string | Identificador do pedido | Chave principal |
| `customer_id` | string | Cliente **naquele pedido** | Liga com `customers.customer_id`. Muda a cada pedido |
| `order_status` | string | Situação do pedido (entregue, enviado, cancelado etc.) | Listar os valores distintos na silver |
| `order_purchase_timestamp` | timestamp | Momento da compra | Base para análises por período |
| `order_approved_at` | timestamp | Momento da aprovação do pagamento | Pode ser nulo |
| `order_delivered_carrier_date` | timestamp | Momento em que o pedido foi entregue à transportadora | Pode ser nulo |
| `order_delivered_customer_date` | timestamp | Momento em que o pedido chegou ao cliente | Pode ser nulo (pedido não entregue) |
| `order_estimated_delivery_date` | timestamp | Data de entrega prometida ao cliente | Comparar com a data real mede atraso |

## 2. Itens do pedido (`olist_order_items_dataset.csv`)

Um pedido pode ter vários itens. É aqui que ficam preço e frete por produto e vendedor.

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `order_id` | string | Pedido ao qual o item pertence | Liga com `orders.order_id` |
| `order_item_id` | integer | Número sequencial do item dentro do pedido (1, 2, 3...) | **Não** é o identificador do produto |
| `product_id` | string | Produto do item | Liga com `products.product_id` |
| `seller_id` | string | Vendedor do item | Liga com `sellers.seller_id` |
| `shipping_limit_date` | timestamp | Prazo do vendedor para entregar o pedido à transportadora | |
| `price` | double | Preço do item | Base para receita de produtos |
| `freight_value` | double | Valor do frete do item | Receita total do item = preço + frete (confirmar a regra de negócio) |

Chave composta provável: `order_id` + `order_item_id`.

## 3. Pagamentos (`olist_order_payments_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `order_id` | string | Pedido pago | Liga com `orders.order_id` |
| `payment_sequential` | integer | Ordem do pagamento quando o pedido usa mais de uma forma de pagamento | |
| `payment_type` | string | Forma de pagamento (cartão de crédito, boleto, voucher etc.) | |
| `payment_installments` | integer | Número de parcelas escolhido | |
| `payment_value` | double | Valor pago | Um pedido pode somar vários pagamentos |

Atenção: o total pago de um pedido (soma de `payment_value`) pode diferir da soma de `price` + `freight_value` dos itens. Verificar na silver antes de definir qual valor usar em cada KPI.

## 4. Avaliações (`olist_order_reviews_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `review_id` | string | Identificador da avaliação | |
| `order_id` | string | Pedido avaliado | Liga com `orders.order_id` |
| `review_score` | string (deveria ser numérico) | Nota de satisfação, de 1 a 5 | Tipo inferido como texto: indício de leitura incorreta (ver observação) |
| `review_comment_title` | string | Título do comentário | Muitos valores nulos |
| `review_comment_message` | string | Texto do comentário | Muitos valores nulos; pode conter quebras de linha |
| `review_creation_date` | string | Data de envio da pesquisa de satisfação | Converter para data na silver |
| `review_answer_timestamp` | string | Momento em que a pesquisa foi respondida | Converter para timestamp na silver |

**Observação (pendente de teste):** a leitura padrão deu 104.162 linhas e `review_score` como texto. A hipótese é que os comentários contêm quebras de linha e aspas, o que exige a leitura com `multiLine=True` e `escape='"'`. Registrar aqui a contagem correta depois do teste.

## 5. Clientes (`olist_customers_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `customer_id` | string | Identificador do cliente **por pedido** | Liga com `orders.customer_id` |
| `customer_unique_id` | string | Identificador da **pessoa** | A mesma pessoa pode ter vários `customer_id`. Usar para contar clientes únicos e recompra |
| `customer_zip_code_prefix` | integer | Primeiros dígitos do CEP | Perde zeros à esquerda quando lido como número |
| `customer_city` | string | Cidade | Texto sem acentos, em minúsculas |
| `customer_state` | string | Sigla do estado | |

## 6. Produtos (`olist_products_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `product_id` | string | Identificador do produto | Chave principal |
| `product_category_name` | string | Categoria do produto, em português | Traduzir com a tabela de tradução |
| `product_name_lenght` | integer | Número de caracteres do nome do produto | Nome da coluna com erro de digitação na fonte ("lenght"). Renomear na silver |
| `product_description_lenght` | integer | Número de caracteres da descrição | Mesmo erro de digitação. Renomear na silver |
| `product_photos_qty` | integer | Quantidade de fotos do anúncio | |
| `product_weight_g` | integer | Peso, em gramas | |
| `product_length_cm` | integer | Comprimento, em centímetros | |
| `product_height_cm` | integer | Altura, em centímetros | |
| `product_width_cm` | integer | Largura, em centímetros | |

## 7. Vendedores (`olist_sellers_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `seller_id` | string | Identificador do vendedor | Chave principal |
| `seller_zip_code_prefix` | integer | Primeiros dígitos do CEP do vendedor | Perde zeros à esquerda quando lido como número |
| `seller_city` | string | Cidade | |
| `seller_state` | string | Sigla do estado | |

## 8. Geolocalização (`olist_geolocation_dataset.csv`)

| Coluna | Tipo inferido | Significado | Observações |
|---|---|---|---|
| `geolocation_zip_code_prefix` | integer | Prefixo do CEP | Não é único: há vários pontos por prefixo |
| `geolocation_lat` | double | Latitude | |
| `geolocation_lng` | double | Longitude | |
| `geolocation_city` | string | Cidade | |
| `geolocation_state` | string | Sigla do estado | |

Tabela com mais de 1 milhão de linhas e muitas repetições por prefixo. Uso previsto: mapas e análises geográficas, que ficam para uma fase posterior.

## 9. Tradução de categorias (`product_category_name_translation.csv`)

Colunas **a confirmar**: a exploração foi cortada antes de mostrar este arquivo. Pelo propósito do arquivo, espera-se uma coluna com a categoria em português (`product_category_name`) e outra com a tradução em inglês.

---

## Relacionamentos entre as tabelas (a validar no Kaggle)

| Origem | Destino | Relação |
|---|---|---|
| `orders.customer_id` | `customers.customer_id` | muitos pedidos para um registro de cliente (na prática, um para um) |
| `order_items.order_id` | `orders.order_id` | um pedido tem vários itens |
| `order_items.product_id` | `products.product_id` | um produto aparece em vários itens |
| `order_items.seller_id` | `sellers.seller_id` | um vendedor aparece em vários itens |
| `order_payments.order_id` | `orders.order_id` | um pedido pode ter vários pagamentos |
| `order_reviews.order_id` | `orders.order_id` | um pedido pode ter avaliações |
| `products.product_category_name` | `translation.product_category_name` | tradução da categoria |
| `customers/sellers.zip_code_prefix` | `geolocation.zip_code_prefix` | ligação geográfica, sem chave única |

---

## Pontos de qualidade identificados na exploração

1. **Zeros à esquerda perdidos:** prefixos de CEP como `01151` aparecem como `1151` quando lidos como número. Na bronze, ler tudo como texto e padronizar com 5 dígitos na silver.
2. **Erro de digitação na fonte:** `product_name_lenght` e `product_description_lenght`. Manter na bronze, renomear na silver.
3. **Avaliações com leitura suspeita:** possível efeito de quebras de linha nos comentários. Teste pendente.
4. **`customer_id` não identifica a pessoa:** para análises de cliente, usar `customer_unique_id`.
5. **Colunas de data:** na avaliação, vieram como texto. Converter para tipos de data e hora na silver.
6. **Valores nulos esperados:** datas de entrega e comentários de avaliação. Medir a quantidade de nulos de cada coluna na etapa de qualidade.

---

## Histórico do documento

| Data | Alteração |
|---|---|
| 2026-12 | Versão inicial (rascunho), a partir da exploração dos arquivos no Volume |
