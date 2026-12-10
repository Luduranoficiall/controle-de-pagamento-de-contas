# Controle de Pagamento de Contas

Eu fiz este produto para responder a pergunta que mais custa juros no mês: o que vence, o que já atrasou e onde está anotado o comprovante do que eu já paguei. Em uma tela só você vê o calendário mensal dos vencimentos, o total em atraso com os dias contados e a lista completa das contas.

Preço oficial: a partir de R$ 77, pagamento único. Para quem compra de fora do Brasil, a partir de US$ 16 ou a partir de € 13.

## O que diferencia este produto

O Controle de Contas da minha suíte organiza contas. Este aqui cuida do ato de pagar no prazo:

- Calendário mensal de pagamentos, com navegação entre meses, hoje contornado e cada conta no dia do vencimento, em verde quando paga, dourado quando pendente e vermelho quando atrasada.
- Recorrência controlada: semanal, mensal, a cada 2, 3 ou 6 meses e anual. Você escolhe de 2 a 36 ocorrências e eu gero somente essas, uma por uma. Nada de lançamento fantasma infinito crescendo sozinho. Conta do dia 31 cai no último dia de fevereiro e volta ao dia certo no mês seguinte.
- Atraso destacado com os dias contados, no cartão do topo, na linha da tabela e no calendário.
- Comprovante anotado por conta: código do Pix, protocolo do banco ou onde o arquivo está guardado. É anotação em texto, sem upload e sem documento em servidor.
- Vencimento, status pago ou pendente, data do pagamento e marcação de pago em um toque.

## Funcionalidades

- Quatro indicadores: total em atraso com o maior atraso, a pagar neste mês, pago neste mês e vencimentos dos próximos 7 dias.
- Onze categorias prontas, de moradia e energia até impostos, fornecedores e assinaturas.
- Editar e excluir cada ocorrência sem mexer nas outras da série.
- Filtros por período, situação, categoria e busca por nome ou comprovante.
- Exportação em CSV dos filtrados, no padrão brasileiro, com situação, dias de atraso e comprovante.
- Impressão ou PDF pelo navegador, com calendário e lista em folha limpa.
- Responsivo no celular, rótulos ligados aos campos, foco visível, botões nomeados e avisos anunciados para leitor de tela.
- Botão de WhatsApp em um toque para falar comigo.

## Como usar

Abra o `index.html` em qualquer navegador moderno. Cadastre a conta com valor e vencimento. Se ela se repete, escolha a recorrência e quantas ocorrências você quer gerar agora. Quando pagar, marque como paga na linha da conta e anote o comprovante editando o lançamento. Confira o calendário no começo da semana e exporte o CSV de vez em quando como cópia de segurança.

## Privacidade e limites, sem maquiagem

Eu não vendo falsa criptografia. Os dados ficam no armazenamento local do navegador, neste aparelho, em JSON comum. Não há conta, servidor, chamada de rede, conexão com banco, alerta automático em nuvem nem sincronização entre celular e computador. Quem abre o seu aparelho desbloqueado pode ver o controle, então a proteção real é a senha do aparelho. Limpar os dados do navegador apaga o controle daquele navegador. O CSV também é arquivo comum, sem senha, e merece lugar seguro. O produto organiza pagamentos, mas não paga conta por você, não calcula juros do credor e não substitui contador nem documento fiscal.

## Como rodar e testar

Nenhuma instalação para usar. Para servidor local: `python3 -m http.server 8000`. Testes da lógica real do `index.html`, com Node: `node tests/test.js`. A bateria cobre datas, fevereiro e ano bissexto, virada de mês e de ano, recorrência com teto, atrasos, totais, filtros, calendário, CSV, sanitização, persistência, preço, WhatsApp, segurança da página e a regra de escrita da casa.

Detalhes em [docs/arquitetura.md](docs/arquitetura.md).

## Tecnologias

HTML, CSS e JavaScript puros em página única, sem dependências externas, sem build e sem fontes de fora. Dados em `localStorage`, validados a cada leitura.

## Sobre

Eu sou Lucas Duran, fundador da Luduranoficiall. A minha empresa é de São José dos Campos, SP, trabalha 100% home office e atende o Brasil inteiro, com contrato, sigilo e Nota Fiscal.

CNPJ MEI 65.222.435/0001-26

Site: https://www.luduranoficiall.com/produtos

WhatsApp: https://wa.me/5512996262600
