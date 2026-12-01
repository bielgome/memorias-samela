# Histórico de versões — Memórias de Samela & Gabriel

Cada versão registra apenas alterações **realmente realizadas**.

---

## v1.1 — 2026-12-01 — Nova página de capítulos com vídeos por categoria

**Arquivos adicionados:** 1 página nova (`capitulos.html`) · 0 fotos · 0 vídeos

**Título:** Os capítulos que ainda estamos escrevendo

### O que foi feito

- Criada a página `capitulos.html`, separada do álbum principal e conectada a ele.
- Criada a seção **Novas fotografias**, com abas:
  - Antes da separação escolar;
  - Depois da separação escolar.
- Criada a seção **Entre mensagens e lembranças** (prints de conversa).
- Criada a seção **Vídeos da nossa história**, com as quatro categorias:
  - Samela;
  - Gabriel;
  - Zueira;
  - Os dois.
- Player com controles, sem autoplay e sem áudio automático; proporção preservada.
- Abas acessíveis por teclado, contador por categoria e estado vazio com o caminho da
  pasta correspondente.
- Lightbox próprio na página nova, com navegação por teclado e retorno de foco.
- Criadas as pastas de destino:
  - `fotos/antes-da-separacao/`
  - `fotos/depois-da-separacao/`
  - `fotos/conversas/`
  - `videos/samela/`, `videos/gabriel/`, `videos/zueira/`, `videos/os-dois/`
- Link para a página nova adicionado em:
  - menu principal do `index.html`;
  - menu móvel;
  - seção da galeria;
  - encerramento;
  - rodapé.

### Seções atualizadas no `index.html`

- Cabeçalho e menu móvel (novo item “Capítulos novos”).
- Galeria (chamada para a página nova).
- Encerramento (botão “Ver os novos capítulos”).
- Rodapé (link).

### Otimizações

- Nenhuma. As 18 fotografias do álbum principal continuam intactas, com os tamanhos
  originais (24,76 MB no total).

### Documentação

- Criado `REGISTRO-DO-ALBUM.md`.
- Criado `HISTORICO-DE-VERSOES.md`.
- `README.md` atualizado com a página nova, a estrutura de pastas e a situação pública
  do repositório.

### Pendências

- Envio e confirmação de categoria das novas fotos, prints e vídeos.
- Otimização das imagens (WebP/AVIF, miniaturas e `srcset`).
- Autorização para commit e push.

---

## v1.0 — 2026-11-29 — Versão inicial

**Arquivos adicionados:** 1 página (`index.html`) · 18 fotografias

- Álbum principal com abertura, história, galeria, momentos, despedida, irmãos de
  coração, carta e encerramento.
- 18 fotografias do arquivo pessoal, com nomes originais preservados.
- Galeria com lightbox acessível, animações discretas e layout responsivo.
- Sem frameworks, sem bibliotecas e sem requisições externas.

### Categorias

- Não informadas na versão inicial. As fotografias permanecem na galeria do álbum
  principal, sem classificação automática.

### Otimizações

- Nenhuma. Todas as imagens estão em tamanho original.

### Publicação

- Repositório público `bielgome/memorias-samela` com GitHub Pages ativo.
