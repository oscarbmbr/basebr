# Email Breach Checker - Guia Completo de Instalação

Este projeto é um sistema seguro para verificar se e-mails foram expostos em vazamentos públicos, usando:

- **Flask** (Python web framework)
- **Postgres** (banco relacional)
- **Redis** (cache HIBP)
- **Have I Been Pwned API** (opcional, via chave HIBP_API_KEY)
- Docker & Docker Compose para deploy rápido

---

## 1. Pré-requisitos

- [Docker](https://www.docker.com/get-started) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado
- Acesso à Internet (para baixar imagens e consultar HIBP, se tiver API Key)

---

## 2. Preparar variáveis de ambiente

Copie o arquivo de exemplo `.env.example`:

```bash
cp .env.example .env
```

Edite `.env` e configure:

```env
FLASK_SECRET_KEY=sua_chave_secreta_segura
HIBP_API_KEY=sua_chave_api_do_hibp   # opcional, mas recomendado
DATABASE_URL=postgresql://postgres:postgres@db:5432/breachdb
REDIS_URL=redis://redis:6379/0
RATE_LIMIT=10/minute
```

> 🔐 **Dica:** use uma chave secreta longa e aleatória para `FLASK_SECRET_KEY`.

---

## 3. Inicializar e rodar o projeto

No terminal, dentro do diretório do projeto:

```bash
docker compose up --build
```

Acesse a aplicação em:

```
http://localhost:5000
```

---

## 4. Inicializar banco de dados

Para adicionar um registro de teste:

```bash
docker compose exec app python manage.py
```

---

## 5. Acessando o banco Postgres

```bash
docker compose exec db psql -U postgres -d breachdb
```

---

## 6. Cache Redis

```bash
docker compose exec redis redis-cli
> KEYS *
```

---

## 7. Registro e login

1. Acesse `/register` para criar usuário
2. Faça login em `/login`
3. Digite um e-mail no dashboard para checar se ele está em vazamentos públicos.

---

## 8. Consultas Have I Been Pwned (opcional)

Se `HIBP_API_KEY` estiver configurada, o app consultará HIBP.
Se não estiver, o app usa a base local (`manage.py`).

---

## 9. Logs e debug

```bash
docker compose logs -f app
docker compose restart app
```

---

## 10. Segurança e boas práticas

- Use HTTPS em produção
- Proteja `.env` e a chave HIBP
- Configure backups do Postgres e Redis

---

## 11. Encerramento

```bash
docker compose down
docker compose up --build
```
