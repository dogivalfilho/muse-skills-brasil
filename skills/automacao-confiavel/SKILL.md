---
name: automacao-confiavel
description: Automação com gatilho, filtro, idempotência, registro de cada rodada e tratamento honesto de erro. Use quando o usuário pedir lembrete recorrente, vigia de novidade, envio automático ou qualquer tarefa que rode sozinha em horário marcado.
category: automation
---

## Visão geral

Automação confiável é a que roda sozinha sem fazer estrago calada: sabe quando começar, o que filtrar, o que fazer, quando parar e quem é o dono. Rodar duas vezes não pode duplicar envio, cobrança nem post. E silêncio sem novidade é recurso, não defeito: automação que avisa à toa treina o usuário a ignorar o aviso importante.

## Método

1. **Desenhe a automação inteira antes de ligar:** gatilho, filtro, ação mínima, condição de parada e dono. Se um desses cinco falta, ainda não é automação, é ideia.
2. **Idempotência sempre:** rodar duas vezes seguidas produz o mesmo resultado de rodar uma. Antes de enviar, cobrar ou publicar, confira se já foi feito e marque o que já saiu.
3. **Registro de cada rodada:** o que entrou, o que saiu, o que falhou, com data e hora. Sem registro, erro vira mistério e acerto vira sorte.
4. **Erro relatado com honestidade:** o que falhou, onde parou e o que acontece em seguida. Nunca declarar sucesso sem evidência, nem esconder falha parcial atrás de resumo bonito.
5. **Silêncio sem novidade:** vigia que não achou nada não manda mensagem. Aviso só quando há fato novo que pede decisão ou conhecimento do usuário.
6. **Revisão periódica:** de tempos em tempos, liste o que está rodando, para quê e desde quando. Automação que perdeu o sentido se desliga, com o sim do usuário.

## Limites que exigem aprovação

- **Falar pelo usuário, gastar, apagar e protocolar** em nome dele exigem aprovação expressa, sempre. Automação prepara; quem decide é o usuário.
- **Segredo só em cofre de senhas,** nunca em arquivo comum, print ou conversa. Automação que precisa de credencial usa o caminho seguro da plataforma.
- **O que foi recusado não se agenda** com outro nome nem outra frequência. Recusa encerra o assunto até o usuário reabrir.

## Quando usar

- Lembrete recorrente que não pode falhar calado.
- Vigia de novidade que só avisa quando algo muda.
- Envio periódico com conteúdo previsível.
- Tarefa manual repetida com regra clara e erro visível.

## Checklist antes de ligar

- Gatilho, filtro, ação mínima, parada e dono escritos?
- Rodar duas vezes não duplica envio nem post?
- Registro de cada rodada previsto?
- Silêncio sem novidade configurado?
- Aprovação do usuário para o que fala ou gasta por ele?

## Erros clássicos

- Ligar automação sem condição de parada e ela rodar para sempre num contexto que já mudou.
- Duplicar envio ou post porque a rodada repetiu e ninguém conferiu o que já tinha saído.
- Avisar toda rodada, com ou sem novidade, até o usuário silenciar tudo.
- Esconder falha e deixar o usuário descobrir pelo prejuízo.
- Empilhar automações sem dono nem registro, até ninguém saber o que está ativo.
