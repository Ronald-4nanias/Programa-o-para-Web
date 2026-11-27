# Minha Todo

Lista de tarefas feita com React e Vite. Os dados são persistidos na classe `Tarefa` do Back4App por meio da API REST: a página carrega as tarefas existentes, adiciona novas tarefas e exclui tarefas remotamente.

## Como rodar localmente

1. Instale o Node.js.
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Copie `.env.example` para `.env` e preencha as credenciais do aplicativo criado no Back4App:

   ```env
   VITE_APP_ID=sua_application_id
   VITE_REST_KEY=sua_rest_api_key
   ```

4. Confirme que a classe `Tarefa` existe no Back4App e possui o campo `titulo` do tipo String.
5. Inicie o projeto:

   ```bash
   npm run dev
   ```

Depois de alterar o `.env`, reinicie o servidor do Vite.

## Build de produção

```bash
npm run build
```

## Publicação na Vercel

Na importação do repositório, use o preset **Vite**, o comando `npm run build` e o diretório de saída `dist`. Em **Environment Variables**, cadastre `VITE_APP_ID` e `VITE_REST_KEY` com os valores do Back4App. Não envie o arquivo `.env` para o GitHub.

Site publicado: **adicione aqui o link da Vercel**

## Tecnologias

- React
- Vite
- JavaScript
- API REST do Back4App
- CSS responsivo
