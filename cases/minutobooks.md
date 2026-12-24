# Minutobooks

Resenhas de livros de não ficção para ler ou ouvir em cerca de 13 minutos
no iOS, no Android e na web.

[Apresentação no portfólio](https://diogovieira.com.br/minutobooks) · [Site](https://minutobooks.com.br)

## A experiência

Com uma conta ativa, o leitor acessa gratuitamente todo o catálogo publicado.
Cada livro pode ter texto, áudio ou os dois formatos. A página inicial destaca
o Livro do Dia e a estante da semana. Na biblioteca, o leitor encontra os
favoritos e retoma uma narração de onde parou. A interface está em português e
inglês. As resenhas e as narrações são em português.

No painel administrativo, a equipe usa IA para gerar resumos, capas e narrações.

<img src="../assets/minutobooks.webp" width="320" alt="Player de áudio do Minutobooks, com capa, progresso e controles de reprodução">

*O player na versão do app registrada para o portfólio.*

## Decisões técnicas

| Necessidade | Abordagem |
| --- | --- |
| Atender celular e navegador | React Native com Expo e react-native-web, com módulos próprios para diferenças entre plataformas. |
| Conciliar assinaturas anteriores | O app não inicia novas compras. O backend consulta o RevenueCat para validar as que já foram feitas nas lojas. |
| Permitir uma prévia do áudio | Qualquer pessoa pode ouvir até 60 segundos. O app usa uma URL assinada para reproduzir a narração completa. |
| Organizar catálogo e conteúdo | API Express, Prisma e PostgreSQL, com Redis para estado temporário. |

**Stack:** TypeScript, React Native, Expo, Node.js, Express, Prisma,
PostgreSQL e Redis.

Uso o Maestro para testar o primeiro acesso ao app no simulador de iOS.

[Voltar ao perfil](../README.md)
