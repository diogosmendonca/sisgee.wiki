Aqui segue um passo a passo para configurar um banco de dados postgres no linux sem senha de root. Situação típica dos labs no CEFET/RJ. 

***


1. Criar as pastas para o database

```
cd /home/aluno
mkdir database
mkdir database/data
```

2. inicializa o database

```
/usr/lib/postgresql/10/bin/initdb -D /home/aluno/database/data
```
3. mudar os parâmetros port e socket directory para valores que não precisem de permissão de root. Geralmente portas acima 8000 não precisam de permissão de root e o diretório /tmp todos os usuários tem acesso eu escolhi as portas 9123 e diretório /tmp. Lembre-se de descomentar os parâmetros, pois eles ficam comentados como padrão.
```
gedit database/data/postgresql.conf
```
4. adicionar uma forma de autenticação md5 para conseguir logar com senha. Editar o arquivo e adicionar a seguinte linha no final dele.
```
gedit database/data/pg_hba.conf
host    all             all             0.0.0.0/0               md5 
```
5. inicializar o banco de dados
```
/usr/lib/postgresql/10/bin/pg_ctl -D /home/aluno/database/data -l logfile start
```

6. logar com o psql utilizando a porta e diretório do socket selecionados anteriormente
```
psql -p 9123 -h "/tmp" -d "postgres"
```

7. criar o usuário postgres
```
CREATE USER postgres WITH PASSWORD 'postgres' CREATEDB;
```
8. sair do psql
```
\q
```
9. entrar no psql com o usuário postgres
```
psql -p 9123 -h "/tmp" -U postgres
```

10. criar o database do sisgee
```
CREATE DATABASE sisgeeDB;
```

