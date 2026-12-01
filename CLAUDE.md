# PROMPT COMPLETO — MEMÓRIAS DA SAMELA
## Criação, manutenção e atualização contínua do álbum digital

Quero que você desenvolva, mantenha e atualize continuamente o projeto **Memórias da Samela**, um álbum digital dedicado à história da minha amizade com Samela.

Leia todo este prompt antes de começar. Analise os arquivos existentes, implemente as alterações necessárias, teste o funcionamento e mantenha a documentação atualizada.

Não quero apenas sugestões. Quero que você realize o trabalho no projeto, respeitando todas as instruções abaixo.

## 1. Contexto

O álbum representa minha amizade com Samela. Ela está terminando o Ensino Médio, enquanto eu continuarei na escola por mais um ano.

A mensagem central é:

**O fim de uma etapa não significa o fim da nossa história.**

Samela é minha melhor amiga e uma irmã de coração. O site deve transmitir amizade, carinho, companheirismo e memórias compartilhadas, sem transformar o projeto em algo romântico.

Quero que seja uma memória viva da nossa amizade, que possa continuar recebendo fotografias, vídeos, prints e novas lembranças.

## 2. Análise inicial

Antes de modificar qualquer coisa:

1. Analise a estrutura atual do projeto.
2. Leia o `CLAUDE.md`, caso exista.
3. Leia o `REGISTRO-DO-ALBUM.md`, caso exista.
4. Leia o `HISTORICO-DE-VERSOES.md`, caso exista.
5. Analise o `index.html` e os arquivos relacionados.
6. Identifique as funcionalidades existentes.
7. Verifique onde estão armazenadas as imagens e os vídeos.
8. Identifique o repositório GitHub e sua configuração.

Não recrie o site do zero se ele já estiver funcionando. Preserve todo o conteúdo, as funcionalidades, as imagens, os textos e a identidade visual existentes.

Se algum arquivo de documentação não existir, crie-o.

## 3. Estrutura narrativa do álbum

Preserve a narrativa atual, seguindo esta organização:

1. Abertura com a imagem `FOTO-DE-ENTRADA`.
2. Como tudo começou.
3. Fragmentos de nós — fotos anteriores à separação escolar.
4. Pequenas coisas, grandes lembranças.
5. O fim de uma etapa, não da nossa história.
6. Mais que uma amizade, uma família que a vida escolheu.
7. Os capítulos que ainda estamos escrevendo — fotos posteriores à separação.
8. Entre mensagens e lembranças — prints de conversas.
9. Vídeos da nossa história — área exclusiva para vídeos.
10. Se algum dia você esquecer... — carta especial.
11. Até logo, não adeus — encerramento.

Se o site já tiver uma organização diferente e funcional, preserve-a e adapte apenas o necessário.

## 4. Fotografias e prints

Organize as fotografias nestas categorias:

1. Foto de antes da separação escolar.
2. Foto de depois da separação escolar.
3. Print de conversa.

Utilize esta estrutura:

```text
fotos/
├── antes-da-separacao/
├── depois-da-separacao/
└── conversas/
```

Regras:

- Analise os nomes e extensões reais dos arquivos.
- Preserve os nomes originais sempre que possível.
- Não invente arquivos, datas ou acontecimentos.
- Não exclua nem substitua imagens sem autorização.
- Preserve a proporção original das imagens.
- Evite cortes desnecessários.
- Utilize `FOTO-DE-ENTRADA` na abertura, conforme o arquivo correspondente encontrado no projeto.

## 5. Otimização e compressão de imagens

**Quero que todas as imagens utilizadas no site sejam otimizadas para ocupar menos espaço e carregar mais rápido, sem perder desnecessariamente a qualidade visual.**

Implemente um sistema de otimização de imagens seguindo estas regras:

### Formatos

- Prefira WebP para imagens otimizadas, por oferecer boa qualidade com tamanho reduzido.
- Utilize AVIF quando houver suporte adequado e quando realmente resultar em arquivos menores.
- Mantenha JPEG ou PNG quando forem necessários por compatibilidade ou características da imagem.
- Não converta imagens de forma que prejudique transparências, cores ou qualidade.

