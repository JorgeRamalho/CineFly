# Cinefly

Catálogo de filmes, séries e documentários para quem quer explorar o cinema em uma interface de streaming, direto no navegador.

🌐 **Site:** [https://cinefly.vercel.app/](https://cinefly.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/CineFly](https://github.com/JorgeRamalho/CineFly)

## Sobre

O Cinefly é um site de front-end que reúne filmes, séries e documentários em um só catálogo, com a cara de uma sala de cinema: fundo escuro, destaque em âmbar e o lema “Decole no universo do cinema”. Os títulos são de demonstração, com pôster, nota e sinopse, e a conta fica salva apenas no navegador. Não há servidor de aplicação nem instalação de dependências.

## Funcionalidades

- Página inicial com carrossel de destaques, trilho Em alta e seções de filmes, séries e documentários
- Trilho Continuar assistindo, com setas para percorrer os cartazes
- Busca por título, tipo, gênero e sinopse, com a lista de resultados no menu
- Ficha do título com nota, ano, duração, gêneros e sinopse; o botão Assistir exibe um aviso de reprodução
- Filtro do catálogo por tipo e por gênero
- Cadastro por formulário ou por QR Code, com validação de e-mail, telefone e senha
- Entrada com usuário ou e-mail e sessão mantida no navegador
- Perfil com dados pessoais, endereço, troca de senha, foto por URL e exclusão da conta
- Favoritos por conta, em página que exige login

## Tecnologias

- HTML, CSS e JavaScript
- Fontes Syne e Manrope (Google Fonts)
- QRCode.js para o QR Code de cadastro
- Conta e favoritos gravados no `localStorage` do navegador

## Como executar

```bash
git clone https://github.com/JorgeRamalho/CineFly.git
cd CineFly
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`.

Não há `package.json` nem scripts de npm. Também dá para abrir o arquivo `index.html` direto no navegador.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial e catálogo |
| `login.html` | Entrada na conta |
| `cadastro.html` | Cadastro por formulário ou QR Code |
| `perfil.html` | Dados, senha e exclusão da conta |
| `favoritos.html` | Títulos salvos |
| `css/style.css` | Estilos da interface |
| `js/` | Catálogo, autenticação e interações |
| `assets/` | Logo, favicon e imagens da marca |
| `IDENTIDADE.md` | Identidade visual |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
