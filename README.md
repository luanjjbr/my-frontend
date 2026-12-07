# my-frontend

App React 19 com [Vite](https://vite.dev) (migrado do Create React App, que foi descontinuado).

## Scripts

- `npm start` — servidor de desenvolvimento em http://localhost:3000
- `npm run build` — build de produção na pasta `build/`
- `npm run preview` — serve o build localmente
- `npm test` — testes com Vitest + Testing Library

## Docker

```
docker build -t my-frontend .
docker run -p 3000:3000 my-frontend
```
