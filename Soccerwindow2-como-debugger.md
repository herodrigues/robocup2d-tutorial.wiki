**Tutorial anterior: [Rodando uma partida com o agent2D](https://github.com/robocup2d/wiki/wiki/Rodando-uma-partida-com-o-agent2d)**

O SoccerWindow2 é um poderoso monitor que pode ser usado como debugger inclusive com a partida rodando.

Abra um terminal e inicie o SoccerWindow2:
```bash
$ soccerwindow2 &
```

_Se não deseja executar o soccerwindow pelo terminal, você pode adicioná-lo no menu de aplicações da sua distribuição Linux. Leia sobre isso [aqui](https://developer.gnome.org/integration-guide/stable/desktop-files.html.en)_

No menu, abra _Monitor > Launcher_ Dialog ou simplesmente Ctrl+X:

Coloque o caminho para o script start.sh (fica na pasta src) dos dois times seguido dos argumentos _--debug --debug-connect-server_. Se deseja visualizar informações das duas equipes, coloque os argumentos de debug nas duas.

As equipes entrarão em campo e o servidor será iniciado. 
As informação de debug ainda não aparece, pois é necessário escolher em qual membro ou membros das equipes você desejar manter o foco.

No menu, vá em _Debug > View Preference_ ou simplesmente Ctrl+V. Na aba _Object_, vá na seção _Player Selection_ e escolha entre os seguintes items:
- **Auto left**: visualiza informações de todos os jogadores do time que está do lado esquerdo do campo
- **Left number X**: visualiza informações do jogador número X do time que está do lado esquerdo do campo 
- **Left coach**: visualiza informações do técnico do time que está do lado esquerdo do campo 
- **Auto right**: visualiza informações de todos os jogadores do time que está do lado direito do campo
- **Right number X**: visualiza informações do jogador número X do time que está do lado direito do campo 
- **Right coach**: visualiza informações do técnico do time que está do lado direito do campo 

Pressione Ctrl+K para iniciar a partida.
Obs: como o rcssserver não foi iniciado em auto_mode=on, será preciso dar Kick off na partida novamente após 3000 ciclos (meio-tempo da partida).


Após o término da partida, é preciso salvar o arquivo rcg da partida e os arquivos do debug. NÃO FINALIZE O PROCESSO DO RCSSSERVER!

Salvar o arquivo rcg: File > Save rcg file
Salvar os logs: File > Save Debug View

Para realizar o debug após o término da partida, abra o arquivo rcg e os logs:
File > Open rcg file
File > Open debug view

Debug message: é necessário abrir os logs (.dcl)
- Visualizar mensagens específicas
- Mostrar/oculta opções no debug (last seen position, view self, ball, etc)

Em view > view preference, na aba Object, na seção Player Selection você pode visualizar as informações do debug para um determinado jogador/técnico ou para o time todo.
