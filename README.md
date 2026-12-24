# כוכבי היום

App (PWA) de rotina diária para crianças: tarefas do dia, estrelas, mesada, figurinhas e um bichinho que cresce.

## Funcionalidades

**Crianças**
Quatro telas, com botões embaixo: Hoje, Álbum, Loja e Casa.

- **Hoje:** uma tarefa grande por vez, com "terminei", timer e 🔊 leitura em voz alta (ativar por criança em ילדים).
  A parte do dia (🌅 ☀️ 🌙) é escolhida pela hora, e a criança pode trocar. "כל המשימות" mostra a lista e permite desmarcar.
- ❓ **Tarefas com pergunta** (ex.: lixo, "הפח מלא?"): responder "não precisa hoje" também completa a tarefa,
  e os pais veem essa resposta ao conferir o dia.
- 🎲 **Tarefa para escolher:** a criança escolhe uma entre 3 sugestões, sorteadas por dia.
- 🎁 Presente ao terminar cada parte do dia: escolhe 1 de 2 figurinhas, que vão para 6 páginas-surpresa (sem bônus em ₪).
- ✉️ Missão secreta do dia: opcional, vale uma ⭐ para a meta da família.
- 🥚 Bichinho próprio: a criança escolhe entre 18, ele cresce com as tarefas (cerca de 5 dias) e depois vai morar no 🏞️ parque.
- 📖 Álbum com 9 páginas temáticas (9 adesivos cada) e 3 raridades: comum (todo dia completo), 💎 rara (a cada 3 dias
  seguidos, ou 15% de sorte) e ✨ brilhante (semana perfeita). Página completa dá um bônus em ₪ (padrão 3 ₪, em ⚙️).
- 🛍️ Loja de prêmios, dinheiro, estrelas da semana e 🎯 meta de poupança.
- 🏡 **Casa:** meta da família, o que os irmãos já fizeram hoje (só para ver, com envio de 👏) e 💛 o momento bom do dia.
  Os momentos de todos aparecem juntos na sexta e no sábado.
- Textos no masculino/feminino/neutro conforme escolhido para cada criança.

**Pais** (código de 4 dígitos)
- ✅ **Aprovação do dia** (ligada por padrão, desliga em ⚙️): quando a criança marca todas as tarefas, o dia fica
  ⏳ esperando. Um dos pais confere (🔍 abre o dia, dá para desmarcar o que não foi feito) e aprova; só então vêm
  a estrela, o dinheiro e o adesivo. A criança vê a comemoração assim que o dia é aprovado.
- 📋 Tarefas por dia da semana (escolher vários dias ao criar), tarefas só para uma data 📌, 🔄 revezamento entre irmãos, ✅ tarefas que precisam de aprovação.
- 🙈 Esconder tarefa: o botão 🙈 esconde a tarefa (em todos os dias daquela criança) sem apagar; 👁️ traz de volta.
- ❓ Pergunta antes da tarefa e 🎲 tarefa para escolher (as sugestões são editáveis em 📋).
- 🏡 Meta da família: nome e número de estrelas, em 🎁. Missão secreta e painel dos irmãos podem ser desligados em ⚙️.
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
