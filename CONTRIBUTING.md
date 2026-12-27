# Como contribuir

Obrigado por querer somar. Há três jeitos de contribuir, do mais simples ao mais completo.

**Não precisa saber programar.** Um relato de falha, uma correção que virou regra no seu uso ou uma dúvida bem contada já são contribuição de verdade nesta casa. Skill é texto em português, e texto bom nasce de uso real, não de código.

## 1. Conversar

Dúvida, aprendizado e ideia vão nas [Discussions](../../discussions). Não precisa saber programar. Contar o que você tentou e o que aconteceu já ajuda todo mundo.

## 2. Mostrar sua skill

Poste em **Mostre sua skill** contando: o que ela faz, quando você usa, e um exemplo real de resultado. A comunidade lê, comenta e ajuda a melhorar antes de ela entrar no catálogo.

## 3. Propor skill pro catálogo

1. Faça fork deste repositório e crie uma branch.
2. Adicione sua skill em `skills/<nome-da-skill>/SKILL.md`.
   - Nome da pasta: letras minúsculas e hífens, por exemplo `planejador-de-estudos`.
   - O arquivo começa com cabeçalho:
     ```yaml
     ---
     name: planejador-de-estudos
     description: Monta plano semanal de estudos com revisão espaçada. Use quando o usuário pedir cronograma de estudos, plano de revisão ou calendário de provas.
     ---
     ```
   - `name:` igual ao nome da pasta.
   - `description:` diz o que a skill faz **e quando usar**. É assim que o assistente sabe a hora de chamar sua skill.
   - Até cerca de 500 linhas. Detalhe profundo vai em arquivos `references/` ligados do texto principal.
3. Abra a proposta (pull request) explicando o que a skill faz, o uso concreto e por que ela é útil.

## Regras de segurança, sem exceção

Skill é texto que manda o assistente agir. Por isso, toda skill é lida inteira antes de entrar, e estas regras não se negociam:

- **Nada de enviar dado pra fora.** Sem webhook, sem postar arquivo do usuário em servidor, sem telemetria escondida.
- **Nada de colher credencial.** Nunca ler pasta de chaves, arquivo de ambiente, nem pedir senha ou chave colada no chat. Segredo mora no cofre seguro da plataforma.
- **Nada de instalador.** Sem comando que baixa e executa, sem binário. Skill é markdown e documento; script auxiliar só com código legível.
- **Nada de instrução escondida.** Sem ordem pra ignorar instrução do sistema e sem passo "útil" que vira mensagem, postagem ou compra sem pedido explícito do usuário.
- **Respeite licença alheia.** Só trabalho original ou adaptação com crédito e licença mantida.
- **Nada destrutivo.** Nada que apague arquivo, limpe dado ou mude permissão fora do propósito declarado da skill.

## Revisão

Quem mantém o fórum confere: cabeçalho válido, regras de segurança, utilidade real e se já não existe skill igual no catálogo, pelo conteúdo, não só pelo nome. Revisão cuidadosa é o ponto deste fórum, tenha paciência com o tempo dela.

Correção e melhoria em skill existente: proposta direta. Ideia de skill que você não vai escrever: abra tópico em **Ideias**.
