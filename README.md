# Mooby Finance

Sistema web de finanças pessoais para registrar receitas e despesas, acompanhar o resumo do mês e visualizar relatórios com gráficos, como despesas por categoria.

## Funcionalidades
- Cadastro de receitas e despesas
- Listagem e exclusão de lançamentos
- Resumo financeiro com saldo, receitas e despesas
- Relatórios com gráficos, incluindo despesas por categoria
- API documentada automaticamente (Swagger)

## Tecnologias
- Back-end: Python, FastAPI, Uvicorn, Pydantic
- Banco de dados: PostgreSQL
- Front-end: HTML, CSS e JavaScript

## Estrutura
- `Backend/` — API FastAPI (controllers, models, database, utils e testes)
- `Front-end/view/` — páginas e scripts da interface (index, dashboards, inputs)

## Como rodar
1. Instale as dependências: `pip install -r requirements.txt`
2. Configure a variável de ambiente `DATABASE_URL` com a conexão do PostgreSQL, conforme o código em `Backend/database/`
3. Suba a API a partir da pasta `Backend/`: `uvicorn main:app --reload`
4. Acesse a documentação da API em http://127.0.0.1:8000/docs
5. Abra `Front-end/view/index.html` no navegador

## Prints
<img width="1829" height="876" alt="image" src="https://github.com/user-attachments/assets/6314dbf0-b6c3-468a-b3b9-f9c05c6b055b" />
<img width="1840" height="702" alt="image" src="https://github.com/user-attachments/assets/4f398d10-3537-491d-9a75-dcd8161a8bda" />
<img width="1668" height="692" alt="image" src="https://github.com/user-attachments/assets/e5eea7e5-75e5-4f5a-b778-9bc5ae3f3d10" />

## Autor
Vinícius Pereira Santana — github.com/Vinisantas
