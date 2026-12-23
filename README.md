# RastroFlow

Simulador bancário que segue o dinheiro de um golpe, de conta em conta, e bloqueia o que ainda dá para recuperar.

**Status:** Fase 0. O backend sobe conectado ao Oracle; as contas e transferências vêm nas próximas fases.

## Tecnologias

- Java 21 e Spring Boot 4.2
- Oracle Database Free, em Docker
- JUnit e Testcontainers

## Como rodar

Você precisa do JDK 21 e do Docker em execução. Não precisa instalar o Maven: o `mvnw` baixa a versão certa.

1. Na raiz do repositório, copie `.env.example` para `.env` e troque as senhas. O `.env` não vai para o GitHub.

   ```bash
   cp .env.example .env
   ```

2. Suba o banco. O download da imagem demora na primeira vez.

   ```bash
   docker compose up -d --wait
   ```

3. Suba a aplicação. No PowerShell, use `.\mvnw.cmd` no lugar de `./mvnw`.

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

4. Abra <http://localhost:8080/actuator/health>. O item `db` deve estar `UP`.

Para parar o banco, use `docker compose down` na raiz. Os dados continuam guardados.

### Conectar no banco pela IDE ou pelo SQL Developer

| Campo | Valor |
| --- | --- |
| Host | `localhost` |
| Porta | `1521` |
| Service name | `FREEPDB1` |
| Usuário e senha | `DB_USER` e `DB_PASSWORD` do seu `.env` |

### Mudei a senha no `.env` e a conexão falhou

O usuário e as senhas só são criados na primeira vez que o banco sobe. Para recriar, rode `docker compose down -v` e suba de novo. **O `-v` apaga todos os dados do banco local.**

## Testes

```bash
cd backend
./mvnw test
```

O teste sobe um Oracle temporário só para ele, então o Docker precisa estar em execução, mas o banco do Compose não.

## Aviso

Projeto educacional e independente. Não possui vínculo com o Banco Central nem com instituições financeiras. Todas as contas e transações são fictícias.
