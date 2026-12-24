# DealniBot

**Estudo de caso histórico.** O DealniBot foi desativado.

O assistente de IA respondia a perguntas, transcrevia áudios e descrevia
imagens em grupos do Telegram.

## A experiência

Para chamar o bot, bastava mencioná-lo ou responder a uma de suas mensagens.
Ele também respondia a algumas mensagens do grupo escolhidas por sorteio.
Para acompanhar a conversa, usava a troca recente com cada participante no
mesmo grupo e tópico. Os participantes dividiam uma cota diária de uso.

<img src="../assets/dealnibot.webp" width="320" alt="DealniBot respondendo a uma pergunta sobre PHP em um grupo no Telegram">

*Conversa com o DealniBot antes da desativação.*

## Decisões técnicas

| Necessidade | Abordagem |
| --- | --- |
| Manter contexto entre mensagens | Memória curta por grupo, tópico e participante no Redis, com expiração. |
| Controlar o consumo de IA | O bot verificava a cota do grupo antes de baixar a mídia. Se o contador falhasse, bloqueava as chamadas pagas. |
| Atender diferentes mídias | OpenRouter para texto e imagem, com transcrição de áudio por Whisper. |
| Confirmar o recebimento sem esperar pela IA | O bot salvava a mensagem no PostgreSQL antes de confirmar o recebimento ao Telegram. Uma rotina agendada retomava o processamento interrompido. |

**Stack:** PHP, PostgreSQL, Redis, Monolog, OpenRouter, Nginx e PHP-FPM.

Análise estática e testes automatizados apoiavam a manutenção.
Em caso de falha, a retomada podia repetir uma chamada a um serviço externo.

[Voltar ao perfil](../README.md)
