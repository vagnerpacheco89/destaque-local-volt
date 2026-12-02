# Destaque Local — VOLT

Template de página única para eletricistas locais. Este repositório mantém o código executável, os recursos e o histórico da matriz demonstrativa.

## Manual de implementação

A fonte principal de funcionamento, estrutura das seções, regras visuais aprovadas, personalização para o cliente, implementação e QA é o **[Manual de implementação do VOLT](https://github.com/vagnerpacheco89/destaque-local-core/blob/main/sites/nichos/eletricistas/templates/volt/manual-implementacao.md)**, no repositório `destaque-local-core`.

Consultar esse manual antes de adaptar o template. Não manter outra especificação operacional neste README, não usar `sites/producao.md` e não depender do Google Drive como base operacional.

## Matriz e arquivos

A matriz vigente está na branch [`release/volt-master-v1.0`](https://github.com/vagnerpacheco89/destaque-local-volt/tree/release/volt-master-v1.0). A referência de código e as regras aprovadas estão no manual único. A branch `main` tem código diferente; não presumir equivalência. A organização documental não altera HTML, CSS, JavaScript nem a publicação do site.

- `index.html`: estrutura, conteúdo e metadados.
- `styles.css` e `volt-final.css`: estilos base, composição final e responsividade.
- `volt-final.js`: comportamentos de interface, inclusive proteção dos CTAs demonstrativos.
- `assets/`: imagens.
- `robots.txt` e `sitemap.xml`: rastreamento e endereços.

## Demonstração e histórico

O [VOLT publicado](https://volt.destaquelocal.com.br/) é demonstrativo. Não transportar seus dados fictícios como fatos do cliente. A conversão dos contatos e do convite para avaliar exige tratar os bloqueios demonstrativos do JavaScript, conforme o manual.

`QA-MASTER-v1.0.md` preserva o registro histórico da refatoração de setembro de 2026; não substitui a QA vigente nem comprova uma implementação atual. `SEO-CLIENT-CHECKLIST.md` apenas aponta para o manual. As branches `archive/*` preservam estados antigos para consulta histórica.

A Copy 1 e a geração isolada de instâncias são executáveis por `scripts/build-client.py`, com configuração privada, cores, textos, assets, contatos e busca sincronizados. O procedimento, entradas, limites e validação obrigatória estão na seção 5.7 do manual único. `scripts/qa-client.py` verifica o artefato e `scripts/package-client.py` empacota somente seus arquivos públicos após conferência. As versões de copy 2–5 continuam pendentes.

A prévia personalizada de cinco dados usa `--preview-brief` no mesmo gerador; entradas e execução na seção 5.7.9 do manual. Ela mantém os demais exemplos demonstrativos do VOLT e não serve para liberar produção. O envio do modelo genérico continua usando o VOLT pronto.

A configuração completa de cliente/produção usa schema 2: os quatro benefícios da Hero são escolhidos explicitamente no banco `copy/hero-benefits.json`, com confirmação factual por item. Procedimento e condições no manual único; não herdar a seleção da demonstração como fatos confirmados.

## Imagem de compartilhamento

O cartão do link do modelo usa `assets/volt-compartilhamento-hero-1200-v2.png`, captura da hero completa aprovada pelo Founder. O override é configurado em `assets.json` → `sharing` e conferido por `scripts/build-assets.py --check`. Instâncias de clientes removem o override demonstrativo e usam sua imagem própria. Open Graph e Twitter apontam para a mesma imagem, com título do VOLT e descrição do modelo. Esta configuração não altera o conteúdo demonstrativo da página. O gerador recusa capturas com 600 KB ou mais e proporção acima de 4:1, conforme os requisitos de compartilhamento do WhatsApp. A captura original é preservada; o cartão usa a versão reduzida de 1200 × 545. Ao substituir a imagem, usar novo nome de arquivo e atualizar os metadados; conferir o cartão no WhatsApp, cuja cópia em cache pode manter a imagem anterior.
