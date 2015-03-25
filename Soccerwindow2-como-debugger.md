**Tutorial anterior: [Rodando uma partida com o agent2D](https://github.com/robocup2d/wiki/wiki/Rodando-uma-partida-com-o-agent2d)**

O SoccerWindow2 é um poderoso monitor que pode ser usado como debugger inclusive com a partida rodando.

Existem duas maneiras para fazer o debug de uma partida: com o rcssserver rodando ou não.
Obviamente, o ideal é "debuggar" a partida depois que ela acaba, pois assim você terá os arquivos do log salvos para realizar outro debug quando quiser.

### Debug com a partida em andamento

Abre um terminal e inicie o SoccerWindow2:
```bash
$ soccerwindow2 &
```

_Se não deseja executar o soccerwindow pelo terminal, você pode adicioná-lo no menu de aplicações da sua distribuição Linux. Leia sobre isso [aqui](https://developer.gnome.org/integration-guide/stable/desktop-files.html.en)_

No menu, abra _Monitor > Launcher_ Dialog ou simplesmente Ctrl+X:

Coloque o caminho para o script start.sh (fica na pasta src) dos dois times seguido dos argumentos _--debug --debug-connect-server_. Se deseja visualizar informações das duas equipes, coloque os argumentos de debug nas duas.

Se quiser fazer o debug após o término da partida, é preciso salvar o arquivo rcg da partida e os arquivos do debug. NÃO FINALIZE O PROCESSO DO RCSSSERVER!

Salvar o arquivo rcg: File > Save rcg file
Salvar os logs: File > Save Debug View

Para realizar o debug após o término da partida, abra o arquivo rcg e os logs:
File > Open rcg file
File > Open debug view

Debug message: é necessário abrir os logs (.dcl)
- Visualizar mensagens específicas
- Mostrar/oculta opções no debug (last seen position, view self, ball, etc)

Em view > view preference, na aba Object, na seção Player Selection você pode visualizar as informações do debug para um determinado jogador/técnico ou para o time todo.
