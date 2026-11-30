# Memórias — Samela & Gabriel

> Um álbum digital de memórias, amizade e despedida escolar.

Este é um site estático feito para guardar fotografias, lembranças e palavras de uma amizade de irmãos de coração. Samela está concluindo o 3º ano do Ensino Médio; Gabriel continua na escola. O álbum celebra essa amizade e marca o fim de um ciclo escolar — não o fim da história.

O projeto foi construído com **HTML5, CSS3 e JavaScript puro**, sem frameworks, bibliotecas externas, banco de dados ou servidor.

---

## Como abrir o site

1. Baixe ou clone a pasta `memorias-samela`.
2. Dê um duplo clique em `index.html` (ou abra o arquivo em qualquer navegador moderno).
3. Pronto. O site funciona localmente, sem instalação, sem internet e sem servidor.

As fotografias são carregadas da pasta `fotos` por caminhos relativos. Mantenha a pasta `fotos` ao lado do `index.html`.

---

## Estrutura do projeto

```text
memorias-samela/
├── index.html
├── README.md
└── fotos/
    ├── FOTO -DE-ENTRADA.jpg
    ├── IMG-20251222-WA0041.jpg
    ├── 1795997482447.jpg
    ├── 1795997482510.jpg
    ├── 1795997482570.jpg
    ├── 1795997482697.jpg
    ├── 1795997482772.jpg
    ├── 1795997482875.jpg
    ├── 1795997482920.jpg
    ├── 1795997482962.jpg
    ├── 1795997482992.jpg
    ├── 1795997483019.jpg
    ├── 1795997483049.jpg
    ├── 1795997483087.jpg
    ├── 1795997483118.jpg
    ├── 1795997483147.jpg
    ├── 1795997483182.jpg
    └── 1795997483201.jpg
```

Os nomes e as extensões originais das fotografias foram preservados. Não há imagens externas no site.

> **Atenção ao nome da foto de abertura:** o arquivo original se chama `FOTO -DE-ENTRADA.jpg`, com um espaço entre `FOTO` e `-DE`. Esse nome foi mantido exatamente como estava. O `src` no HTML usa o mesmo nome.

---

## Fotografias

- Foram utilizadas **18 fotografias** do arquivo pessoal.
- A fotografia obrigatória da abertura é `fotos/FOTO -DE-ENTRADA.jpg`.
- A fotografia do encerramento é `fotos/1795997483049.jpg`, diferente da abertura.
- As demais fotografias compõem a linha do tempo e a galeria.
- **Nenhuma data foi deduzida a partir dos nomes numéricos dos arquivos.** Por isso, todos os campos `data` da galeria estão vazios por padrão.
- As legendas são descrições gerais e editáveis; não foram inventados acontecimentos específicos.
- Se uma imagem não for encontrada, o site mostra um espaço reservado elegante com o nome do arquivo, em vez de um ícone de imagem quebrada.

### Como adicionar uma fotografia à galeria

1. Copie o arquivo para a pasta `fotos` **sem renomear**.
2. Abra `index.html` e localize a lista `const FOTOS = [` perto do fim do arquivo, dentro do bloco de JavaScript.
3. Copie um bloco existente e ajuste os campos:

```javascript
{
  src: "fotos/NOME-DO-ARQUIVO.jpg",
  alt: "Descrição objetiva da fotografia, para leitores de tela.",
  legenda: "Uma legenda curta e editável.",
  data: "",            // opcional: "Dezembro de 2025", "2025", etc.
  proporcao: "4 / 3"   // proporção de exibição na galeria
}
```

Sugestões de `proporcao`:

| Valor | Uso |
| --- | --- |
| `"4 / 3"` | fotografias horizontais |
| `"3 / 4"` | fotografias verticais |
| `"1 / 1"` | quadradas |
| `"2 / 1"` | panorâmicas |
| `"16 / 9"` | bem largas |

A imagem é exibida com `object-fit: cover`, portanto **não é distorcida**; apenas pode ser recortada para preencher a proporção escolhida. O modal sempre mostra a fotografia inteira.

### Como trocar a foto de abertura

A abertura é um bloco fixo no HTML (para aparecer mesmo sem JavaScript). Para trocar:

1. Substitua o arquivo `fotos/FOTO -DE-ENTRADA.jpg` por outra foto, mantendo o mesmo nome, **ou**
2. Edite o `src` da imagem dentro da seção `<!-- ABERTURA -->`:

```html
<img src="fotos/FOTO -DE-ENTRADA.jpg" alt="..." width="897" height="1600">
```

Se trocar a proporção da imagem, atualize também `width` e `height` para evitar saltos de layout.

### Como trocar a foto do encerramento

Edite o `src` da imagem dentro da seção `<!-- ENCERRAMENTO -->` ou substitua o arquivo `fotos/1795997483049.jpg` mantendo o nome.

### Dicas de tamanho

