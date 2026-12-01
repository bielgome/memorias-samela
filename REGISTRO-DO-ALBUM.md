# Registro do álbum — Memórias de Samela & Gabriel

Este arquivo registra **cada material** do álbum: o que é, onde está, em que categoria
entrou, em que seção aparece e em que versão foi adicionado.

> **Regra deste registro:** não há dados inventados. Datas, categorias e contextos só
> aparecem aqui quando foram informados. Campos desconhecidos ficam marcados como
> “não informado”.

- **Última atualização:** 2026-12-01
- **Versão atual do álbum:** v1.1

---

## 1. Estrutura de pastas

```text
memorias-samela/
├── index.html                  Álbum principal
├── capitulos.html              Página nova (novas fotos, prints e vídeos)
├── README.md
├── CLAUDE.md
├── REGISTRO-DO-ALBUM.md        Este arquivo
├── HISTORICO-DE-VERSOES.md
├── fotos/                      Fotografias do álbum principal (arquivos originais)
│   ├── antes-da-separacao/     Novas fotos — antes da separação escolar
│   ├── depois-da-separacao/    Novas fotos — depois da separação escolar
│   └── conversas/              Novos prints de conversa
└── videos/
    ├── samela/                 Vídeos em que Samela aparece individualmente
    ├── gabriel/                Vídeos em que Gabriel aparece individualmente
    ├── zueira/                 Vídeos engraçados e brincadeiras
    └── os-dois/                Vídeos em que os dois aparecem juntos
```

As pastas novas estão vazias (com um arquivo `.gitkeep` apenas para o Git não
descartá-las). Elas existem para receber os próximos materiais.

---

## 2. Fotografias do álbum principal (v1.0)

Todas as 18 fotografias estão preservadas **sem alteração de nome, de extensão e de
conteúdo**. Nenhuma foi movida ou otimizada.

| Arquivo | Uso no site | Tamanho | Otimizada? | Versão |
| --- | --- | ---: | --- | --- |
| `FOTO -DE-ENTRADA.jpg` | Abertura (`#inicio`) | 111 KB | Não | v1.0 |
| `IMG-20251222-WA0041.jpg` | Galeria e seções internas | 110 KB | Não | v1.0 |
| `1795997482447.jpg` | Galeria “Fragmentos de nós” | 3,03 MB | Não | v1.0 |
| `1795997482510.jpg` | Galeria “Fragmentos de nós” | 2,16 MB | Não | v1.0 |
| `1795997482570.jpg` | Galeria “Fragmentos de nós” | 2,25 MB | Não | v1.0 |
| `1795997482697.jpg` | Galeria “Fragmentos de nós” | 2,67 MB | Não | v1.0 |
| `1795997482772.jpg` | Galeria “Fragmentos de nós” | 3,03 MB | Não | v1.0 |
| `1795997482875.jpg` | Galeria “Fragmentos de nós” | 591 KB | Não | v1.0 |
| `1795997482920.jpg` | Galeria “Fragmentos de nós” | 603 KB | Não | v1.0 |
| `1795997482962.jpg` | Galeria “Fragmentos de nós” | 586 KB | Não | v1.0 |
| `1795997482992.jpg` | Galeria “Fragmentos de nós” | 622 KB | Não | v1.0 |
| `1795997483019.jpg` | Galeria “Fragmentos de nós” | 1,26 MB | Não | v1.0 |
| `1795997483049.jpg` | Encerramento (`#ate-logo`) e galeria | 1,92 MB | Não | v1.0 |
| `1795997483087.jpg` | Galeria “Fragmentos de nós” | 1,51 MB | Não | v1.0 |
| `1795997483118.jpg` | Galeria “Fragmentos de nós” | 1,38 MB | Não | v1.0 |
| `1795997483147.jpg` | Galeria “Fragmentos de nós” | 1,90 MB | Não | v1.0 |
| `1795997483182.jpg` | Seções internas do álbum | 571 KB | Não | v1.0 |
| `1795997483201.jpg` | Seções internas do álbum | 547 KB | Não | v1.0 |

**Total:** 18 arquivos · **24,76 MB**

### Categorias

| Arquivo | Tipo | Categoria |
| --- | --- | --- |
| Os 18 arquivos acima | Fotografia | **Não informada** — aguardando confirmação |

> A categoria (antes da separação / depois da separação / print de conversa) não foi
> informada para estas fotos. Por isso elas **permanecem exatamente como estavam**, na
> galeria do álbum principal, e não foram movidas para nenhuma subpasta.

### Datas

Nenhuma data de momento registrado foi informada. Nenhuma data foi deduzida a partir
dos nomes numéricos dos arquivos.

### Otimização

Nenhuma imagem foi otimizada nesta etapa. Os originais continuam intactos, com o
tamanho original. O plano de otimização (WebP/AVIF, miniaturas e `srcset`) permanece
pendente de execução.

---

## 3. Página `capitulos.html` (v1.1)

Página nova, separada do álbum principal e ligada a ele pelo menu, pela galeria e pelo
encerramento.

### Seções

| Seção | Conteúdo | Estado |
| --- | --- | --- |
| `#fotografias` | Novas fotografias, com abas “Antes da separação” e “Depois da separação” | Vazia — aguardando arquivos |
| `#prints` | “Entre mensagens e lembranças” — prints de conversa | Vazia — aguardando arquivos |
| `#videos` | “Vídeos da nossa história”, com abas Samela, Gabriel, Zueira e Os dois | Vazia — aguardando arquivos |

### Funcionalidades

- Abas acessíveis (teclado com setas, `Home`, `End`).
- Contador de arquivos por categoria.
- Estado vazio elegante com o caminho da pasta correspondente.
- Visualizador de imagem (lightbox) com teclado, contador e foco controlado.
- Player de vídeo com controles nativos (`controls`), **sem autoplay e sem áudio
  automático**, com `preload="metadata"` e proporção preservada.
- Layout responsivo e animações discretas.

---

## 4. Materiais pendentes

| Material | Categoria | Situação |
| --- | --- | --- |
| Fotografias novas | Antes / Depois da separação | Aguardando envio e confirmação de categoria |
| Prints de conversa | Prints | Aguardando envio |
| Vídeos | Samela / Gabriel / Zueira / Os dois | Aguardando envio e confirmação de categoria |
| Otimização de imagens | — | Aguardando autorização para gerar versões otimizadas |

Nenhum arquivo é classificado automaticamente. Cada material novo é registrado nesta
tabela depois da confirmação da categoria.
