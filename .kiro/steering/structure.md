Como organizar pastas e padrões de código?
- Organizar utilizando princípios de DDD (conter entidades de Ticket, FAQ (prazo, troca, pagamento, produto, nota fiscal), Cliente, Compra), na linguagem de Python 3.14, utilizando arquitetura MVC;
- snake_case para os arquivos e funções, PascalCase para classes;
- Nome dos módulos, arquivos e funções em inglês;
- Testes: deverá espelhar as pastas conforme padrão utilizado na construção do sistema;

- A arquitetura do repositório deverá seguir esse padrão:
- uma pasta src e dentro seguindo a lógica do MVC com domain, application, infrastructure, interfaces.
- tests/ unit > domain, application; integration > infrastructure;
- data/ faqs.json
- na raiz arquivos de lint e formatadores, .env, README.md, pyproject.toml