### Preservação dos originais

- Nunca sobrescreva os arquivos originais enviados por mim.
- Mantenha os originais em uma pasta separada, como `originais/`, ou preserve a estrutura atual se já existir uma organização adequada.
- Crie versões otimizadas para serem utilizadas no site.
- Não exclua os originais depois da conversão.
- Não faça compressão destrutiva repetida sobre uma imagem já comprimida.

### Qualidade e tamanho

- Reduza dimensões excessivas quando a imagem for muito maior do que o necessário para sua exibição.
- Mantenha resolução suficiente para telas de celulares e computadores.
- Utilize compressão equilibrada, priorizando boa aparência e redução de tamanho.
- Evite imagens gigantes sendo carregadas em miniaturas.
- Gere miniaturas para galerias quando isso ajudar a reduzir o carregamento.
- Preserve a proporção original.
- Não aumente artificialmente imagens pequenas.

### Carregamento do site

Implemente:

- `loading="lazy"` nas imagens que não aparecem inicialmente na tela.
- `decoding="async"` quando apropriado.
- Imagens responsivas com `srcset` e `sizes`, se necessário.
- Miniaturas leves nas galerias.
- Carregamento da imagem em tamanho maior somente quando o usuário abrir a visualização ampliada.

A imagem de abertura pode ter uma versão otimizada própria, com tamanho adequado para o espaço em que será exibida.

### Verificação

Depois de otimizar:

- Compare o tamanho dos arquivos originais e otimizados.
- Informe quanto espaço foi economizado.
- Verifique se as imagens continuam visualmente boas.
- Confirme que todos os caminhos utilizados no site estão corretos.
- Não remova arquivos originais.
- Não otimize novamente arquivos que já estejam adequadamente otimizados sem necessidade.

Se não houver uma ferramenta de otimização disponível, explique a limitação e utilize uma alternativa segura. Não invente que as imagens foram comprimidas se isso não foi realizado.

## 6. Vídeos

Crie uma área exclusiva chamada:

**Vídeos da nossa história**

Ela deve ser separada das fotografias e dos prints.

### Categorias dos vídeos

1. **Samela:** vídeos em que Samela aparece individualmente.
2. **Gabriel:** vídeos em que Gabriel aparece individualmente.
3. **Zueira:** vídeos engraçados, brincadeiras e momentos espontâneos.
4. **Os dois:** vídeos em que Samela e Gabriel aparecem juntos.

A categoria **Os dois** deve ser utilizada especificamente para vídeos dos dois juntos.

Organize os vídeos assim:

```text
videos/
├── samela/
├── gabriel/
├── zueira/
└── os-dois/
```

### Funcionamento

A área de vídeos deve:

- Apresentar as quatro categorias.
- Permitir navegar entre elas.
- Exibir vídeos em uma galeria organizada.
- Ter player com controles de reprodução, pausa e volume.
- Permitir tela cheia quando suportado.
- Ser responsiva.
- Não reproduzir vídeos automaticamente.
- Não iniciar áudio automaticamente.
- Preservar a proporção dos vídeos.
- Exibir uma mensagem adequada quando uma categoria estiver vazia.

Não crie vídeos fictícios.

### Tamanho dos vídeos

Verifique o tamanho dos vídeos antes de adicioná-los ao repositório.

Prefira formatos compatíveis com navegadores, como MP4 com H.264.

Não comprima, converta ou exclua vídeos sem autorização. Se um vídeo for muito grande para o GitHub, avise-me e apresente alternativas antes de enviá-lo para outro serviço.

## 7. Perguntar antes de adicionar arquivos

Sempre que eu enviar imagens, prints ou vídeos, verifique se já informei a categoria.

Se não estiver clara, pergunte antes de modificar qualquer arquivo.

### Para fotografias e prints

1. Foto de antes da separação escolar.
2. Foto de depois da separação escolar.
3. Print de conversa.

### Para vídeos

