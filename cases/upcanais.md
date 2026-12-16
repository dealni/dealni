# UpCanaisBot

Diretório de canais e grupos do Telegram com divulgação cruzada gratuita.

[Apresentação no portfólio](https://diogovieira.com.br/upcanais) · [Telegram](https://t.me/UpCanaisBot)

## A experiência

Quem procura uma comunidade pode explorar o diretório por categoria.
O dono de um canal ou grupo pode cadastrá-lo para a divulgação diária.
Nos grupos com fórum, ele escolhe o tópico que recebe a lista.

A divulgação exige pelo menos 1.000 inscritos ou membros. Os canais recebem
indicações da mesma faixa de inscritos. Os grupos entram numa lista única
por rodada. Cada lista precisa de pelo menos duas comunidades elegíveis.

## Decisões técnicas

| Necessidade | Abordagem |
| --- | --- |
| Verificar a participação | O bot confere a titularidade, as permissões e o número de inscritos. |
| Classificar novos cadastros | O classificador Jev usa o OpenRouter e pode aprovar a comunidade ou encaminhá-la para revisão. |
| Organizar as rodadas | As categorias temáticas participam juntas. Adultos, apostas e vendas têm rodadas próprias. |
| Retomar o processamento após falhas | O bot grava cada atualização no PostgreSQL antes de confirmar o recebimento ao Telegram. Uma rotina agendada retoma as pendências. |

**Stack:** PHP, PostgreSQL, Redis, Monolog, Nginx e PHP-FPM.

O registro no banco permite retomar uma tarefa. Para evitar envios repetidos,
cada operação precisa tratar as próprias falhas.

Uso testes automatizados e análise estática com PHPStan.

[Voltar ao perfil](../README.md)
