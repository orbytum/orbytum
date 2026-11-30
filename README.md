# Orbytum

Plataforma web para gestão de grupos de pesquisa: projetos, atividades, solicitações de recursos, notícias, publicações, editais e agenda.

Este repositório reúne o necessário para subir o sistema completo. O código fica em dois submódulos:

| Pasta | Repositório | Conteúdo |
|---|---|---|
| `api/` | [orbytum/api](https://github.com/orbytum/api) | API REST em Java 25 com Spring Boot |
| `front-end/` | [orbytum/front-end](https://github.com/orbytum/front-end) | Front-end em React, TypeScript e Vite |

Arquivos deste repositório:

| Arquivo | Para que serve |
|---|---|
| `compose.yaml` | Sobe o banco, a API e gera o build do front-end |
| `.env.example` | Modelo das configurações e segredos (copie para `.env`) |
| `nginx-orbytum.conf` | Site do NGINX do servidor: serve o front-end e encaminha `/api` para a API |

## Arquitetura

```
Navegador ──HTTPS──► NGINX do servidor
                       ├── /        → front-end/dist (arquivos estáticos)
                       └── /api/    → API em 127.0.0.1:8080 (container)
                                         └── PostgreSQL (container, porta 5439)
```

| Serviço do compose | O que faz | Porta no host |
|---|---|---|
| `db` | PostgreSQL 18, dados em volume Docker | `5439` (pública) |
| `api` | API Spring Boot | `127.0.0.1:8080` (só local) |
| `front-build` | Roda `npm run build` e grava em `front-end/dist`, depois termina | nenhuma |

## Pré-requisitos

- Docker com Docker Compose v2
- NGINX instalado no servidor
- Um domínio apontando para o IP do servidor (registro `A`)
- Portas 80 e 443 liberadas no firewall (e 5439, se o banco precisar de acesso externo)

## Como subir

### 1. Clonar com os submódulos

```bash
git clone --recurse-submodules git@github.com:orbytum/orbytum.git
cd orbytum
```

Se já tiver clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

### 2. Configurar o `.env`

```bash
cp .env.example .env
```

Edite o `.env` e preencha, no mínimo:

| Variável | O que colocar |
|---|---|
| `FRONT_END_URL` | Endereço do site, ex.: `https://orbytum.betoni.dev` |
| `API_PUBLIC_URL` | O mesmo endereço + `/api` |
| `DB_PASSWORD` | Senha forte do banco |
| `JWT_SECRET` | Segredo aleatório: `openssl rand -hex 64` |
| `INITIAL_ADMIN_PASSWORD` | Senha forte do administrador inicial |

Opcionais:

- `SPRING_MAIL_*`: SMTP para enviar os convites por e-mail.
- `AWS_*`: bucket S3 para os arquivos. Sem eles, os arquivos ficam no PostgreSQL.

O `.env` não deve ser versionado (já está no `.gitignore`).

### 3. Subir a aplicação

```bash
docker compose up -d --build
```

O primeiro build demora alguns minutos. Acompanhe com:

```bash
docker compose ps
docker compose logs -f api
```

O serviço `front-build` aparece como `Exited (0)` quando termina: é o esperado, ele só gera a pasta `front-end/dist`.

### 4. Configurar o NGINX

Ajuste `server_name` e `root` em `nginx-orbytum.conf` se o domínio ou a pasta forem outros, e ative o site:

```bash
cp nginx-orbytum.conf /etc/nginx/sites-available/orbytum
ln -s /etc/nginx/sites-available/orbytum /etc/nginx/sites-enabled/orbytum
nginx -t && systemctl reload nginx
```

### 5. Gerar o certificado HTTPS

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d orbytum.betoni.dev
certbot renew --dry-run
```

Domínios `.dev` só abrem por HTTPS, então este passo é obrigatório.

### 6. Primeiro acesso

Entre com `INITIAL_ADMIN_EMAIL` e `INITIAL_ADMIN_PASSWORD` do `.env` e cadastre o primeiro administrador. O administrador inicial é removido automaticamente depois disso.

## Atualizar para uma nova versão

```bash
git pull
git submodule update --remote          # traz o último commit da branch dev de api/ e front-end/
docker compose up -d --build api       # recompila e reinicia a API
docker compose up front-build          # gera o front-end de novo
```

As alterações no NGINX não são necessárias: ele já serve a pasta `front-end/dist` atualizada.

Para fixar no repositório as versões que estão em produção:

```bash
git add api front-end
git commit -m "Atualiza submódulos"
git push
```

## Comandos úteis

| Ação | Comando |
|---|---|
| Ver os serviços | `docker compose ps -a` |
| Logs da API | `docker compose logs -f api` |
| Parar tudo | `docker compose down` |
| Backup do banco | `docker compose exec db pg_dump -U orbytum orbytum > backup.sql` |
| Restaurar um backup | `docker compose exec -T db psql -U orbytum -d orbytum < backup.sql` |

`docker compose down` mantém os dados do banco. Só `docker compose down -v` apaga o volume, e com ele todos os dados.
