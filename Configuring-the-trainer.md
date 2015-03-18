 

### SampleTrainer class

Like the coach (sample_coach) and the player (sample_player) there is a sample_trainer class. Basically, this class loads the 11 players and the coach team. However, you may allow the players to do nothing or simply execute specific tasks which go in the actionImpl method.

The SampleTrainer class extends the TrainerAgent class and it is recommended that you go through the librcsc source code and look at trainer_agent.cpp and trainer_agent.h files. Methods are documented and they are easy to understand by only analysing their source code. Some interesting methods of this class are:

```cpp
bool doMoveBall( const Vector2D & pos, const Vector2D & vel )
bool doMovePlayer( const std::string & teamname, const int unum, const Vector2D & pos )
bool doRecover()
bool doChangeMode( const PlayMode mode )
bool doChangePlayerType( const std::string & teamname, const int unum, const int type )
```

Open the file sample_trainer.cpp e find the actionImpl method. It is something like this:

```cpp
void
SampleTrainer::actionImpl()
{
    [...]
    //////////////////////////////////////////////////////////////////
    // Add your code here.

    //sampleAction();
    //recoverForever();
    //doSubstitute();
    //doKeepaway();
}
```

- sampleAction(): if a player is controlling the ball (if it is in the kickable area), then the trainer will put the ball in the field centre dropping it with a random speed.
- recoverForever(): calls doRecover() every 50 cycles (recovers players' stamina).
- doSubstitute(): changes players type. (To see players type, press Ctrl+H in the monitor during a match).

If you wish to use these methods, just uncomment the lines. The first method is not useful if you wish to train your team in specific game situations. This method is suitable when a desired game state is executed and you want to execute it again.
Even if you want to call sampleAction(), open its implementation and change the variable value s_state from 0 to 1 (if you do not do this then the trainer will not do anything except for starting a player which is in its kickable area).
The method implementation consists of a finite-state machine which uses a switch and the variable s_state to store the currente state.

### Configurando o trainer

Vá até a pasta src da sua equipe e abra o arquivo train.sh.

- Formação

Localize esta linha:
```bash
config_dir="${DIR}/formations-train"
```

Com isso, você estará indicando onde estão os seus arquivos de formações. Se não souber editar formações, veja o tutorial [criando formações com o fedit](https://github.com/herodrigues/robocup2d/wiki/Criando-forma%C3%A7%C3%B5es-com-o-fedit).
Obviamente, você pode utilizar a pasta formations-dt. Mas, como o objetivo é utilizar suas próprias formações de treino, é ideal que você as faça.

Localize esta linha:
```bash
trainer="${DIR}/helios_trainer"
```
E substitua pelo nome do executável do trainer da sua equipe.

- Jogadores

As linhas a seguir efetuam o carregamento dos jogadores e do técnico. Você irá encontrar boa parte comentada. O código original carrega apenas um jogador.
```bash
OPT="-h ${host} -t ${teamname}"
OPT="${OPT} --player-config ${config} --config_dir ${config_dir}"
OPT="${OPT} ${debugopt}"

#if [ $number -gt 0 ]; then
#  $player ${OPT} -g &
#  $sleepprog $goaliesleep
#fi

#for (( i=2; i<=${number}; i=$i+1 )) ; do
  $player ${OPT} -n 11 &
  $sleepprog $sleeptime
#done

#if [ "${usecoach}" = "true" ]; then
#  $coach -h $host -t $teamname &
#fi

$trainer -h $host -t $teamname &
```
Troque as linhas acima por estas:

```bash
opt="--player-config ${config} --config_dir ${config_dir}"
opt="${opt} -h ${host} -p ${port} -t ${teamname}"
opt="${opt} ${fullstateopt}"
opt="${opt} --debug_server_host ${debug_server_host}"
opt="${opt} --debug_server_port ${debug_server_port}"
opt="${opt} ${offline_logging}"
opt="${opt} ${debugopt}"

ping -c 1 $host

# Carrega o goleiro
if [ $number -gt 0 ]; then
  offline_number=""
  if  [ X"${offline_mode}" != X'' ]; then
    offline_number="--offline_client_number 1"
    if [ $unum -eq 0 ]; then
      $player ${opt} -g ${offline_number} &
      $sleepprog $goaliesleep
    elif [ $unum -eq 1 ]; then
      $player ${opt} -g ${offline_number} &
      $sleepprog $goaliesleep
    fi
  else
    $player ${opt} -g &
    $sleepprog $goaliesleep
  fi
fi

# Carrega os outros number - 1 jogadores 
i=2
while [ $i -le ${number} ] ; do
  offline_number=""
  if  [ X"${offline_mode}" != X'' ]; then
    offline_number="--offline_client_number ${i}"
    if [ $unum -eq 0 ]; then
      $player ${opt} ${offline_number} &
      $sleepprog $sleeptime
    elif [ $unum -eq $i ]; then
      $player ${opt} ${offline_number} &
      $sleepprog $sleeptime
    fi
  else
    $player ${opt} &
    $sleepprog $sleeptime
  fi

  i=`expr $i + 1`
done

# Carrega o Coach 
if [ "${usecoach}" = "true" ]; then
  coachopt="--coach-config ${coach_conf}"
  coachopt="${coachopt} -h ${host} -p ${coach_port} -t ${teamname}"
  coachopt="${coachopt} ${team_graphic}"
  coachopt="${coachopt} --debug_server_host ${debug_server_host}"
  coachopt="${coachopt} --debug_server_port ${debug_server_port}"
  coachopt="${coachopt} ${offline_logging}"
  coachopt="${coachopt} ${debugopt}"


  if  [ X"${offline_mode}" != X'' ]; then
    offline_mode="--offline_client_mode"
    if [ $unum -eq 0 ]; then
      $coach ${coachopt} ${offline_mode} &
    elif [ $unum -eq 12 ]; then
      $coach ${coachopt} ${offline_mode} &
    fi
  else
    $coach ${coachopt} &
  fi
fi

$trainer -h $host -t $teamname &
```
Se não quiser carregar o goleiro, apague a parte correspondente a ele e altere a variável i antes do carregamento dos jogadores para i=1.
Obviamente, você pode carregar quantos jogadores quiser, basta alterar a variável number para o número que desejar.

### Executando o trainer

Antes de executar o trainer, você deve rodar o servidor em modo coach e também você pode optar por desativar o impedimento. Execute:
```bash
$ rcssserver server::coach_w_referee=on server::use_offside=false
```
Assim, seus jogadores não ficarão impedidos mesmo que só haja sua equipe em campo. 

Para saber mais opções do servidor, execute:
```bash
$ rcssserver server::help
```

Execute o monitor:
```bash
$ rcssmonitor &
```
ou
```bash
$ soccerwindow2 & 
```
Agora, basta executar o arquivo train.sh que você acabou de modificar.
```bash
$ ./train.sh
```
**Você não precisa executar o sample_trainer, pois no script train.sh isso já é feito.**

Você pode especificar alguns paramêtros também:
```bash
$ ./train.sh --help
Usage: ./train.sh [options]
  -h, --host HOST           specifies server host
  -t, --teamname TEAMNAME   specifies team name
```
Para o host o padrão é localhost e, para o teamname, o padrão é HELIOS_base. Você pode mudar o nome do time assim:
```bash
$ ./train.sh -t Barcelona
```
Se quiser adicionar outra equipe para jogar contra a sua, basta entrar no diretório dela e executar o script start.sh.
```bash
$ ./start.sh -t NomeDaEquipeAdversaria
```

Agora você já pode treinar sua equipe sem ter que rodar uma "partida normal". Até a próxima :D