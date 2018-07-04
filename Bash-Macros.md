
***
> Kill any process
```
killGrep() {
if [ "$#" -ne 1 ]; then
  echo "Usage: killGrep <keyword to grep>";
  return;
fi
ps -aux | grep  | awk '{print }' | xargs kill -9  
}
```

***

> Aliases for quick start kafka, hadoop and spark
```
alias sstart='$SPARK_HOME/sbin/start-all.sh'
alias sstop='$SPARK_HOME/sbin/stop-all.sh'

alias kstart='zookeeper-server-start.sh -daemon $KAFKA_HOME/config/zookeeper.properties; sleep 5; kafka-server-start.sh -daemon $KAFKA_HOME/config/server.properties'
alias kstop='kafka-server-stop.sh; sleep 5; zookeeper-server-stop.sh;'
alias kproduce='kafka-console-producer.sh --broker-list localhost:9092 --topic ' 
alias kconsume='kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic '  
alias kcreatetopic='kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic ' 
alias kdeletetopic='kafka-topics.sh --delete --zookeeper localhost:2181 --topic ' 
alias ktopics='kafka-topics.sh --list --zookeeper localhost:2181'

alias hstart='start-dfs.sh; start-yarn.sh'
alias hstop='stop-yarn.sh; stop-dfs.sh'
```

***

> Git bash prompt enhancement
```
function parse_git_dirty {
  [[ $(git status 2> /dev/null | tail -n1) != "nothing to commit, working tree clean" ]] && echo "*"
}

function parse_git_branch () {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e "s/* \(.*\)/ [\1$(parse_git_dirty)]/"
}

RED="\[\033[0;31m\]"
YELLOW="\[\033[0;33m\]"
GREEN="\[\033[0;32m\]"
NO_COLOR="\[\033[0m\]"

PS1="$GREEN\u@\h$NO_COLOR: \w$GREEN\$(parse_git_branch)$NO_COLOR\$ "
```
