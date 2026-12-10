# Controle de Pagamento de Contas: arquitetura, segurança e limites

Documento técnico do produto da Onda 2 da suíte da Luduranoficiall. Preço público a partir de R$ 77, a partir de US$ 16 e a partir de € 13, sempre em a partir de, definido após pesquisa de mercado de 10/12/2026 registrada fora do repositório, na pasta do produto.

## 1. Decisão de arquitetura

Página única em `index.html`, com HTML, CSS e JavaScript puros, sem servidor, banco externo, build, pacotes ou dependências. Eu escolhi assim pelo padrão da suíte: entrega imediata no celular e no computador, privacidade por construção porque não existe caminho de rede para o dado sair, e custo de operação zero em hospedagem estática. O preço da decisão está nos limites: sem sincronização, sem alerta em nuvem e sem conexão bancária. Eu declaro isso na página e no README em vez de prometer recurso pela metade.

## 2. Estrutura

```text
controle-de-pagamento-de-contas/
  index.html            produto completo
  README.md             uso, preço, privacidade e limites
  docs/arquitetura.md   este documento
  tests/test.js         testes com Node, sem dependências
```

## 3. Lógica pura testável

Toda regra de negócio vive entre os marcadores `LOGICA PURA INICIO` e `LOGICA PURA FIM` do `index.html`, sem documento, janela ou armazenamento. O teste extrai esse trecho real e exercita exatamente o código do navegador, sem cópia paralela.

| Função | Responsabilidade |
|---|---|
| `dataValida`, `formatarData` | Datas reais em AAAA-MM-DD, com ano bissexto, e exibição brasileira |
| `adicionarMeses`, `adicionarDias`, `diferencaDias` | Aritmética de datas em UTC, com dia preso ao fim do mês curto |
| `gerarDatas`, `gerarSerie` | Recorrência controlada de 1 a 36 ocorrências, futuras sempre pendentes |
| `sanitizarConta`, `sanitizarLista` | Validação completa, descarte de corrompidos e ids repetidos |
| `diasAtraso`, `situacao` | Pago, atrasado com dias, vence hoje ou pendente |
| `resumo`, `filtrar`, `ordenar` | Indicadores, filtros combinados e ordem por vencimento |
| `calendarioMes` | Células do mês com deslocamento do primeiro dia e contas por dia |
| `escaparCSV`, `gerarCSV` | CSV brasileiro com escape e neutralização de fórmula de planilha |

## 4. Recorrência sem fantasma

A recorrência é materializada na criação, nunca calculada de forma infinita na leitura. Quem pede 12 ocorrências recebe 12 registros reais, editáveis e excluíveis um a um, ligados pelo campo de série. O teto é 36 por geração. A data de cada ocorrência nasce sempre da data original, então 31 de janeiro vira 28 de fevereiro e volta a 31 de março, sem deriva acumulada. Ocorrências futuras nascem pendentes e sem comprovante, porque comprovante de pagamento que ainda não aconteceu não existe. Editar uma ocorrência não reescreve a série, o que respeita reajuste de aluguel e conta de luz que muda todo mês.

## 5. Datas e dinheiro

Datas são texto AAAA-MM-DD e toda conta de calendário roda em UTC, longe de fuso e horário de verão. Só o hoje da tela vem do relógio local do aparelho. Valores são números positivos arredondados em centavos na entrada e nas somas, com teto de sanidade. Vencimento de hoje não é atraso. Atraso começa no dia seguinte e conta dias corridos, sem inventar juros nem multa do credor.

## 6. Persistência e segurança

Os dados ficam em `localStorage`, na chave própria do produto, em JSON comum. Eu não anuncio criptografia que não existe: chave guardada ao lado do dado não protege ninguém. A cada leitura a lista inteira passa pela sanitização, então registro corrompido ou adulterado cai fora sem derrubar a página. A renderização usa somente `textContent`, sem `innerHTML` com dado do usuário. A política de segurança de conteúdo bloqueia recursos externos por padrão, e a página não carrega fonte, script ou imagem de fora. No CSV, célula que começa como fórmula recebe apóstrofo na frente.

Limites reais: aparelho desbloqueado expõe o controle, limpar o navegador apaga os dados, não há cópia automática nem sincronização, e o CSV exportado é arquivo comum. A recomendação de exportar o CSV como cópia de segurança está no rodapé do produto.

## 7. Interface e acessibilidade

Padrão preto e dourado da Luduranoficiall. Cartões de indicadores, calendário mensal em grade de sete colunas que encolhe no celular, formulário, filtros e tabela com rolagem horizontal só onde ela protege a leitura. Rótulos ligados aos campos, foco visível, botões de ação com nome para leitor de tela, avisos em região viva e contraste pensado para atraso não depender só de cor, porque o texto diz os dias. A impressão troca para fundo branco e esconde formulário, filtros e botões. O WhatsApp oficial fica em um toque, em qualquer tela.

## 8. Testes

`node tests/test.js` roda a bateria sem dependências: datas impossíveis e bissextas, sanitização, ida e volta da persistência em JSON, fevereiro com dia 31, virada de mês e de ano, teto de recorrência, série sem comprovante copiado, atrasos, totais, filtros, calendário, CSV, preço visível, WhatsApp, CNPJ, CSP, ausência de recurso externo e zero travessões em produto e documentos.

## 9. Publicação e evolução

O produto é estático e sobe em qualquer hospedagem de arquivo único. Evoluções compatíveis, sem quebrar dados salvos: importação do CSV próprio, edição em massa da série com confirmação e lembrete local do navegador. Alerta em nuvem, banco conectado e sincronização exigiriam servidor e conta, ou seja, outro produto com outro preço e outra conversa de privacidade. Eu sou Lucas Duran, da Luduranoficiall, empresa de São José dos Campos, SP, 100% home office, CNPJ MEI 65.222.435/0001-26, WhatsApp https://wa.me/5512996262600
