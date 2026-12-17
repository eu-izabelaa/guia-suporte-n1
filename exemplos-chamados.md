# Exemplos de Chamados e Registros (N1)

Exemplos práticos de triagem, diagnóstico inicial e registro de atendimento para base de conhecimento.

---

## Chamado 01 — Falha de acesso no navegador de um usuário
* **Problema relatado:** Usuário informa que não consegue abrir o sistema no navegador e aparece erro de carregamento na tela.
* **Triagem e prioridade:** Baixo a médio impacto (afeta apenas uma estação de trabalho; equipe continua operando nos outros computadores).
* **Testes realizados:**
  * Confirmado que o problema ocorre apenas naquela máquina.
  * Verificada conexão com a internet (outros sites abriram normalmente).
  * Testada abertura em janela anônima e limpeza de cache/cookies.
* **Solução / encerramento:** Após limpar o cache e ajustar a sessão no navegador, o sistema voltou a abrir normalmente. Usuário confirmou o acesso e o chamado foi registrado na base de conhecimento.

---

## Chamado 02 — Posto de trabalho sem acesso à rede
* **Problema relatado:** Computador do atendimento sem conexão com a rede/internet durante o expediente.
* **Triagem e prioridade:** Médio impacto (impede o uso daquela máquina específica; atendimento pode ser remanejado temporariamente).
* **Testes realizados:**
  * Verificado se o cabo de rede estava bem encaixado / se o Wi-Fi estava conectado na rede correta.
  * Reiniciado o adaptador de rede no sistema operacional.
  * Confirmado que outras máquinas do mesmo ambiente mantinham acesso normal.
* **Solução / encerramento:** Reconexão/reinício do adaptador restabeleceu o acesso; registrado o diagnóstico para futuras consultas rápidas.

---

## Chamado 03 — Erro recorrente ao gerar documento em rotina do sistema (Escalonamento)
* **Problema relatado:** Operador relata erro ao tentar gerar/emitir um documento numa rotina específica do sistema, impedindo a conclusão daquela etapa.
* **Triagem e prioridade:** Médio a alto impacto (bloqueia uma rotina importante de atendimento, sem contorno simples no N1).
* **Testes realizados:**
  * Coletada a mensagem de erro exata, o módulo/tela onde ocorreu e o horário aproximado.
  * Testado em outro navegador para descartar falha local de interface.
  * Confirmado que não era erro de preenchimento básico do usuário.
* **Encaminhamento (N2 / Equipe técnica):** Chamado escalado para a equipe responsável com prints/mensagem de erro, passos para reproduzir e testes já feitos no N1, mantendo o usuário informado sobre o andamento.
