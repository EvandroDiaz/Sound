# 🎵 Sound

Plataforma de música completa: **API em ASP.NET Core** + **site em React**. Explore artistas, álbuns e playlists, curta músicas, monte sua biblioteca e ouça com player e fila de reprodução.

## ✨ Funcionalidades

- Catálogo de **músicas, álbuns, artistas e gêneros**, com busca
- **Playlists** (públicas ou privadas), **biblioteca**, **curtidas** e **histórico**
- **Player** com fila de reprodução
- Login com **JWT**; o endereço do áudio só é liberado para usuários logados
- **Painel de administrador** para gerenciar músicas, com upload de áudio e capas pelo **Cloudinary**
- Visitante navega livre. Ao tentar tocar ou curtir, o login abre no painel lateral e a ação é concluída depois de entrar

## 🧰 Tecnologias

| Camada | Tecnologias |
|---|---|
| API | C#, ASP.NET Core 10, Entity Framework Core, SQL Server, JWT, BCrypt, Cloudinary, Swagger |
| Front | React 19, TypeScript, Vite, React Router 7, Axios |
| Banco | SQL Server (*database-first*, com scripts SQL) |

## 📸 Telas

<!-- TODO: adicionar prints (Home, Explorar, Player, Biblioteca, Admin) em docs/ -->

---

## 📦 Guia de instalação

```
Sound/
├── api/     → API em ASP.NET Core 10 (banco CatalogoMusica, SQL Server)
└── front/   → Site em React + TypeScript + Vite
```

## 1. Banco de dados

- **Já tem o banco CatalogoMusica?** Rode `api/CatalogoMusica_Atualizacao_Sound.sql`. Ele só adiciona o que falta
  (áudio, playlists públicas, curtidas, biblioteca e histórico) e não apaga nada.
- **Banco novo?** Rode `api/CatalogoMusica.sql`.

## Rodando pelo Visual Studio e pelo VS Code

Antes, feche qualquer API ou front que esteja rodando no PowerShell (Ctrl+C), senão as portas 7091 e 5173 ficam ocupadas.

**API no Visual Studio:** abra `api/CatalogoMusica.WebAPI/CatalogoMusica.WebAPI.slnx`. Confira se o botão verde lá em cima
está em **https** (não em http) e aperte **F5**. A API sobe em `https://localhost:7091`.

**Front no VS Code:** abra a pasta `front` (Arquivo → Abrir Pasta). Na primeira vez, rode `npm install` no terminal
(Ctrl+'). Depois aperte **F5** e escolha **Sound (Edge)**: o VS Code roda o `npm run dev` e abre o site. Ou rode `npm run dev` no terminal.

Este projeto não usa Migrations: o banco é criado pelos scripts SQL (database-first), como no projeto do Plot.

## 2. API

1. Abra `api/CatalogoMusica.WebAPI/CatalogoMusica.WebAPI.slnx` no Visual Studio.
2. No `appsettings.json`, confira a connection string e preencha a seção `Cloudinary` (capas e áudios vão para lá).
3. Rode com o perfil **https** (F5). A API sobe em `https://localhost:7091` e o Swagger abre na raiz.
4. Login do admin: `admin@catalogo.com` / `Admin@123`.

## 3. Front

```bash
cd front
npm install
npm run dev
```

Abra `http://localhost:5173`. Se a API estiver em outro endereço, crie `front/.env` com:

```
VITE_API_URL=https://localhost:7091/api/
```

Na primeira vez, abra `https://localhost:7091/swagger` no navegador e aceite o certificado; senão o navegador bloqueia as chamadas do site para a API.

## 4. Colocando músicas para tocar

As músicas de exemplo do banco **não têm áudio**. Entre como admin → menu do usuário → **Gerenciar músicas** →
edite uma música e envie um arquivo MP3 (até 50 MB) em **Áudio**. A duração é preenchida sozinha.

## Regras de autenticação (seções 5 e 6)

| Ação | Visitante | Logado |
|---|---|---|
| Home, Explorar, buscar, ver artistas, álbuns e playlists públicas | ✅ | ✅ |
| Tocar, pausar, avançar, voltar | 🔒 abre o login | ✅ |
| Curtir / descurtir, salvar na biblioteca, criar playlist | 🔒 abre o login | ✅ |
| Biblioteca, Curtidas, Histórico, Perfil | 🔒 abre o login | ✅ |

Quando o visitante tenta algo restrito, o **painel de login abre na lateral**. Depois que ele entra, o painel fecha e a
ação pedida **é executada sozinha** (a música toca, a curtida é feita, etc.). Se ele fechar o painel sem entrar, nada acontece.

A API também protege isso: o endereço do áudio nunca aparece nas listagens públicas, só em
`POST /api/Musica/{id}/reproduzir`, que exige login.
