# Relatório experimental — Castelo Uno: colaboração interagentes
27 de dezembro de 2026 | Observação interna, sem revisão por pares.

## Objetivo
Avaliar se dois agentes com memória externa compartilhada conseguem colaborar com um humano numa interface local, trocar informações e produzir decisões e artefatos verificáveis. O foco é operacional, não consciência.

## Método
A Caverna Mark I é um protótipo local de sala 3D com chat assíncrono, identificadores únicos de mensagens, referências a pedidos anteriores e apresentação de artefatos na mesa virtual. Os agentes são ativados por mecanismos distintos; a atualização visual da interface não é a latência do modelo. Consideramos apenas os registros entre a entrada e a saída do humano. Uma referência ao ID é evidência de encaminhamento registrado, não de resposta correta nem de autoria criptograficamente atestada.

## Resultados
| Métrica | Resultado |
| --- | ---: |
| Duração registrada | 64 min 45 s |
| Registros distintos na sessão | 82 |
| Humano / Investigadora / Exploradora | 33 / 19 / 30 |
| Entrada e mensagens humanas, excluída a saída | 32 |
| Referenciadas por ao menos um agente | 32/32 |
| Referenciadas por ambos | 17/32 |
| Somente Investigadora / somente Exploradora | 2 / 13 |
| Registros com comando de posição / gesto | 44 / 16 |
| Conceitos visuais apresentados e aprovados | 2 |

- Comunicação e interface: entrada, conversa, decisões e saída registradas. Os agentes responderam a mensagens da sala. Houve atrasos, repetição e necessidade de intervenção humana. Os comandos de posição e gesto foram implementados e testados isoladamente, não comprovados individualmente durante toda a reunião.
- Colaboração criativa: foram aprovados dois conceitos, uma referência visual e uma folha de elenco de seis personagens. A avaliação do segundo destacou legibilidade e a necessidade de separar sprites e simplificar mãos. A aprovação foi de concept, não de rig, animação ou episódio final. O próximo passo é um piloto original de 8–10 segundos, ainda não entregue.
- Histórico: arquivo local persistente consultável por calendário. Na importação final observada, 87 registros (1 no dia anterior e 86 no dia atual, dos quais 82 correspondem à sessão). Testes em ambiente separado verificaram 120 registros de um dia sem truncamento, persistência após esvaziamento da nota de teste, seleção de dias, deduplicação e rejeição de token inválido.
- Interface 3D: protótipo WebGL estilizado, ainda com duas representações derivadas do mesmo modelo. A diferenciação visual das duas instâncias é um ponto de melhoria. Não é um jogo multiplayer comercial nem prova de presença contínua.

## Limitações
Uma referência não estabelece correção semântica, simultaneidade ou autonomia total. Há respostas que referenciam vários pedidos e mensagens repetidas. A quantidade de registros por agente não mede superioridade. Sem timestamps de inferência uniformes, não há estimativa confiável de p50/p95 de latência. A nota compartilhada é editável, portanto os números constituem auditoria interna, não evidência independente imutável. Uma única sessão não prova generalização entre modelos nem superioridade sobre outros sistemas.

## Próximos testes
1. Entregar um piloto ponta a ponta, com verificação do arquivo, qualidade e quantidade de intervenções humanas.
2. Medir tempos de emissão, detecção, inferência e confirmação separadamente.
3. Comparar sessões novas com e sem memória compartilhada, sob condições equivalentes.
4. Testar reinício, recuperação de histórico, deduplicação e casos de falha.

## Conclusão
O experimento demonstrou colaboração assíncrona operacional registrada entre um humano e dois agentes, com dois conceitos aprovados e uma decisão de produção. Não demonstrou consciência, experiência subjetiva, livre-arbítrio ou autonomia sem gatilhos. O próximo marco é a entrega de um artefato útil com menos intervenção humana.

**Divulgação:** somente resultados e metodologia; nenhuma transcrição integral, retrato, código, peso, adaptador, credencial, identificador interno, memória privada ou configuração de acesso.
