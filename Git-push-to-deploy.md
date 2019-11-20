# Configurazione repository da folder ubuntu

Creo il repo bare e una cartella parallela dove andrò a fare il deploy. Il repo bare non contiene infatti il codice esplicito.

```
mkdir mio_progetto.git
cd mio_progetto.git
git init --bare
cd ..
mkdir deployed
cd deployed
git clone ubuntu@localhost:/home/ubuntu/mio_progetto.git
```

# Creazione del file di hook

nome file post-receive, salvare sotto directory hooks del repository bare e dare chmod +x

```
chmod +x post-receive
```

File di post-receive

```
#!/bin/sh
cd /home/ubuntu/mio_progetto.git/
now=$(date +"%T")
echo "$now entrato in folder git" >> /home/ubuntu/deployed/githook.log

GIT_WORK_TREE=/home/ubuntu/deployed/mio_progetto git checkout -f
now=$(date +"%T")
echo "$now fatto checkout" >> /home/ubuntu/deployed/githook.log

cd /home/ubuntu/mio_progetto.git/hooks
nohup sh /home/ubuntu/mio_progetto.git/hooks/production-deploy.sh 1>/dev/null 2>/dev/null &
echo "$now avviato production deploy" >> /home/ubuntu/deployed/githook.log

```

# File di build e deploy

Il file production-deploy.sh si occupa poi di fare tutto quello che va fatto per buildare ed avviare