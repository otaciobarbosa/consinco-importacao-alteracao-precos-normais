# Consinco - Importação de arquivo para alteração de preços (normais)

Este repositório contém um exemplo de CSV e documentação para o processo de importação de alterações de preços (formato usado pela integração Consinco / Linha Consinco TDN).

O conteúdo é fictício e tem o objetivo de demonstrar o layout exigido pelo sistema.

Conteúdo

- `sample_template_importacao_precos.csv`: arquivo CSV de exemplo com 10 linhas fictícias preenchendo todas as colunas do layout.

Formato e limitações

- Formato: `.CSV` com separador ponto-e-vírgula (`;`).
- Codificação recomendada: `UTF-8 (BOM)` (`utf-8-sig`) para facilitar a abertura no Excel do Windows.
- Limite de tamanho por arquivo: até **6 MB**.

Layout do arquivo (ordem das colunas)

1. Sequencial Produto — identificador interno do produto (opcional quando GTIN ou Código Transição for usado).
2. GTIN — código de barras do produto (opcional quando Sequencial Produto ou Código Transição for usado).
3. Código Transição — identificador de transição/migração (opcional quando os outros identificadores forem usados).
4. Embalagem — valor numérico representando a embalagem/unidade (ex.: `1`, `24`, `50`, `100`).
   - Interpretação comum: número de unidades na embalagem (por ex. `24` = caixa com 24 unidades). Ajuste conforme seu sistema.
5. Preço — valor com duas casas e vírgula decimal (ex.: `39,90`).
6. Empresa — nome fictício da empresa (opcional quando selecionado nos parâmetros da aplicação).
7. Segmento — segmento da empresa/produto (opcional quando selecionado nos parâmetros da aplicação).
8. Data programada — data no formato `dd-mm-YYYY` (opcional).
9. Motivo Alteração — texto livre explicando a alteração (opcional).

Regras e observações

- Cada linha deve conter exatamente 9 campos (mesmo que alguns estejam vazios), separados por `;`.
- Informe apenas **um** dos identificadores por linha: `Sequencial Produto` (coluna 1) ou `GTIN` (coluna 2) ou `Código Transição` (coluna 3). Mantenha os outros dois vazios.
- `Empresa`, `Segmento`, `Data programada` e `Motivo Alteração` são opcionais.
- `Preço` deve usar vírgula como separador decimal e ter duas casas decimais. Recomenda-se enviar apenas itens com preço > 0.
- Arquivos até 6 MB são aceitos; se tiver muitos registros, divida em múltiplos arquivos.

Exemplo de linhas (do `sample_template_importacao_precos.csv`) — `Embalagem` numérica:

```
1001;7891234567895;TRANS-001;1;12,90;EmpresaX;Alimentos;26-11-2025;Ajuste de preço
1002;7891234567896;TRANS-002;24;24,50;EmpresaY;Bebidas;27-11-2025;Promoção de lançamento
```

Privacidade

- Os dados deste repositório são fictícios. Não use dados sensíveis em repositórios públicos.

Como usar / publicar

```bash
cd consinco-importacao-alteracao-precos-normais
git init
git add sample_template_importacao_precos.csv README.md
git commit -m "Add sample price import CSV and README"
# criar repositório no GitHub e então:
git remote add origin <URL-DO-REPO>
git branch -M main
git push -u origin main
```
