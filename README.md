# PetShop Online

Site de petshop em HTML, CSS e JavaScript puro, com catálogo de produtos, carrinho e agendamento de serviços. Projeto de estudo de front-end.

## ✨ Funcionalidades Principais
- Cadastro de pets e tutores
- Agendamento de serviços/veterinários
- E-commerce de produtos para pets
- Carrinho de compras (persistente via localStorage)

## 🌐 Acesso Online
**Acesse a aplicação:**  
[https://petcare-project-nu.vercel.app/](https://petcare-project-nu.vercel.app/)

## ⚙️ Módulos Principais
| Módulo          | Função                                 |
|-----------------|----------------------------------------|
| `entrar.js`     | Autenticação de usuários               |
| `cadastro.js`   | Cadastro de clientes e pets            |
| `produtos.js`   | Catálogo e carrinho de produtos        |
| `carrinho.js`   | Gerenciamento de compras               |
| `agendamento.js`| Agendamento de serviços                |

## 🔄 Fluxo Principal
```mermaid
graph LR
    A[Login] --> B[Produtos]
    B --> C[Carrinho]
    C --> D[Checkout]
    B --> E[Agendamento]
```

## Responsividade
Interface adaptável para dispositivos móveis e desktop.
