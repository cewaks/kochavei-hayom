# כוכבי היום

App (PWA) de rotina diária para crianças: tarefas do dia, estrelas, mesada, figurinhas e um bichinho que cresce.

## Funcionalidades

**Crianças**
- Lista de tarefas do dia (manhã / depois da escola / noite opcional), "próxima tarefa", timer e horário.
- 🔊 Leitura em voz alta das tarefas (ativar por criança em ילדים).
- Estrela + dinheiro por dia completo, bônus semanal opcional, sequência 🔥, figurinhas, bichinho.
- 🐛 Bichinho que evolui de verdade: 6 formas permanentes conforme o total de dias completos (0, 3, 8, 15, 30 e 50),
  com o caminho de evolução na tela e comemoração quando muda de forma.
- 📖 Álbum de adesivos com 9 páginas temáticas (9 adesivos cada) e 3 raridades:
  comum (todo dia completo), 💎 rara (a cada 3 dias seguidos, ou 15% de sorte) e ✨ brilhante (semana perfeita).
  Página completa dá um bônus em ₪ (padrão 3 ₪, configurável em ⚙️). Adesivos novos vão para a página mais
  perto de ser completada e não se repetem enquanto faltar algum daquela raridade.
- 🛍️ Lojinha de prêmios e 🎯 meta de poupança.
- Textos no masculino/feminino/neutro conforme escolhido para cada criança.

**Pais** (código de 4 dígitos)
- ✅ **Aprovação do dia** (ligada por padrão, desliga em ⚙️): quando a criança marca todas as tarefas, o dia fica
  ⏳ esperando. Um dos pais confere (🔍 abre o dia, dá para desmarcar o que não foi feito) e aprova; só então vêm
  a estrela, o dinheiro e o adesivo. A criança vê a comemoração assim que o dia é aprovado.
- 📋 Tarefas por dia da semana (escolher vários dias ao criar), tarefas só para uma data 📌, 🔄 revezamento entre irmãos, ✅ tarefas que precisam de aprovação.
- 📆 Semana especial: esconder tarefas normais só numa semana escolhida (ou todas) e pôr outras no lugar;
  na semana seguinte tudo volta ao normal.
- 🎁 Dinheiro, loja de prêmios, pedidos a entregar, metas.
- 📅 Histórico: tocar num dia para ver/marcar tarefas, dar/tirar estrela, marcar 🏖️ folga ou 🤒 doença (também com antecedência e em intervalo de datas).
- 📊 Relatório: últimas 4 semanas, humor, tarefas mais esquecidas.
- 👧 Crianças: nome, código, cor, bichinho, sons, voz, gênero, 🙈 esconder temporariamente (com data de volta).
- ⚙️ Valores, bônus semanal, 🎉 feriados judaicos automáticos (calendário hebraico do navegador), 💾 backup e restauração, ↩ desfazer depois de apagar.
- No celular da criança a área dos pais fica escondida: segurar o ⭐ do topo por ~3 segundos abre o código dos pais.

## Segurança

Os dados ficam no Firestore em `families/<id>`. Publique as regras de `firestore.rules`
(Firebase Console → Firestore → Rules) para que ninguém consiga listar famílias.
O link de convite dá acesso total à família: não compartilhe fora de casa.
Os códigos (PIN) protegem contra as crianças, não contra quem tem o link.
