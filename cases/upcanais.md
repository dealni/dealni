# UpCanaisBot

Diretório de canais e grupos do Telegram com divulgação cruzada gratuita.

[Apresentação no portfólio](https://diogovieira.com.br/upcanais) · [Telegram](https://t.me/UpCanaisBot)

## A experiência

O bot permite descobrir comunidades por categoria e cadastrar canais e grupos.
Na divulgação diária, os canais recebem indicações de outros canais da mesma
faixa de inscritos. Os grupos participam sem divisão por tamanho.

## Decisões técnicas

| Necessidade | Abordagem |
| --- | --- |
| Aplicar regras de participação | Verificação de posse e permissões, critérios de inscritos e fluxo de aprovação. |
| Organizar a divulgação | Faixas de inscritos e tratamento próprio para categorias com regras específicas. |
| Recuperar processamento interrompido | Registro do update em PostgreSQL antes da confirmação do webhook, com retomada por rotina agendada. |
| Classificar novos cadastros | O Jev usa a API do OpenRouter para classificar canais e grupos pendentes. |

**Stack:** PHP, PostgreSQL, Redis, Monolog, Nginx e PHP-FPM.

O código usa análise estática, testes automatizados e testes de mutação.
O registro de updates permite retomar o processamento; efeitos externos
dependem do tratamento de cada operação.

[Voltar ao perfil](../README.md)
