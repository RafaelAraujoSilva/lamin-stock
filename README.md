# Lamin Stock v4 — PWA
Controle local de estoque para barbearia. HTML, CSS e JavaScript, sem dependências externas.

## Uso
Abra o site publicado no GitHub Pages. No Android, use o menu do Chrome para instalar; no iPhone, use Compartilhar > Adicionar à Tela de Início no Safari. Abra com internet primeiro e teste novamente em modo avião.

## Desenvolvimento local
Execute `python -m http.server 8501 --bind 127.0.0.1` nesta pasta e abra http://localhost:8501.

## Publicação
Envie os arquivos desta pasta para a raiz de um repositório público pessoal. Em Settings > Pages, selecione Deploy from a branch, main, /(root), Save.

## Dados
A base demonstrativa contém dados fictícios. Em Ajustes, selecione o estoque real para começar. Os dados ficam no navegador/dispositivo, sem sincronização. Faça backups JSON regularmente; não publique backups no repositório. Os dados de localhost não são transferidos automaticamente para o site publicado. Esta versão exporta backups, mas não possui importação de backup pela interface. Limpar dados do navegador pode apagar os registros.

## Testes
Verifique cadastro, entradas, vendas/consumo, bloqueio de saída acima do saldo, categorias, ordenação, histórico, exportação, exportação do backup e abertura offline. O aplicativo não substitui um sistema fiscal.
