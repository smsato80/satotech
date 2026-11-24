# Relatório — Projetos B e C

## Arquivos criados

- `projetos/abc-drive-school/index.html`: estudo do projeto conceitual ABC Drive School, com identidade demonstrativa, descrição das experiências e links para a demonstração e a solução comercial.
- `solucoes/simulados/index.html`: página comercial de simulados, com etapas de contratação, proposta de pacotes, perguntas frequentes e contato por WhatsApp.
- `RELATORIO-CODEX-BC.md`: este relatório.

## Decisões

- As páginas são independentes, com CSS incorporado e sem JavaScript. Utilizam as cores, fontes, botões, cabeçalho, rodapé e arquivos de marca da SatoTech como referência. O logo e a paleta ABC aparecem apenas no conteúdo do estudo de caso.
- A ABC é identificada como projeto conceitual, sem cliente real ou resultado comercial. A visão do aluno é descrita como funcional em demonstração e a do instrutor como protótipo visual; o acompanhamento comercial depende do escopo contratado.
- Os pacotes são apresentados como proposta, sem preços, no modelo de implantação e mensalidade. Os links de WhatsApp incluem uma mensagem de solicitação de informações, sem exibir o número no conteúdo.
- Foram incluídos metadados de SEO e compartilhamento, navegação por teclado, link para pular ao conteúdo, textos alternativos e FAQ com elementos nativos. As grades passam a uma coluna em telas estreitas.

## Verificações

- Análise estática das duas páginas: um título H1 por página, IDs sem duplicação, imagens locais existentes com texto alternativo, destinos internos existentes e mensagens pré-preenchidas nos links de WhatsApp.
- As âncoras internas apontadas no site principal existem. Não há scripts nas páginas, portanto não se aplica `node --check`.
- Não havia navegador disponível no ambiente para verificar visualmente as larguras de 360 e 390 px; a responsividade foi implementada por CSS, mas essa conferência visual permanece pendente.
- Nenhum arquivo existente foi alterado e nenhum commit foi criado.
