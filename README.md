# App de Produtos — Catálogo com Navegação em Flutter

Aplicativo Flutter para gerenciar o catálogo de produtos de um e-commerce: cadastrar, listar, ver detalhes, editar e excluir. O visual usa as cores inspiradas no Mercado Livre (amarelo e azul).

Projeto acadêmico do 5º semestre de Análise e Desenvolvimento de Sistemas, com foco em **navegação entre telas e passagem de dados**.

## Screenshots

| Lista de Produtos | Cadastro de Produto | Detalhes do Produto |
|:---:|:---:|:---:|
| ![Lista](https://github.com/user-attachments/assets/e2a72ba2-8d03-4df9-8c4d-933ccd1b447f) | ![Cadastro](https://github.com/user-attachments/assets/9c50309e-589e-4ad6-b606-be2939ca5f90) | ![Detalhes](https://github.com/user-attachments/assets/91525adf-7779-46e7-80fc-638ba9e92067) |

## Funcionalidades

- Lista de produtos com imagem, nome e preço formatado em reais (`R$`).
- Cadastro com nome, preço, descrição (opcional) e URL da imagem (opcional).
- Validação: nome obrigatório e preço obrigatório e numérico (aceita vírgula ou ponto).
- Tela de detalhes com imagem grande (ou ícone substituto se a URL estiver vazia ou falhar), nome, preço e descrição.
- Edição a partir dos detalhes, reaproveitando a tela de cadastro.
- Exclusão com diálogo de confirmação.
- Avisos em `SnackBar` ao adicionar, atualizar e remover.

Os produtos ficam em memória: a lista começa vazia e não é salva ao fechar o app.

## Fluxo de navegação

A navegação usa a pilha do `Navigator` com **rotas nomeadas**, e os dados passam nos dois sentidos.

| Rota | Tela | Como os dados circulam |
| --- | --- | --- |
| `/` | Lista de produtos | O botão **+** chama `Navigator.pushNamed('/cadastro')` e aguarda (`await`) o retorno. Se vier um `Produto`, ele é adicionado com `setState`. Ao tocar num item, abre `/detalhes` passando o produto como argumento |
| `/cadastro` | Cadastro e edição | Lê o argumento com `ModalRoute.of(context)`; se receber um produto, entra em modo de edição. Ao salvar, devolve o produto com `Navigator.pop(context, produto)` |
| `/detalhes` | Detalhes do produto | Recebe o produto por argumento. **Editar** abre `/cadastro` com o produto e devolve `{'action': 'edit', 'produto': ...}`. **Excluir** confirma num `AlertDialog` e devolve `{'action': 'delete'}`. A lista aplica a ação recebida |

## Conceitos de Flutter praticados

- **Rotas nomeadas** (`routes` e `initialRoute` no `MaterialApp`).
- **Passagem de argumentos** com `arguments` e `ModalRoute.of(context)!.settings.arguments`.
- **Retorno de dados** com `await Navigator.pushNamed` e `Navigator.pop(context, resultado)`.
- **Estado** com `StatefulWidget` e `setState`.
- **Formulários** com `Form`, `GlobalKey<FormState>`, `TextFormField` e validação.
- **Reuso de tela** para criar e editar (`didChangeDependencies` para ler o argumento uma única vez).
- **Identificador único** com o pacote `uuid` e **formatação de moeda** com `intl` (`NumberFormat.currency`).
- **Tema Material 3** personalizado (AppBar, botões e FAB).

## Estrutura do projeto

```
lib/
├── main.dart                  # Tema e rotas nomeadas do app
├── models/
│   └── produto.dart           # Modelo Produto (id gerado com uuid)
└── screens/
    ├── lista_produtos.dart    # Rota "/"
    ├── cadastro_produto.dart  # Rota "/cadastro"
    └── detalhe_produto.dart   # Rota "/detalhes"
```

A pasta `lib/` também tem `routes/app_routes.dart`, `models/viagem.dart` e as telas em `screens/home`, `screens/detalhes`, `screens/favoritos`, `screens/perfil` e `screens/roteiro`, de um exercício de rotas ("Minhas Viagens") que não está ligado ao `main.dart` e não aparece no app.

## Como rodar

1. Instale o [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone o repositório e entre na pasta:
   ```bash
   git clone https://github.com/JhonathannHenrique/app-produtos-flutter-jhonathan.git
   cd app-produtos-flutter-jhonathan
   ```
3. Instale as dependências:
   ```bash
   flutter pub get
   ```
4. Conecte um aparelho ou inicie um emulador e execute:
   ```bash
   flutter run
   ```

## Dependências

- [intl](https://pub.dev/packages/intl): formatação de preço em reais
- [uuid](https://pub.dev/packages/uuid): id único de cada produto

---

**Autor:** Jhonathan Henrique · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