1. Samela.
2. Gabriel.
3. Zueira.
4. Os dois.

Se eu enviar vários arquivos, pergunte a categoria de cada um.

Se a categoria já estiver claramente informada, não pergunte novamente.

Não classifique automaticamente pelo nome, aparência, data ou conteúdo sem minha confirmação.

Antes de receber minha resposta:

- Não mova arquivos.
- Não altere o site.
- Não atualize os registros.
- Não crie uma nova versão.

Se eu enviar fotos e vídeos na mesma mensagem, pergunte as categorias correspondentes de cada tipo.

## 8. Atualização contínua

Sempre que eu enviar novos materiais:

1. Analise os arquivos recebidos.
2. Identifique se são fotos, prints ou vídeos.
3. Verifique se a categoria foi informada.
4. Pergunte quando necessário.
5. Coloque os arquivos na pasta correspondente.
6. Otimize as imagens para o site, preservando os originais.
7. Atualize o site.
8. Preserve os conteúdos antigos.
9. Atualize o registro do álbum.
10. Atualize o histórico de versões.
11. Verifique se tudo continua funcionando.
12. Informe as alterações realizadas.

As fotos posteriores à separação devem entrar em **Os capítulos que ainda estamos escrevendo**.

Os prints devem entrar em **Entre mensagens e lembranças**.

Os vídeos devem ficar exclusivamente em **Vídeos da nossa história**.

## 9. Registro do álbum

Crie ou atualize `REGISTRO-DO-ALBUM.md`.

Para cada arquivo, registre:

- Nome original.
- Nome da versão otimizada, se houver.
- Tipo de material.
- Categoria.
- Data em que foi adicionado.
- Data do momento registrado, caso eu informe.
- Legenda ou contexto, caso exista.
- Seção em que aparece.
- Versão em que foi adicionado.

Registre também a otimização das imagens, incluindo o tamanho original, o tamanho otimizado e a economia de espaço, quando essas informações puderem ser verificadas.

Não invente dados.

## 10. Histórico de versões

Crie ou atualize `HISTORICO-DE-VERSOES.md`.

Utilize numeração sequencial:

- `v1.0` — versão inicial.
- `v1.1` — primeira atualização.
- `v1.2` — segunda atualização.
- `v1.3` — terceira atualização.

Consulte a última versão antes de criar uma nova.

Cada versão deve conter:

- Número.
- Data.
- Título.
- Quantidade de arquivos adicionados.
- Tipo de material.
- Categoria.
- Nome dos arquivos.
- Seções atualizadas.
- Alterações realizadas.
- Otimizações de imagens realizadas, quando houver.

Exemplos:

- `v1.1 — Adicionadas fotos de antes da separação`
- `v1.2 — Adicionadas fotos de depois da separação`
- `v1.3 — Adicionados prints de conversas`
- `v1.4 — Adicionados vídeos da categoria Samela`
- `v1.5 — Adicionados vídeos da categoria Gabriel`
- `v1.6 — Adicionados vídeos de Zueira`
- `v1.7 — Adicionados vídeos da categoria Os dois`
- `v1.8 — Otimização das imagens do álbum`

Esses exemplos são apenas modelos. Registre somente alterações realmente realizadas.

Cada atualização concluída deve gerar uma nova versão. Não crie versões quando nenhuma alteração tiver sido feita.

## 11. Design e experiência

Preserve a identidade visual existente:

- Design minimalista e elegante.
- Aparência de álbum editorial.
- Tons claros e neutros.
- Títulos serifados e textos sem serifa.
- Espaçamentos bem trabalhados.
- Animações discretas.
- Galerias organizadas.
- Responsividade para celulares e computadores.
- Navegação intuitiva.

A área de vídeos deve seguir a mesma identidade visual.

Evite excesso de cores, estética romântica, animações exageradas, música automática e reprodução automática de vídeos.

## 12. Tecnologias

O projeto deve continuar utilizando:

- HTML.
- CSS.
- JavaScript puro.

