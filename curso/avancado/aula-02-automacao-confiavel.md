# Aula 2, Automação confiável: rotina que avisa quando falha, não cala

**O que você aprende:** a desenhar uma automação que roda sozinha sem fazer estrago calada, com gatilho, filtro, parada segura, registro e aviso honesto de falha.

## Automação boa sabe parar

Automação confiável sabe quando começar, o que filtrar, o que fazer, quando parar e quem é o dono. Rodar duas vezes não pode duplicar envio, cobrança nem post. E silêncio sem novidade é recurso, não defeito: automação que avisa à toa treina você a ignorar o aviso importante.

Exemplo da vida real: uma vigia que confere todo dia se chegou um documento esperado. No dia em que ele chega, ela avisa com o conteúdo. Nos outros dias, silêncio. Se a conferência falhar porque o acesso caiu, ela avisa a falha uma vez, com o motivo, em vez de fingir que conferiu.

## Os cinco desenhos antes de ligar

1. **Gatilho:** o que dispara a rodada, horário, evento ou pedido seu.
2. **Filtro:** o que entra e o que fica de fora, para a automação não tratar propaganda como urgência.
3. **Ação mínima:** o menor passo que resolve, sem efeito colateral escondido.
4. **Condição de parada:** quando ela desliga sozinha ou pede sua decisão, para não rodar para sempre num contexto que já mudou.
5. **Dono:** quem responde por ela, revisa o registro e desliga quando perder o sentido.

Se um dos cinco falta, ainda não é automação, é ideia. E há limites que automação nenhuma cruza sozinha: falar por você, gastar, apagar e protocolar em seu nome exigem seu sim expresso, sempre. Automação prepara; quem decide é você. O que você recusou não se agenda com outro nome nem outra frequência.

## Registro e erro honesto

Cada rodada deixa registro: o que entrou, o que saiu, o que falhou, com data e hora. Sem registro, erro vira mistério e acerto vira sorte. Erro se relata com honestidade: o que falhou, onde parou e o que acontece em seguida. Nunca declarar sucesso sem evidência, nem esconder falha parcial atrás de resumo bonito. De tempos em tempos, liste o que está rodando, para quê e desde quando; automação que perdeu o sentido se desliga, com o seu sim.

## Passo a passo no Muse

1. Descreva a tarefa repetida e peça: "desenhe a automação inteira antes de ligar: gatilho, filtro, ação mínima, parada e dono".
2. Pergunte o teste da duplicação: "se rodar duas vezes seguidas, o que acontece?" A resposta certa é: o mesmo resultado de rodar uma.
3. Combine o silêncio: "sem novidade, nenhuma mensagem; com novidade, mostre o conteúdo e a resposta pronta para eu aprovar".
4. Combine a falha: "se não conseguir conferir, avise uma vez com o motivo mostrado e o próximo passo, sem repetir o mesmo bloqueio todo dia".
5. Ligue, acompanhe as primeiras rodadas pelo registro e ajuste o filtro com o que aparecer.

## Exercício

Escolha uma conferência repetida da sua rotina e desenhe a automação nos cinco itens, com parada e silêncio sem novidade. Mostre no tópico desta aula o desenho e o que ela faria se rodasse duas vezes. Sem dado pessoal, só o desenho.

## Erro comum

Ligar sem condição de parada e sem registro, e descobrir a falha pelo prejuízo. Outro clássico: avisar toda rodada, com ou sem novidade, até você silenciar tudo e perder o aviso que importava.

## Quando não automatizar

Tarefa rara, regra que muda toda semana ou erro caro e invisível não se automatiza: faz-se à mão, com conferência. Automação boa nasce de repetição estável. Se você ainda está aprendendo o passo a passo, automatizar cedo só congela o erro em horário marcado.

## Traga sua dúvida

Sua automação avisou à toa, duplicou ou calou quando devia falar? Traga para a categoria **Dúvidas** do fórum, contando o desenho dela e o que aconteceu. E compartilhe em **Aprendizados** a automação que devolveu tempo de verdade.
