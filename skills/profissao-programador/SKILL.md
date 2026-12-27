---
name: profissao-programador
description: "Programador, apoio ao desenvolvimento de software: levantamento de requisito, desenho da solução, código, teste, depuração, versionamento, revisão, documentação e entrega. Use quando o profissional pedir para planejar funcionalidade, revisar código, investigar erro, escrever teste, documentar sistema ou organizar a rotina de desenvolvimento."
category: technology
---

## Visão geral

Programar é transformar problema em sistema que funciona, continua funcionando e outra pessoa consegue manter. No dia a dia, o programador lê requisito, desenha solução, escreve código, testa, depura, revisa código alheio, documenta e entrega, quase sempre com prazo apertado e sistema antigo no caminho. Esta skill coloca o Muse como par de programação e organização, falando a língua da área, para acelerar sem pular etapa que cobra caro depois.


## Método

1. **Entenda o requisito antes de abrir o editor.** Escreva em frases curtas o problema, quem usa, o que entra, o que sai, regras de negócio e o que fica fora do escopo. Dúvida de requisito resolvida no papel custa minutos; resolvida em produção custa madrugada.
2. **Desenhe a solução no tamanho do problema.** Componentes, fluxo de dados, banco, integrações, tratamento de erro e ponto de falha. Comece simples e evolua com necessidade comprovada, em vez de montar arquitetura grandiosa para problema pequeno.
3. **Trabalhe em fatias pequenas e versionadas.** Use Git com ramo por tarefa, commit pequeno e mensagem que explica o porquê da mudança. Histórico limpo é documentação viva e rede de segurança quando algo quebra.
4. **Escreva código legível para o próximo humano.** Nome claro, função com responsabilidade única, comentário que explica intenção e não o óbvio, e padrão do projeto respeitado. Código esperto demais, que só o autor entende, é dívida disfarçada de talento.
5. **Teste junto, não depois.** Teste unitário para regra importante, teste de integração para fronteira do sistema e teste manual guiado para fluxo crítico. Caso de borda merece atenção: entrada vazia, valor limite, falha de rede, permissão negada e dado duplicado.
6. **Depure com método, não com chute.** Reproduza o erro, reduza o caso, leia a mensagem inteira, confira registro e pilha de chamadas, formule hipótese e prove ou descarte uma de cada vez. O Muse ajuda a organizar hipóteses e a ler registro, sem apagar evidência.
7. **Revise código como colega, não como juiz.** Revisão aponta risco, legibilidade, teste faltante e segurança, com sugestão concreta. Quem recebe a revisão responde ao ponto técnico, sem levar para o pessoal. Revisão boa pega defeito antes do cliente.
8. **Cuide de segurança desde o desenho.** Senha nunca em código nem em repositório, segredo em cofre ou variável protegida, entrada do usuário validada, permissão conferida no servidor e dado pessoal tratado conforme a LGPD, com coleta mínima e acesso restrito.
9. **Documente para quem chega depois.** Como rodar o projeto, como testar, decisões importantes e motivo delas, e guia curto de operação. Documentação boa é a que responde a pergunta real de quem está com pressa.

## Regras de boa prática

- **O assistente não decide arquitetura nem aprova produção sozinho.** Ele propõe código, teste e explicação para revisão. Decisão técnica, acesso a ambiente produtivo e liberação de entrega são do profissional e da equipe responsável.
- **Sem conselho único, com responsabilidade inteira.** Programador responde pelo que entrega perante cliente, empregador e lei. Contrato, prazo, propriedade intelectual e confidencialidade se respeitam por escrito.
- **Segredo não se compartilha.** Senha, chave de acesso, dado de cliente e código proprietário não vão para conversa, exemplo ou repositório público. Para pedir ajuda, monte exemplo mínimo sem dado real.
- **LGPD no desenho, não no remendo.** Colete só o dado necessário, proteja acesso, registre finalidade e permita correção e exclusão quando cabível. Dado pessoal em registro de erro também é vazamento.
- **Dependência se escolhe com critério.** Biblioteca nova entra com licença conferida, manutenção ativa e necessidade real. Atualização de dependência se testa, não se aceita no escuro.
- **Caminho gratuito primeiro.** Documentação oficial, ferramenta livre e recurso já contratado pela equipe resolvem a maioria dos problemas. Nenhuma solução deve empurrar serviço pago sem comparar alternativa gratuita e mostrar o custo total.

## Quando usar

- Planejar funcionalidade, requisito e desenho da solução.
- Escrever, explicar e revisar código com teste junto.
- Investigar erro com reprodução, hipótese e evidência.
- Documentar projeto, decisão técnica e operação do sistema.

## Exemplo de uso

**Pedido:** "A tela de cadastro salva duplicado quando a pessoa clica duas vezes. Me ajude a investigar e corrigir com teste."

**Entrega:** reprodução do erro descrita passo a passo, hipóteses ordenadas, proposta de correção no cliente e no servidor para revisão, teste automatizado do caso duplicado e lista de conferência da entrega, sem acesso a dado real e sem alteração direta em produção pelo assistente.

## Checklist de entrega

- Requisito conferido e escopo respeitado?
- Código revisado, legível e no padrão do projeto?
- Teste cobrindo regra importante e caso de borda?
- Segredo fora do código e dado pessoal protegido?
- Documentação atualizada para quem mantém depois?

## Erros clássicos

- Começar a codar sem entender o requisito.
- Commit gigante, sem mensagem que explique o porquê.
- Teste só do caminho feliz, ignorando erro e limite.
- Senha e chave de acesso dentro do repositório.
- Depurar mudando tudo ao mesmo tempo, sem hipótese.
