# upload-api

API REST em Java e Spring Boot para cadastro e login de usuários (JWT), upload de imagens para o Amazon S3 e gerenciamento de prints de jogos no MySQL. O frontend que a consome é o [Site-Prints-Jogos](https://github.com/Daniel-Macedo-dev/Site-Prints-Jogos).

## Stack

- Java 21 e Spring Boot 3.5.6 (Web, Data JPA, Security, Validation)
- MySQL (H2 só nos testes)
- AWS SDK v2 para S3
- JWT com jjwt 0.11.5, senhas com BCrypt
- Maven (wrapper incluído) e Lombok

## Estrutura

O projeto Maven fica na pasta `upload-api/`. Pacote base: `com.daniel.s3api.upload_api`.

- `controller`: `AuthController`, `UserController`, `UploadController`, `PrintController`
- `service`: `UserService`, `PrintService`, `S3Service`, `JwtService`
- `security`: `SecurityConfig` (sessão stateless, CORS) e `JwtFilter`
- `infrastructure`: entidades `User` e `Print` e repositórios JPA
- `dto`, `exception` (`GlobalExceptionHandler`) e `s3` (`S3Config`)
- `src/test`: testes de `UserService`, `PrintService`, `S3Service` e `AuthController`, com H2

## Como rodar

Requisitos: JDK 21, um MySQL acessível e credenciais AWS válidas para o bucket (o SDK usa a cadeia padrão, por exemplo `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY`).

```bash
cd upload-api
export DB_PASSWORD=...        # obrigatório
export JWT_SECRET=...         # obrigatório (use uma string aleatória longa, com 32+ caracteres)
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. Testes: `./mvnw test`.

Variáveis lidas por `application.properties`:

| Variável | Padrão | Uso |
| --- | --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/upload_db?...` | URL do banco |
| `DB_USERNAME` | `upload_user` | usuário do banco |
| `DB_PASSWORD` | sem padrão | senha do banco |
| `JWT_SECRET` | sem padrão | chave de assinatura do JWT (32+ caracteres) |
| `JWT_EXPIRATION_MS` | `86400000` (24 h) | validade do token |
| `S3_BUCKET_NAME` | `prints-jogos` | bucket de destino |
| `S3_REGION` | `sa-east-1` | região do S3 |

O schema é criado e atualizado pelo Hibernate (`ddl-auto=update`). O limite de upload é 10 MB por arquivo e por requisição.

## Endpoints

Rotas públicas: `/auth/**` e `GET /prints/**`. Todas as outras exigem `Authorization: Bearer <token>`.

| Grupo | Rotas |
| --- | --- |
| Auth | `POST /auth/signup`, `POST /auth/login` (devolve o JWT), `GET /auth/teste-token` |
| Upload | `POST /api/upload` (`file`, `userId`): envia um arquivo ao S3 e devolve a URL |
| Prints | `POST /prints/upload` (`file`, `userId`, `game`, `description`), `GET /prints`, `GET /prints/{id}`, `GET /prints/user/{userId}`, `PUT /prints/{id}`, `PATCH /prints/{id}/description`, `DELETE /prints/{id}`, `DELETE /prints/all` |
| Usuários | `POST /user`, `GET /user`, `GET /user/{id}`, `PATCH /user/{id}`, `DELETE /user/{id}` |

CORS libera apenas `http://localhost:5173` e `http://127.0.0.1:5173`. Para outro frontend, ajuste `SecurityConfig`.

## Observações

- O repositório não tem Dockerfile.
- O acesso à URL de um arquivo no S3 depende da política do bucket.

## Licença

MIT. Veja [LICENSE](LICENSE).
