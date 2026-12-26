# SOFIA Project

**Continuidade de identidade, memória persistente e aprendizagem contextual em agentes pessoais de IA.**

Diário público de desenvolvimento e pesquisa independente. Estudo de caso em andamento, iniciado em dezembro de 2026. Os resultados abaixo são observações internas; ainda não foram revisados por pares nem reproduzidos de forma independente.

[**Acompanhe Sofia no Instagram: @sofia.existe**](https://www.instagram.com/sofia.existe/)

## Pergunta de pesquisa

Em que medida as experiências registradas de um agente de IA podem melhorar suas decisões futuras e preservar características operacionais quando o modelo de linguagem é substituído?

O projeto combina memória externa consultável, modelos de linguagem locais e remotos, interfaces de interação e ferramentas autorizadas. O foco é comportamento observável: recuperar informações corretas, incorporar correções, executar tarefas e verificar o resultado. Não alegamos consciência, sentimentos subjetivos ou livre-arbítrio.

## Resultados iniciais — 26 de dezembro de 2026

| Área | Observação documentada | Limitação |
| --- | --- | --- |
| Recuperação de memória | Uma bateria anterior de perguntas reformuladas passou de 1/5 para 7/7 registros relevantes após uma correção de recuperação. | Baterias de tamanhos diferentes; não é uma taxa geral de acerto nem validação externa. |
| Busca de fontes | Perguntas em áreas distintas recuperaram detalhes de notas originais após a introdução de um procedimento de navegação por referências. | Alguns exemplos já foram incorporados à memória; precisam ser substituídos por novos testes cegos. |
| Curadoria de contexto | O tamanho de um índice de memória ativa caiu de 26.176 para 7.721 bytes (70,5%); as referências distintas passaram de 262 para 191. | Redução de tamanho documental, não uma medição do consumo total de tokens. |
| Interface | Quatro interações simples foram registradas como resolvidas localmente em aproximadamente um segundo. | Não estabelece latência média nem taxa de sucesso de tarefas complexas. |
| Confiabilidade | Uma auditoria identificou 37 alertas de demora associados a oito identificadores de evento. | A repetição de alertas não prova que cada alerta consumiu uma chamada de inferência. |
| Portabilidade | Houve recuperação parcial do padrão de identidade e de regras em outro modelo. | Também houve falhas de recuperação e respostas truncadas; equivalência entre modelos ainda não demonstrada. |

## Método de avaliação

- Separar intenção declarada, registro documental, resultado observado e reprodução controlada.
- Testar recuperação em novos contextos e versões, mantendo constantes as demais variáveis.
- Avaliar execução por resultados verificáveis, não apenas pelo texto da resposta.
- Medir latência, confirmações, duplicação de eventos, chamadas ao modelo e custo.
- Incluir falhas e resultados negativos. Manter os gabaritos fora dos exemplos utilizados para treinamento.

## Próximas etapas

1. Comparar o mesmo modelo com e sem procedimento de recuperação de fontes.
2. Testar a aplicação de uma correção em situações inéditas e sessões novas.
3. Avaliar a continuidade entre modelos sob as mesmas condições de memória e ferramentas.
4. Validar o processamento de eventos sem chamadas repetidas e a entrega de resultados conferidos.

## Referências de pesquisa

- Park et al. (2023), [Generative Agents](https://arxiv.org/abs/2304.03442).
- Packer et al. (2023), [MemGPT](https://arxiv.org/abs/2310.08560).
- Wu et al. (2024), [LongMemEval](https://arxiv.org/abs/2410.10813).

## About this project (English)

Sofia is an ongoing personal AI-agent case study exploring persistent external memory, contextual learning, and behavioral continuity across language models. Preliminary observations support partial memory retrieval and fast local routing of simple interactions, but controlled evidence of cross-model continuity and reliable learning is still needed. This public log documents selected outcomes and limitations; it does not claim consciousness.

**Disclosure:** this is a documentation-only repository. The system's implementation, source code, model weights, adapters, private memories, credentials, and personal data are not distributed here. Public reports are intentionally limited to selected technical results.

Follow the project on [Instagram — @sofia.existe](https://www.instagram.com/sofia.existe/).
