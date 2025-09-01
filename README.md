# Mestres das Kartas — Backend

API simples com **Node.js + Express + SQLite** para login e cadastro.

## Como rodar
1) Instale Node 18+.
2) No terminal:
```bash
npm install
npm run dev
```
A API sobe em `http://localhost:3000`.

> Opcional: gere um novo banco limpo
```bash
npm run reset-db
```

## Variáveis (.env)
Crie um arquivo `.env` na raiz, seguindo `.env.example`.

## Endpoints
- `POST /api/auth/register` `{ email, password }`
- `POST /api/auth/login` `{ email, password }` → `{ token }`
- `GET /api/me` Header: `Authorization: Bearer <token>`

## Teste rápido (PowerShell / Bash)
```bash
curl -X POST http://localhost:3000/api/auth/register -H "Content-Type: application/json" -d "{\"email\":\"teste@ex.com\",\"password\":\"123456\"}"
curl -X POST http://localhost:3000/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"teste@ex.com\",\"password\":\"123456\"}"
```

## Integração com a tela de Login
No seu HTML de **login**, capture o submit e envie `fetch` para `/api/auth/login`.
Exemplo:
```html
<script>
  const form = document.querySelector('.formulario');
  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const [email, senha] = [...form.querySelectorAll('input')].map(i => i.value);
    const res = await fetch('http://localhost:3000/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password: senha })
    });
    const data = await res.json();
    if (res.ok) {
      localStorage.setItem('token', data.token);
      alert('Login OK!');
      // redirecione para a próxima tela do jogo
      // location.href = 'tela3.html';
    } else {
      alert(data.error || 'Erro no login');
    }
  });
</script>
```
