# Roteiro da Apresentação – Aether Jets

Vídeo de até 10 minutos, 6 integrantes. Trechos em [colchetes] devem ser ajustados com os dados reais.

## Resumo

| # | Parte | Foco | Tempo |
|---|---|---|---|
| 1 | Introdução | Contexto e problema | 1:30 |
| 2 | Desenvolvimento | DER e banco de dados | 1:30 |
| 3 | Desenvolvimento | Estrutura e tecnologias | 1:00 |
| 4 | Resultados | Telas do cliente | 2:00 |
| 5 | Resultados | Compra e pagamento | 1:30 |
| 6 | Resultados | Painel admin, relatórios e encerramento | 2:00 |

Total ≈ 9 min (introdução 1–2, desenvolvimento 2–3, resultados 5–7).

## 1. Introdução (Integrante 1)
Olá, somos o grupo [nome do grupo] e vamos apresentar o Aether Jets, uma aplicação web para uma empresa de fretamento de jatos particulares. Hoje esse tipo de empresa costuma ter as informações espalhadas: clientes, passagens, aeroportos, frota, itens de catering e pacotes ficam em planilhas e controles separados. Isso gera retrabalho, erros de venda e dificuldade para acompanhar os resultados. Nosso problema foi centralizar tudo em um banco de dados único. O banco guarda o catálogo e as vendas, e um painel administrativo permite mantê-lo e acompanhá-lo.

## 2. DER e banco (Integrante 2)
Usamos PostgreSQL. O modelo tem 13 tabelas, que cobrem [região, país, estado, aeroporto, categoria de aeronave, aeronave, item de catering, pacote, cliente, passagem, trecho da passagem, catering da passagem e pagamento]. Relações principais: [um cliente tem várias passagens; a passagem tem origem e destino (aeroportos, pelo código ICAO) e uma aeronave; cada passagem tem vários trechos e vários itens de catering; cada passagem tem um pagamento (pix, crédito, débito, cheque ou transferência); região, país e estado hierarquizam os aeroportos]. Partimos do DER, passamos para o modelo relacional e aplicamos chaves primárias, estrangeiras e restrições. Criamos também 8 views para relatórios e uma função de trigger, `checa_pax_pacote`, que impede um pacote de pedir mais passageiros do que a aeronave comporta.

## 3. Estrutura e tecnologias (Integrante 3)
Três camadas:
- **Front-end:** páginas HTML (frota, cardápio, pacotes, passagens, pagamento).
- **Back-end:** servidor Node.js (`server.js`) com as rotas e as consultas SQL.
- **Banco:** PostgreSQL na porta 5432.

Fluxo: o usuário usa a tela, o servidor executa o SQL e devolve o resultado. O projeto tem pastas separadas para banco, documentação, imagens e testes.

## 4. Telas do cliente (Integrante 4)
- **Início:** acesso ao site.
- **Frota:** aeronaves disponíveis, vindas do banco.
- **Cardápio:** escolha do catering.
- **Pacotes:** ofertas prontas.
- **Empty Legs:** voos de retorno vazio com preço reduzido.

[Mostrar cada tela e citar de qual tabela vêm os dados.]

## 5. Compra e pagamento (Integrante 5)
Em Criar Passagem, o cliente escolhe origem, destino, tipo (ida ou ida e volta), passageiros, aeronave e catering. O sistema valida e grava a passagem. Na tela de Pagamento ele confirma a compra, e em Passagens consulta o que comprou. [Fazer uma compra completa ao vivo e mostrar o registro no banco com um SELECT.]

## 6. Admin, relatórios e encerramento (Integrante 6)
Após o login (usuário e senha de administrador), o administrador cadastra e edita frota, cardápio e pacotes, e acompanha as vendas. [Mostrar 2 ou 3 relatórios das views, por exemplo faturamento mensal, rotas mais vendidas, uso da frota, catering mais vendido, clientes, pagamentos, rede de aeroportos e pacotes.] Conclusão: o Aether Jets centraliza a operação em um banco consistente e entrega relatórios que antes não existiam. Obrigado pela atenção.

## Dicas
- As partes 4, 5 e 6 devem ocupar de 5 a 7 min, mostrando a aplicação rodando.
- Ensaiar com cronômetro; se passar de 10 min, cortar da parte 3.
- Gravar com `node server.js` rodando e o banco populado.
