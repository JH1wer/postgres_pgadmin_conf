# postgres_pgadmin_conf
Uma configuração inicial para o postgres junto com uma interface pgadmin

Preencha os dados necessarios dentro de `.env`:
```conf
# usuario postgres
POSTGRES_USER=

# senha do usuario
POSTGRES_PASSWORD=

# nome do banco de dados postgres
POSTGRES_DB=

# email de accesso para o painel pgadmin
PGADMIN_EMAIL=

# senha do email de acesso ao pgadmin
PGADMIN_PASSWORD=
```

----

Para subir o container e parar o container
```bash
# isso irá subir o container
docker compose up -d

# isso irá "derrubar" o container PARAR
docker compose down
```