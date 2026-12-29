# HaxFlow Desktop

Seu HaxBall com visual novo, mais recursos e tudo em um só lugar.

O HaxFlow Desktop é um cliente do HaxBall para Windows. Ele abre o jogo oficial com uma interface própria e traz ferramentas de personalização, presença no Discord e um toque de anime nas partidas.

**Contato:** Discord **reiniersy**

## O que você ganha jogando

- **HaxBall oficial no app:** lista de salas, criar sala, links de convite, favoritos e tela cheia na partida.
- **Visual do seu jeito:** temas azul-gelo, violeta, oceano e âmbar, fundos variados e identidade personalizada com prévia, logo e cor de nick.
- **Partida em segundo plano:** o jogo fica em um painel compacto quando você navega por outras telas do app.
- **Ajustes rápidos:** mude partida compacta, notificações e Discord Rich Presence em um clique.
- **Pesquisa instantânea:** ache qualquer ajuste nas configurações só digitando.

## Personalização de jogo — HaxFlow Studio 2.8.3

O Studio vem integrado ao jogo e deixa a partida com a sua cara:

- **Asas de anime:** Ulquiorra, Marco, Hawks e Infernal, com escala ajustável de 50% a 160%.
- **Capas e haoris** com escala independente.
- **Efeitos de partículas:** chama, fumaça, gelo, eletricidade, folhas, brasas e poeira estelar. Combine com as asas do jeito que quiser.
- **Placar HaxFlow, bola personalizada, avatar e gráficos de campo.**
- **Sons personalizados** para os momentos do jogo.
- **Perfis prontos:** Muito leve, Desempenho, Equilibrado e Qualidade, além dos perfis de jogo.
- **Backup completo:** salve e restaure seus ajustes, cosméticos e perfis em um arquivo.

## Ferramentas extras

- **HaxBall All-in-one Tool 0.4.8:** recursos extras para salas e configurações.
- **Gerenciador de módulos:** ligue ou desligue cada recurso visual sem perder suas preferências.

## Discord Rich Presence via IPC local

Mostre no seu Discord que está jogando HaxFlow:

- Escolha o tipo de atividade: jogando, ouvindo, assistindo ou competindo.
- Crie várias frases que trocam sozinhas, com o tempo que você quiser.
- Use `{room}`, `{nick}` e `{status}` nas frases.
- Escolha imagens, tooltips e links.
- Veja a prévia de como vai ficar antes de salvar.
- Você decide se a sala e o nick aparecem. Compartilhar Sala e nick exige sua autorização.

## Distintivo HaxFlow nas salas

Conecte sua conta do Discord e entre no diretório de membros do HaxFlow. Quando outro jogador HaxFlow conectado está na mesma sala, os dois veem um distintivo.

- O login é opcional e fica salvo de forma criptografada no Windows.
- Nicks repetidos não recebem distintivo, para evitar confusão.
- O Player Auth fica criptografado no seu computador e não é enviado ao serviço.
- O serviço usa um Cloudflare Worker e só guarda dados básicos do perfil, preferências e hashes de sessão e sala.

## Atualizações automáticas

O app procura versões novas sozinho ao abrir e a cada 4 horas. Quando o download termina, aparece uma notificação do Windows avisando que a atualização está pronta. Clique nela para abrir o HaxFlow, vá em **Configurações → Atualizações do HaxFlow** e clique em **Reiniciar e atualizar** quando quiser. Se você fechar o app com o download já concluído, a atualização é instalada ao fechar.

As notificações podem ser desligadas em **Configurações**, em **Permitir notificações**.
