# Poké Breed Manager

Aplicação web independente para planejar cruzamentos no PokeAFK.io.

## Funcionalidades
- Cadastro manual da coleção com espécie, sexo e seis IVs.
- Persistência local no navegador.
- Importação/exportação JSON.
- Importação assistida por print com OCR no navegador e revisão antes de salvar.
- Otimizador com cruzamentos da mesma espécie e exceções documentadas: família Nidoran e Tauros + Miltank.
- Identificação da primeira forma do ovo para as linhas evolutivas mapeadas (inclui os bebês Pichu, Cleffa, Igglybuff, Azurill e Wynaut).
- Registro local de uma dupla ativa por vez, consumo de um uso de cada Pokémon, conclusão após 24 horas e recuperação automática de um uso por dia completo longe do criador.
- Bloqueio das 50 espécies que a Poképédia classifica como não reproduzíveis: 21 lendários, 18 sem gênero e 11 de sexo único sem exceção.
- Comparação dos seis IVs individuais dos pais.
- Dois objetivos de ranking: maior IV total ou equilíbrio dos IVs mais baixos.
- Estimativa média de ganho conforme a alimentação e referência às probabilidades publicadas.

## Executar
Abra `index.html` no navegador ou publique esta pasta como site estático independente no Cloudflare Pages.

## Compatibilidade do catálogo
O otimizador impede o uso de espécies lendárias, sem gênero e de sexo único sem exceção. O catálogo mostra as três categorias e seus nomes. As exceções oficiais continuam liberadas:
- Nidoran♂ + Nidoran♀.
- Nidorino + Nidorina.
- Nidoking + Nidoqueen.
- Tauros + Miltank (filhote Miltank).

A Poképédia informa que 336 das 386 espécies podem reproduzir. O bloqueio atual agrupa as 50 espécies inferidas das categorias (lendários, sem gênero e sexo único); a página oficial descreve as categorias, mas não publica uma lista nominal única para validação automática. O pareamento comum continua exigindo um macho e uma fêmea da mesma espécie; não cruza formas evolutivas diferentes fora das exceções acima. Se o jogo atualizar sua lista, o catálogo deverá ser revisado.

## Como funciona o otimizador
1. Cadastre os Pokémon com espécie, sexo, seis IVs e reproduções disponíveis.
2. Escolha “Priorizar IV total” para ranquear pela média total dos pais ou “Melhorar os IVs mais baixos” para favorecer casais com distribuição individual mais equilibrada.
3. Escolha a alimentação para ver o ganho médio publicado e a chance de ovo.
4. Confira a média de cada atributo exibida em cada casal. Esses valores são médias dos IVs dos pais, não uma previsão exata dos IVs do filhote.
5. Use “Registrar envio ao criador” para marcar uma dupla como ocupada por 24 horas. Ao concluir, informe se houve ovo. O controle é local e deve ser atualizado manualmente se você fizer o cruzamento diretamente no jogo.

## Importação por print
1. Abra o resumo do Pokémon no PokeAFK.io e faça um print nítido.
2. Selecione a imagem em “Importar Pokémon por print / imagem”.
3. Clique em “Reconhecer texto do print”.
4. Revise o texto OCR e os campos interpretados antes de salvar.

Na primeira utilização, é necessária conexão com a internet para carregar a biblioteca OCR. O reconhecimento é executado no navegador; a imagem não é enviada ao projeto. OCR pode confundir caracteres, então revise os campos.

## Limitações conhecidas
- Os dados ficam locais ao navegador; ainda não há login ou sincronização em nuvem.
- A importação por print ainda precisa ser validada com capturas reais da interface.
- O otimizador usa médias e regras publicadas; não prevê os seis IVs exatos do filhote.
- O mapa de primeira forma cobre as linhas evolutivas já cadastradas no código, mas ainda não é um catálogo completo e validado de todas as 386 espécies. Espécies sem mapeamento aparecem com o nome cadastrado.
- O controle de dupla e descanso é um auxiliar local: não se conecta à conta do jogo, não detecta cruzamentos feitos fora do gerenciador, não valida a quantidade de Pokémon na equipe nem o limite de 20 ovos. A dupla extra da guilda dona do castelo também não está modelada.
- As espécies raras/variantes seguem as regras da espécie-base, salvo se o jogo as tratar de outra forma.

## Fontes das regras
- https://pokeafk.io/pokepedia/guia/acasalamento
- https://pokeafk.io/pokepedia/guia/ivs-naturezas
- https://pokeafk.io/pokepedia/guia/pokedex-e-pc
