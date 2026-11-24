# Pastoral da Acolhida — Paróquia Sagrado Coração de Jesus (Marília/SP)

Páginas da Pastoral da Acolhida, publicadas no GitHub Pages:
https://pascomscjmarilia-creator.github.io/acolhida-scjm-marilia/

| Página | Para quê |
|---|---|
| `membro-acolhida-novo.html` | Cadastro de **novos membros** (com foto). Quem já tem cadastro digita o WhatsApp e abre a própria ficha (código no WhatsApp) para completar ou corrigir |
| `membro-acolhida-ativo.html` | Cadastro de membros **já ativos** (com foto). **Uso interno**: o link é passado pela coordenação diretamente aos membros; não aparece no menu e a página pede aos buscadores que não a indexem |
| `painel.html` | **Painel interno** dos membros (novos e ativos): fotos, fichas, status. Login Google (só contas autorizadas) |
| `Ficha_Cadastro_Membro_Acolhida.pdf` | Ficha em branco para imprimir |

## Este repositório é EXCLUSIVO da Pastoral da Acolhida
Tudo é separado da Pascom, para nada se misturar:

| | Acolhida | (Pascom, só para comparar) |
|---|---|---|
| Repositório | `acolhida-scjm-marilia` | `pascom-scjm-marilia` |
| Planilha | **Acolhida_Cadastros** (abas `Membros_Acolhida` e `Membros_Ativos`) | Pascom_Cadastros_e_Atas |
| Pasta de fotos no Drive | `Fotos_Acolhida` | raiz do Drive |
| Webhooks do n8n | `membro-acolhida-cadastro`, `membro-acolhida-ativo-cadastro`, `membro-acolhida-ficha`, `acolhida-foto` | `agente-pascom-…`, `agentes-foto` |
| Workflows do n8n | "Cadastro Membro Acolhida", "Cadastro Membro Acolhida Ativo", "Acolhida - Ficha (buscar e editar)", "Acolhida - Upload de Foto" | "Cadastro Agente Pascom…", "Agentes Pascom - …" |

## Como funciona
- As páginas são estáticas. Os dados **não ficam neste repositório**: as páginas enviam para o n8n (webhooks), que grava na planilha **Acolhida_Cadastros** (Google Sheets) e guarda as fotos na pasta `Fotos_Acolhida` do Drive.
- Os endereços dos webhooks ficam no bloco `CONFIG` no topo do script de cada página; os do painel, em `painel-acolhida.js`.
- Quem vê o painel: só as contas listadas em `ALLOWED_EMAILS` (`painel-acolhida.js`) **e** com a planilha compartilhada no Google. Para liberar mais alguém, inclua o e-mail na lista e compartilhe a planilha com a pessoa.

## Cuidados
- Repositório público (necessário para o GitHub Pages gratuito): **nunca** colocar aqui senhas, chaves, tokens, planilhas ou dados pessoais.
- Para atualizar uma página, substituir o arquivo inteiro e conferir o tamanho depois de enviar.