Mantenha tudo em `index.html`, com CSS dentro de `<style>` e JavaScript dentro de `<script>`, caso essa seja a estrutura atual.

Não introduza frameworks ou dependências desnecessárias.

Mantenha o código organizado e verifique o funcionamento das galerias, players, botões e navegação.

## 13. GitHub e GitHub Pages

O repositório deve ser **PÚBLICO**.

Nome:

`memorias-samela`

Quero utilizar o GitHub Pages para publicar o site.

- Se o repositório não existir, crie-o como público.
- Se já existir, verifique sua configuração.
- Configure o GitHub Pages.
- Não torne o repositório privado.
- Não exponha tokens, senhas ou credenciais.
- Não invente links.
- Só informe que o site foi publicado depois de confirmar.

Não faça push automaticamente sem minha autorização explícita.

Quando eu autorizar:

1. Verifique os arquivos modificados.
2. Atualize o histórico de versões.
3. Crie um commit com mensagem clara.
4. Envie as alterações.
5. Confirme o push.
6. Verifique se o GitHub Pages recebeu a atualização.

Exemplos de commits:

- `feat: adiciona fotos de antes da separação`
- `feat: adiciona fotos de depois da separação`
- `feat: adiciona prints de conversas`
- `feat: adiciona videos da categoria samela`
- `feat: adiciona videos da categoria gabriel`
- `feat: adiciona videos de zueira`
- `feat: adiciona videos dos dois`
- `perf: otimiza imagens do album`
- `docs: atualiza historico de versoes`

## 14. Privacidade

Como o repositório será público, qualquer pessoa poderá acessar os arquivos publicados.

Antes de publicar fotos, vídeos ou prints, verifique se podem expor:

- Telefones.
- Endereços.
- Conversas privadas.
- Dados escolares.
- Informações pessoais de terceiros.
- Conteúdos que possam causar constrangimento.

Se identificar algo potencialmente sensível, avise-me antes de publicar. Não altere nem oculte conteúdos automaticamente.

## 15. Regras fundamentais

1. Nunca apague fotos, vídeos ou prints antigos sem autorização.
2. Nunca substitua conteúdos existentes sem necessidade.
3. Nunca invente histórias, datas ou acontecimentos.
4. Nunca classifique arquivos sem confirmação quando a categoria não estiver informada.
5. Diferencie fotos anteriores, fotos posteriores e prints.
6. Diferencie as quatro categorias de vídeos.
7. Otimize as imagens utilizadas no site para reduzir tamanho e tempo de carregamento.
8. Preserve os arquivos originais.
9. Atualize o registro e o histórico de versões.
10. Preserve a identidade visual do álbum.
11. Verifique o funcionamento do site antes de finalizar.
12. Se faltar informação, pergunte.
13. Mantenha o repositório público.
14. Não faça push sem minha autorização.
15. Não afirme que publicou ou enviou algo sem confirmação real.
16. Não crie versões fictícias.
17. Não adicione arquivos que não foram recebidos.
18. Preserve tudo o que já funciona.

## 16. Objetivo final

Quero que o álbum seja uma memória viva da nossa amizade.

Ele deve guardar fotografias de antes e depois da separação escolar, prints de conversas, vídeos da Samela, vídeos do Gabriel, vídeos de zueira e vídeos dos dois juntos.

Quero que o site continue leve, rápido e organizado, mesmo conforme novas lembranças forem adicionadas.

Samela deve poder voltar ao álbum no futuro e encontrar não apenas o que já aconteceu, mas também os momentos que ainda vamos viver.

**Esse álbum nunca estará completamente pronto, porque nossa amizade ainda está sendo escrita.**

Comece analisando o projeto existente. Implemente as alterações necessárias, atualize a documentação e verifique o funcionamento de tudo.

Ao finalizar, apresente um resumo com:

- Arquivos criados ou modificados.
- Funcionalidades adicionadas.
- Categorias implementadas.
- Imagens otimizadas e economia de espaço, se verificável.
- Versão registrada.
- Testes realizados.
- Situação do GitHub Pages.
- Pendências que dependem da minha autorização.