As fotografias originais são grandes (algumas com mais de 3 MB). O site usa `loading="lazy"` nas imagens abaixo da dobra, mas, para uma experiência mais leve no celular, você pode criar versões otimizadas das fotos e atualizar os caminhos na lista `FOTOS`. Se fizer isso, guarde as versões otimizadas em uma subpasta, por exemplo `fotos/otimizadas/`, e mantenha os originais intactos.

---

## Como editar os textos

Todo o conteúdo textual está em `index.html`, em blocos comentados:

| Seção | Onde editar |
| --- | --- |
| Abertura | `<!-- ABERTURA -->` |
| Nossa história | `<!-- NOSSA HISTÓRIA -->` |
| Galeria | lista `FOTOS` no JavaScript |
| Momentos | `<!-- MOMENTOS -->` |
| O fim de uma etapa | `<!-- O FIM DE UMA ETAPA -->` |
| Irmãos de coração | `<!-- UMA AMIZADE DE IRMÃOS -->` |
| Carta | `<!-- CARTA -->` |
| Encerramento | `<!-- ENCERRAMENTO -->` |
| Rodapé | `<footer class="site-footer">` |

### Linha do tempo

Cada capítulo é um `<li class="tl-item">` com:

- `tl-period`: data ou período (atualmente com rótulos como “Ensino Médio”, “O dia a dia”);
- `tl-title`: título do capítulo;
- `tl-text`: descrição;
- `tl-figure` (opcional): fotografia e legenda.

Para adicionar uma data real, basta substituir o texto do `tl-period`. Nenhuma data foi inventada.

### Cartões de momentos

Cada cartão é um `<article class="moment">`. Edite o número, o título (`<h3>`) e a descrição (`<p>`). Para adicionar um cartão, copie um bloco inteiro e cole antes do fechamento de `.moments-grid`.

### Carta

Edite os parágrafos dentro de `.letter-body` e a assinatura em `.letter-sign`. O texto foi mantido exatamente como foi escrito, com pequenos ajustes de formatação em parágrafos.

### Cores e tipografia

As cores e as fontes estão centralizadas nas variáveis CSS no início do `<style>`:

```css
:root {
  --paper: #faf7f1;
  --ink: #1d1c19;
  --olive: #6c7257;
  --beige: #ded3bf;
  --serif: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  --sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}
```

Não há fontes externas: o site usa fontes do sistema para funcionar offline.

---

## Funcionalidades

- Rolagem suave entre as seções.
- Animações discretas de entrada, ativadas apenas quando o elemento aparece na tela.
- Galeria editorial em colunas, com proporções variadas.
- Visualizador de imagem (lightbox) com:
  - botão de fechar;
  - fechamento com `ESC`;
  - navegação com setas do teclado e botões anterior/próxima;
  - contador de fotografias;
  - foco preso dentro do modal;
  - retorno do foco ao botão que abriu o modal.
- Menu de navegação responsivo com foco preso e fechamento com `ESC`.
- Botão flutuante para voltar ao topo.
- Barra discreta de progresso de leitura.
- Respeito a `prefers-reduced-motion`.
- Nenhuma música automática.
- Nenhuma biblioteca, framework ou requisição externa.

---

## Acessibilidade

- Link “Ir para o conteúdo”.
- Estrutura com `header`, `nav`, `main`, `section` e `footer`.
- Um único `h1` e hierarquia de títulos sem saltos.
- Textos alternativos em todas as imagens.
- `aria-label`, `aria-labelledby`, `aria-controls`, `aria-expanded` e `aria-modal` nos componentes interativos.
- Foco visível e navegação completa por teclado.
- Fechamento do modal e do menu com `ESC`.
- Contraste adequado entre texto e fundo.
- Imagens sem distorção.
- Animações desativadas quando o sistema pede movimento reduzido.

---

## Publicação no GitHub

O projeto foi preparado para ser publicado em um **repositório privado**, porque contém fotografias pessoais.

### Se o GitHub CLI já estiver autenticado

```bash
cd memorias-samela
git init
git add .
git commit -m "Initial commit: Samela friendship memories website"
gh repo create memorias-samela --private --source=. --remote=origin --push
```

### Se ainda não estiver autenticado

```bash
gh auth login
```

Depois, repita os comandos acima.

### Verificar se o repositório é privado

```bash
gh repo view --json name,url,isPrivate
```

O campo `isPrivate` deve retornar `true`.

> **Privacidade:** este álbum contém fotos e textos pessoais. Mantenha o repositório privado. Não torne o projeto público sem autorização das pessoas nas fotografias.

---

## Observações finais

- O site foi feito para ser revisitado: os textos são simples de editar e as fotos podem ser trocadas sem mexer no layout.
- A amizade é retratada como uma amizade de melhores amigos e irmãos de coração, sem qualquer intenção romântica.
- Os nomes, as legendas e os períodos da linha do tempo são editáveis. Se você adicionar uma data, use apenas informações reais.
- “Os ciclos terminam. As memórias ficam.”

Feito com carinho para Samela.
