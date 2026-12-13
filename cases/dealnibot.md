# DealniBot

**Estudo de caso histórico.** O DealniBot foi desativado.

O assistente de IA respondia a perguntas, transcrevia áudios e descrevia
imagens em grupos do Telegram.

## A experiência

A conversa acontecia no próprio grupo. O bot reconhecia menções e respostas
às suas mensagens, mantinha contexto curto e aplicava uma cota diária compartilhada.
O servidor processava texto, imagem e áudio com serviços de IA.

<img src="../assets/dealnibot.webp" width="320" alt="DealniBot respondendo a uma pergunta sobre PHP em um grupo no Telegram">

*Captura da interface utilizada no portfólio. Representa a conversa no momento do registro.*

## Decisões técnicas

| Necessidade | Abordagem |
| --- | --- |
| Manter contexto entre mensagens | Memória curta por grupo e tópico no Redis, com expiração. |
| Controlar consumo de IA | Cota do grupo e admissão de mídia antes do download; indisponibilidade do contador impede chamadas pagas. |
| Atender diferentes mídias | OpenRouter para texto e imagem, com transcrição de áudio por Whisper. |
| Responder ao webhook sem esperar pela IA | Registro do update em PostgreSQL, confirmação de recebimento e processamento com retomada por rotina agendada. |

**Stack:** PHP, PostgreSQL, Redis, Monolog, OpenRouter, Nginx e PHP-FPM.

Análise estática, testes automatizados e testes de mutação apoiavam a manutenção.
O processamento com retomada não implica garantia de execução única dos efeitos externos.

[Voltar ao perfil](../README.md)
